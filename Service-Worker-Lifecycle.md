# Service Worker 생명주기 (Lifecycle)

> 참고 출처:
> - [MDN - Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)
> - [web.dev - The Service Worker Lifecycle (Jake Archibald)](https://web.dev/articles/service-worker-lifecycle)
> - [W3C Spec - Service Workers 1](https://www.w3.org/TR/service-workers/)

---

## 전체 상태 흐름

```
register()
    │
    ▼
Parsed          ← 스크립트 다운로드 및 파싱 (실패 시 → Redundant)
    │
    ▼
Installing      ← install 이벤트 발생 · 캐시 프리패치
    │
    ├─ 실패 ──→ Redundant
    │
    ▼
Installed / Waiting   ← 기존 SW가 있으면 여기서 대기
    │
    │  skipWaiting() 또는 모든 탭 닫기
    ▼
Activating      ← activate 이벤트 발생 · 구 캐시 정리
    │
    ▼
Activated       ← fetch / push / sync 이벤트 처리
    │
    │  새 버전 SW 등록 시
    ▼
Redundant
```

---

## 각 상태 상세

### 1. `register()`

```js
navigator.serviceWorker.register('/sw.js');
```

- 브라우저가 SW 스크립트 URL을 확인
- 바이트 단위로 변경 감지 → 새 버전 여부 판단

---

### 2. Parsed

- 스크립트를 다운로드하고 파싱
- 파싱 오류 발생 시 즉시 **Redundant** 로 전이

---

### 3. Installing

- `install` 이벤트 발생
- `event.waitUntil()` 로 비동기 작업(캐시 프리패치 등)이 완료될 때까지 대기
- 작업 실패 시 → **Redundant**

```js
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open('v1').then(cache =>
      cache.addAll(['/app.js', '/style.css'])
    )
  );
});
```

---

### 4. Installed / Waiting

- 설치는 완료됐지만 **기존 SW가 페이지를 제어 중**이면 대기
- 기존 SW가 없으면 Waiting 없이 즉시 Activating으로 이동
- `skipWaiting()` 호출 또는 모든 탭이 닫히면 다음 단계로 진행

---

### 5. Activating

- `activate` 이벤트 발생
- 이전 버전 캐시 정리하는 곳
- `clients.claim()` 으로 현재 열린 탭을 즉시 제어 가능

```js
self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys().then(keys =>
      Promise.all(
        keys.filter(k => k !== 'v2').map(k => caches.delete(k))
      )
    )
  );
});
```

---

### 6. Activated

- `fetch`, `push`, `sync` 등 모든 이벤트를 정상 처리하는 활성 상태
- 새 버전 SW가 등록되면 이 SW는 **Redundant** 로 전이

---

### 7. Redundant

- 설치 실패, 활성화 실패, 또는 새 버전에 의해 교체된 폐기 상태
- 더 이상 이벤트를 받지 않음

---

## 업데이트 동작 요약

| 상황 | 동작 |
|------|------|
| 최초 등록, 기존 SW 없음 | Waiting 없이 즉시 Activated |
| 기존 SW 활성 중 | 새 SW는 Waiting에서 대기 |
| `skipWaiting()` 호출 | Waiting → Activating 강제 진행 |
| `clients.claim()` 호출 | activate 직후 열린 탭 즉시 제어 |

---

## 자주 쓰는 패턴

### 즉시 활성화 패턴 (개발 편의)

```js
self.addEventListener('install', event => {
  self.skipWaiting();
});

self.addEventListener('activate', event => {
  event.waitUntil(clients.claim());
});
```

> ⚠️ 프로덕션에서는 주의: 페이지와 SW 버전이 순간적으로 불일치할 수 있음

### Cache-First 전략 (Activated 상태에서)

```js
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(cached =>
      cached || fetch(event.request)
    )
  );
});
```
