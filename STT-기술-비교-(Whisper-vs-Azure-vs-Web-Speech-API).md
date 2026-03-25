# STT 기술 비교 (Whisper vs Azure vs Web Speech API)

> 말벗 AI 일기장 프로젝트에서 STT 기술 선택 과정과 비교 분석

---

## 📊 기술 비교표

| 항목 | OpenAI Whisper | Azure Speech SDK | Web Speech API |
|------|---------------|-----------------|----------------|
| 방식 | 배치 (파일 전송 후 변환) | 실시간 스트리밍 | 실시간 스트리밍 |
| 비용 | $0.006/분 | $0.017/분 (무료 월 5시간) | 무료 |
| 한국어 품질 | 매우 좋음 | 좋음 | 보통 |
| 구두점 자동 추가 | ✅ | ✅ (억양 오인식 있음) | ❌ |
| 브라우저 호환 | 모든 브라우저 ✅ | 모든 브라우저 ✅ | 특정 브라우저 한정 ❌ |
| 실시간 스트리밍 | ❌ | ✅ | ✅ (특정 브라우저만) |
| 서버 부하 | 낮음 | WebSocket 연결 유지 | 없음 (브라우저 처리) |
| 에러 핸들링 | 서버에서 제어 가능 | 서버에서 제어 가능 | 제어 불가 |
| 자동 종료 | ❌ | ❌ | ✅ (무음 시 자동 종료) |

---

## 🔍 상세 분석

### 1. OpenAI Whisper
```
브라우저 녹음 완료 → 파일 전송 → 서버(FastAPI) → Whisper API → 텍스트 반환
```

**장점**
- 모든 브라우저에서 동작 (Safari 포함)
- 한국어 인식률 가장 높음
- 구어체, 감정 표현에 강함
- API Key 하나로 GPT, TTS와 통일

**단점**
- 말이 끝나야 텍스트 반환 (실시간 불가)
- 유일한 유료 서비스 (무료 크레딧 소진 시 과금)

**사용 모델**
- `whisper-1` 

---

### 2. Azure Speech SDK
```
브라우저 마이크 → WebSocket → 서버(FastAPI) → Azure SDK → 실시간 텍스트 반환
```

**장점**
- 말하는 동안 실시간으로 텍스트 타이핑
- 무음 구간에도 연결 유지 (개발자가 제어)
- 구두점 자동 추가(구두점 : ?,!,.)
- 월 5시간 무료

**단점**
- WebSocket 연결 유지로 서버 부하 발생 가능
- 동시 접속자 많을 경우 스케일아웃 필요
- 한국어 구어체에서 물음표 오인식 발생
  - 예: "오늘 힘들었어." → "오늘 힘들었어?" 로 인식

**오디오 포맷**
- PCM 16kHz, 16bit, Mono 변환 필요
- 브라우저에서 AudioContext로 변환 후 전송

---

### 3. Web Speech API
```
브라우저 마이크 → 브라우저 내장 STT (Google 서버 경유) → 텍스트 반환
```

**장점**
- 서버 부하 없음 (브라우저에서 처리)
- 구현 단순 (JS 몇 줄)
- 실시간 스트리밍 가능

**단점**
- Chrome · Edge 완전 지원, Safari 부분 지원, Firefox · Opera 미지원
- 구두점 자동 추가 없음
- 무음 감지 시 자동 종료 → 재시작 로직 필요
- 품질/엔진 버전 개발자가 제어 불가
- 내부적으로 Google 서버 경유 (개인 감정 데이터 전송)
- FastAPI 백엔드 역할이 줄어 포트폴리오 어필 약화

---

## 🏗️ 프로젝트 적용 전략

### 1단계 ✅ 완료
```
STT → OpenAI Whisper (gpt-4o-transcribe)
→ 배치 방식 (녹음 완료 후 변환)
→ 모든 브라우저 지원, 높은 한국어 인식률
```

### 2단계 ✅ 완료
```
STT → Azure Speech SDK 실시간 스트리밍
→ WebSocket 기반 실시간 텍스트 타이핑
→ 말하는 동안 즉시 텍스트 반환
```

### 최종 구현
```
Azure SDK (실시간 스트리밍) ←→ Web Speech API (브라우저 내장)
→ 버튼으로 두 가지 STT 방식 전환 가능
→ 사용자가 상황에 맞게 선택
   Azure SDK    → 고품질, 구두점 자동 추가, 모든 브라우저
   Web Speech   → 서버 부하 없음, Chrome·Edge에서 빠른 응답
```

---

## 🧪 테스트 페이지

로컬 서버 실행 후 아래 URL에서 세 가지 방식을 직접 비교해볼 수 있어요.
```
http://localhost:8000/test/whisper_test.html      ← Whisper (배치)
http://localhost:8000/test/stt_test.html          ← Azure SDK (실시간)
http://localhost:8000/test/web_speech_test.html   ← Web Speech API
```

---

## 💡 선택 근거 요약

| 이유 | 내용 |
|------|------|
| 브라우저 호환성 | Web Speech API는 Firefox·Opera 미지원, Safari 부분 지원 → Whisper/Azure 선택 |
| 포트폴리오 | 서버 파이프라인 직접 설계 → FastAPI 백엔드 역량 어필 |
| 품질 | 일기 특성상 구어체·감정 표현 많음 → Whisper/Azure 인식률 우위 |
| 실시간성 | Azure SDK WebSocket 스트리밍으로 말하는 동안 즉시 텍스트 반환 |
| 유연성 | Azure SDK ↔ Web Speech API 버튼 전환으로 사용자 선택 가능 |
| 서버 부하 | Web Speech API 선택 시 브라우저에서 처리 → 서버 부하 없음 |