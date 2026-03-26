# APScheduler 알람 스케줄러

> 버전: `apscheduler==3.10.4`
>
> 참고 출처:
> - [APScheduler 3.x 공식 문서](https://apscheduler.readthedocs.io/en/3.x/)
> - [APScheduler GitHub](https://github.com/agronholm/apscheduler/tree/3.x)

---

## 개념 구조

APScheduler는 4가지 구성요소로 이루어진다.

| 구성요소 | 역할 |
|----------|------|
| **Scheduler** | 전체를 관리하는 진입점. Job 추가/제거/조회 담당 |
| **Job Store** | Job 목록을 어디에 저장할지 (메모리 / DB) |
| **Executor** | Job을 어떻게 실행할지 (스레드 / 프로세스 / asyncio) |
| **Trigger** | Job을 언제 실행할지 (시간 조건) |

---

## Scheduler 종류

| 종류 | 설명 | 사용 상황 |
|------|------|-----------|
| `BlockingScheduler` | 실행 시 메인 스레드를 점유 | 스케줄러만 단독 실행할 때 |
| `BackgroundScheduler` | 백그라운드 스레드에서 실행 | Flask 등 동기 웹 프레임워크 |
| `AsyncIOScheduler` | asyncio 이벤트 루프에서 실행 | **FastAPI** / aiohttp 등 비동기 프레임워크 |
| `GeventScheduler` | Gevent 그린렛 기반 | Gevent 사용 시 |

> FastAPI에서는 `AsyncIOScheduler` 를 사용한다.

---

## Trigger 종류

### `cron` — 특정 시각 반복

Unix cron과 유사한 방식으로 요일·시·분 조합으로 지정한다.

```python
# 매일 오전 9시
trigger = CronTrigger(hour=9, minute=0)

# 월·수·금 오후 6시 30분
trigger = CronTrigger(day_of_week='mon,wed,fri', hour=18, minute=30)
```

| 파라미터 | 설명 | 예시 |
|----------|------|------|
| `day_of_week` | 요일 | `mon`, `tue-thu`, `0-4` |
| `hour` | 시 (0~23) | `9`, `9,18` |
| `minute` | 분 (0~59) | `0`, `30` |
| `second` | 초 (0~59) | `0` |

### `interval` — 일정 간격 반복

```python
# 30초마다
trigger = IntervalTrigger(seconds=30)

# 1시간마다
trigger = IntervalTrigger(hours=1)
```

### `date` — 1회 지정 시각 실행

```python
trigger = DateTrigger(run_date='2025-12-31 23:59:00')
```

---

## Job Store 종류

| 종류 | 설명 |
|------|------|
| `MemoryJobStore` (기본값) | 메모리 저장, 서버 재시작 시 초기화 |
| `SQLAlchemyJobStore` | DB에 저장, 재시작 후에도 유지 |
| `MongoDBJobStore` | MongoDB에 저장 |
| `RedisJobStore` | Redis에 저장 |

> 현재 프로젝트는 Job Store 미사용. 단일 폴링 Job 방식이라 서버 시작 시 항상 동일한 Job을 재등록한다.

---

## Executor 종류

| 종류 | 설명 |
|------|------|
| `ThreadPoolExecutor` (기본값) | 스레드 풀에서 실행 |
| `ProcessPoolExecutor` | 프로세스 풀에서 실행 (CPU 바운드 작업) |
| `AsyncIOExecutor` | asyncio 코루틴 직접 실행 |

> `AsyncIOScheduler` 사용 시 async 함수를 Job으로 등록하려면 `AsyncIOExecutor` 로 지정해야 한다.

---

## 현재 프로젝트 구현 방식

알람마다 Job을 따로 등록하는 대신, **단일 폴링 Job** 하나가 주기적으로 `alarms` 테이블을 확인해 알람 시간이 된 항목에 Push를 전송하는 구조.

```
서버 시작
    │
    ▼
check_alarms Job 등록 (interval: 30초)
    │
    ▼ 매 30초마다
check_alarms() 실행
    │
    ├─ alarms 테이블 조회
    ├─ 현재 시각과 비교
    └─ 해당 알람 있으면 → Web Push 전송
```

```python
scheduler.add_job(
    check_alarms,
    "interval",
    seconds=settings.ALARM_CHECK_INTERVAL_SECONDS,  # 현재 30초
    replace_existing=True,
)
```

### FastAPI 연동

FastAPI 요청/응답과 무관하게 **서버 프로세스 생존 기간 동안 독립적으로 동작**한다.  
`@app.on_event` (deprecated) 대신 `lifespan` 컨텍스트 매니저를 사용한다.

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    start_scheduler()   # 서버 시작 시 스케줄러 가동
    yield
    stop_scheduler()    # 서버 종료 시 스케줄러 정지

app = FastAPI(lifespan=lifespan)
```

---

## 주의사항

- `AsyncIOScheduler` 는 반드시 실행 중인 이벤트 루프 안에서 `start()` 해야 한다. `lifespan` 컨텍스트 매니저 안에서 호출하는 것이 안전하다.
- Job에 등록하는 함수가 `async def` 이면 executor를 `AsyncIOExecutor` 로 지정해야 한다. 지정하지 않으면 동기 함수로 실행되어 예상치 못한 동작이 생긴다.
- 폴링 방식은 구조가 단순한 대신 `ALARM_CHECK_INTERVAL_SECONDS` 간격만큼 오차가 생길 수 있다. (현재 최대 30초)
- 스케줄러는 FastAPI 요청/응답 사이클과 무관하게 동작한다. `yield` 전후로 시작/종료가 보장된다.

---

## 관련 페이지

- [[Web Push 알림 구현 (VAPID · pywebpush)]]
