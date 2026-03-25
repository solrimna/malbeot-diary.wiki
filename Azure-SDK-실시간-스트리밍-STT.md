# Azure SDK 실시간 스트리밍 STT

> 기술 비교는 [[STT 기술 비교 (Whisper vs Azure vs Web Speech API)]] 참고

---

## 📌 개요
```
브라우저 마이크 → AudioContext (PCM 변환) → WebSocket → FastAPI → Azure SDK → 실시간 텍스트
```

---

## 🔑 API Key 발급

1. [Azure Portal](https://portal.azure.com) → Speech Services 생성
   - 가격: F0 (무료, 월 5시간) / 리전: Korea Central
2. 키 및 엔드포인트에서 키 복사
3. `.env` 추가
```dotenv
AZURE_SPEECH_KEY=발급받은키
AZURE_SPEECH_REGION=koreacentral
```

---

## ⚙️ 설치
```bash
uv add azure-cognitiveservices-speech
```

---

## 📝 구현 코드

### stt_service.py
```python
def create_azure_recognizer(self) -> speechsdk.SpeechRecognizer:
	"""Azure Speech 인식기 생성"""
	speech_config = speechsdk.SpeechConfig(
		subscription=settings.AZURE_SPEECH_KEY,
		region=settings.AZURE_SPEECH_REGION,
	)
	speech_config.speech_recognition_language = "ko-KR"

	stream_format = speechsdk.audio.AudioStreamFormat(
			samples_per_second=16000,
			bits_per_sample=16,
			channels=1,
		)

	# 마이크 대신 스트림에서 입력받는 설정
	stream = speechsdk.audio.PushAudioInputStream(stream_format)
	audio_config = speechsdk.audio.AudioConfig(stream=stream)

	recognizer = speechsdk.SpeechRecognizer(
		speech_config=speech_config,
		audio_config=audio_config,
	)
	return recognizer, stream
```

### voice.py
```python
@router.websocket("/ws/stt")
async def websocket_stt(websocket: WebSocket, token: str = Query(...)):
    if not decode_access_token(token):
        await websocket.close(code=4001)
        return

    await websocket.accept()
    logger.info("WebSocket STT 연결됨")

    recognizer, stream = stt_service.create_azure_recognizer()
    loop = asyncio.get_event_loop()

    # 중간 결과 (말하는 중)
    def on_recognizing(evt):
        logger.info(f"인식 중: {evt.result.text}")
        loop.call_soon_threadsafe(
            asyncio.ensure_future,
            websocket.send_json({"type": "partial", "text": evt.result.text})
        )

    # 최종 결과 (문장 완성)
    def on_recognized(evt):
        logger.info(f"인식 완료: {evt.result.text}")
        if evt.result.text:
            loop.call_soon_threadsafe(
                asyncio.ensure_future,
                websocket.send_json({"type": "final", "text": evt.result.text})
            )

    # 취소/에러
    def on_canceled(evt):
        logger.error(f"Azure STT 취소됨: {evt.result.reason}")
        logger.error(f"에러 상세: {evt.result.cancellation_details}")
        loop.call_soon_threadsafe(
            asyncio.ensure_future,
            websocket.send_json({"type": "error", "text": "음성 인식 오류가 발생했어요."})
        )

    recognizer.recognizing.connect(on_recognizing)
    recognizer.recognized.connect(on_recognized)
    recognizer.canceled.connect(on_canceled)
    recognizer.start_continuous_recognition()
    logger.info("Azure STT 인식 시작됨")

    try:
        while True:
            # 브라우저에서 오디오 청크 수신
            audio_chunk = await websocket.receive_bytes()
            logger.info(f"오디오 청크 수신: {len(audio_chunk)} bytes")
            stream.write(audio_chunk)
    except WebSocketDisconnect:
        logger.info("WebSocket STT 연결 끊김")
    finally:
        recognizer.stop_continuous_recognition()
        stream.close()
```

### 프론트엔드 (PCM 변환)
```javascript
const audioContext = new AudioContext({ sampleRate: 16000 });
const source = audioContext.createMediaStreamSource(stream);
const processor = audioContext.createScriptProcessor(4096, 1, 1);

processor.onaudioprocess = (e) => {
    const float32 = e.inputBuffer.getChannelData(0);
    const int16 = new Int16Array(float32.length);
    for (let i = 0; i < float32.length; i++) {
        int16[i] = Math.max(-32768, Math.min(32767, float32[i] * 32768));
    }
    if (ws.readyState === WebSocket.OPEN) ws.send(int16.buffer);
};

source.connect(processor);
processor.connect(audioContext.destination);
```

---

## ⚠️ 주의사항

**구두점 오인식**
- 한국어 구어체 올라가는 억양 → 물음표로 오인식
- 해결: STT 결과 텍스트박스에 표시 후 사용자가 수정 가능하도록 UI 제공

**오디오 포맷**
- 브라우저 마이크 기본 출력: Float32 (부동소수점)
- Azure SDK 요구 입력: PCM 16kHz, 16bit, Mono (정수형)
- Float32는 -1.0 ~ 1.0 범위의 소수값
- PCM Int16은 -32768 ~ 32767 범위의 정수값
- Azure SDK가 PCM만 인식하기 때문에 AudioContext로 변환 필수
  → 변환 없이 전송하면 Azure SDK가 오디오를 인식하지 못함

한 줄로 핵심만 요약하면
브라우저는 Float32로 출력하고 Azure는 PCM Int16만 받기 때문에 AudioContext에서 변환 후 전송

---

## 🧪 테스트
```
http://localhost:8000/test/stt_test.html
```