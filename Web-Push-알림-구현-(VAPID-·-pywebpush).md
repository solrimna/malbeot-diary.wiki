# Web Push 알림 구현 (VAPID + push_subscriptions)

> 참고 출처:
> - [MDN - Web Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)
> - [web.dev - Web Push Notifications](https://web.dev/articles/push-notifications-overview)
> - [RFC 8292 - VAPID](https://datatracker.ietf.org/doc/html/rfc8292)

---

## DB 설계

알림 기능은 **언제 울릴지**와 **어디로 보낼지**를 분리해서 관리한다.

| 테이블 | 역할 |
|--------|------|
| `alarms` | 언제 울릴지 (시간, 요일 스케줄) |
| `push_subscriptions` | 어디로 보낼지 (브라우저 구독 정보) |

### push_subscriptions 테이블

```sql
CREATE TABLE push_subscriptions (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id     INTEGER NOT NULL,
    endpoint    TEXT NOT NULL,          -- Chrome Push 서버 주소
    p256dh      TEXT NOT NULL,          -- 암호화 공개키
    auth        TEXT NOT NULL,          -- 인증 시크릿
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

> `endpoint + p256dh + auth` 셋이 합쳐져야 하나의 구독 티켓이다.

---

## 전체 흐름

```
1. 서버에서 VAPID 키 생성 (최초 1회)
        │
        ▼
2. 브라우저가 VAPID 공개키로 Chrome에 구독 요청
   → Chrome이 구독 티켓 (endpoint + keys) 발급
        │
        ▼
3. 브라우저가 구독 티켓을 우리 서버로 전송
   → push_subscriptions 테이블에 저장
        │
        ▼
4. 알람 시간 도달 (APScheduler)
   → 서버가 VAPID 개인키로 서명
   → 구독 티켓으로 Chrome Push 서버에 요청
   → Chrome → 브라우저 Service Worker → 알림 표시
```

---

## 알림 생성 방식 비교

현재는 **Web Push 단일 방식** 사용. 폴링은 주석처리 상태.

| 방식 | 생성 주체 | 클릭 핸들러 |
|------|-----------|-------------|
| Web Push | 서버 APScheduler → Chrome → SW `showNotification()` | SW `notificationclick` |
| 폴링 | 프론트 30초마다 `new Notification()` | `notification.onclick` |

---

## 구현 요약

### VAPID 키 생성 (최초 1회)

```python
python -c "
from py_vapid import Vapid
import base64
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat

v = Vapid()
v.generate_keys()
pub = v.public_key.public_bytes(Encoding.X962, PublicFormat.UncompressedPoint)
priv_num = v.private_key.private_numbers().private_value
priv_bytes = priv_num.to_bytes(32, 'big')
print('VAPID_PUBLIC_KEY=' + base64.urlsafe_b64encode(pub).rstrip(b'=').decode())
print('VAPID_PRIVATE_KEY=' + base64.urlsafe_b64encode(priv_bytes).rstrip(b'=').decode())
"
```

> ⚠️ 출력된 두 값을 `.env`에 함께 저장한다. 반드시 같은 쌍이어야 한다.

### 브라우저 구독 등록 (프론트엔드)

```js
async function subscribePush() {
  const registration = await navigator.serviceWorker.ready;

  // 기존 구독 항상 해제 후 재구독 (키 변경 대응)
  const existing = await registration.pushManager.getSubscription();
  if (existing) {
    await existing.unsubscribe();
  }

  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY)
  });

  await fetch('/api/v1/alarms/push/subscribe', {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
      Accept: 'application/json',
    },
    body: JSON.stringify(subscription)
  });
}
```

### Service Worker 알림 표시

> ⚠️ 현재 임시 구현 상태. 추후 수정 예정.

```js
// 서버에서 전송한 push 이벤트를 받아 브라우저 알림으로 표시
self.addEventListener('push', (event) => {
  let data = {};

  try {
    data = event.data ? event.data.json() : {};
  } catch (e) {
    data = {
      title: '말벗 알람',
      body: '알람 시간이 되었습니다.'
    };
  }

  const title = data.title || '말벗 알람';
  const options = {
    body: data.body || '알람 시간이 되었습니다.',
    icon: '/favicon.ico'
  };

  event.waitUntil(
    self.registration.showNotification(title, options)
  );
});
```

---

## 트러블슈팅 기록

### 원인 1: VAPID 키 불일치 (주된 원인)

**증상**
```
[PUSH FAILED] WebPushException: Push failed: 403 Forbidden
"the VAPID credentials in the authorization header do not correspond
 to the credentials used to create the subscriptions"
```

**원인**  
`.env`의 `VAPID_PUBLIC_KEY`와 `VAPID_PRIVATE_KEY`가 같은 쌍으로 생성된 키가 아니었음.  
브라우저는 공개키로 구독을 만들었는데, 서버가 다른 개인키로 서명하면 Chrome Push 서버가 403을 반환한다.

**해결**  
위의 VAPID 키 생성 스크립트로 키 쌍 재생성 후 `.env` 교체.

---

### 원인 2: 구독 정보 메모리 저장

**증상**  
서버 재시작 후 `[NO SUBSCRIPTION]` 로그와 함께 Push 미전송.

**원인**  
`push_store.py`의 `PUSH_SUBSCRIPTIONS = {}` 딕셔너리에 저장하고 있어서, 서버 재시작 시 초기화됨.

**해결**  
`push_subscriptions` DB 테이블 신규 생성, 구독 정보를 DB에 저장하도록 변경.

---

### 원인 3: 기존 구독과 새 VAPID 키 불일치

**증상**  
키 재생성 후에도 403 계속 발생.

**원인**  
브라우저에 이전 VAPID 공개키로 만든 구독이 남아있는 상태에서, 새 키로 Push 시도하면 불일치 발생.

**해결**  
`subscribePush()`에서 기존 구독을 항상 해제 후 재구독하도록 수정 (위 구현 코드 참고).  
서버 재시작 또는 키 변경 후 `alarm.html` 새로고침으로 구독 갱신 필요.

---

## 관련 페이지

- [[Service Worker 생명주기|Service-Worker-Lifecycle]]
