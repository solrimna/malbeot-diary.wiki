<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 Docker 구성</h1>
<blockquote>
<p>관련 문서: [[AWS EC2 배포 가이드 &amp; CI-CD]] | [[자주 겪은 오류 모음]]</p>
</blockquote>
<hr>
<h2>컨테이너 구성</h2>
<pre><code>● EC2 서버
  └── Docker
      ├── nginx 컨테이너      ← 외부 요청 수신 및 app 전달 (port 80 / 443)
      ├── app 컨테이너        ← FastAPI + uvicorn (port 8000, 외부 비공개)
      ├── db 컨테이너         ← PostgreSQL
      └── redis 컨테이너      ← 캐시 / 세션
</code></pre>
<p><strong>데이터 흐름</strong></p>
<pre><code>브라우저 → EC2:80/443 → nginx → app:8000 → db / redis
</code></pre>
<p><strong>볼륨 (데이터 영속성)</strong></p>

볼륨명 | 용도
-- | --
postgres_data | DB 데이터 — 컨테이너 재시작 후에도 유지
img_data | 사용자 업로드 이미지


<hr>
<h2>nginx 설정 포인트</h2>
<h3>1. Let's Encrypt webroot 인증 경로</h3>
<p>Certbot 인증 시 Let's Encrypt가 <code>/.well-known/acme-challenge/</code> 경로로 접근한다.<br>
이 <code>location</code> 블록이 없으면 요청이 FastAPI로 프록시되어 <strong>404 → 인증 실패</strong>가 발생한다.</p>
<blockquote>
<p>참고: <a href="https://letsencrypt.org/docs/challenge-types/">Let's Encrypt 챌린지 유형</a></p>
</blockquote>
<pre><code class="language-nginx">location /.well-known/acme-challenge/ {
    root /var/www/certbot;
}
</code></pre>
<h3>2. WebSocket 프록시 헤더</h3>
<p>nginx 기본 설정은 WebSocket 업그레이드 핸드셰이크를 처리하지 못한다.<br>
<code>Upgrade</code> / <code>Connection</code> 헤더가 없으면 클라이언트 측 <code>readyState: 3</code> (즉시 종료) 에러가 발생한다.</p>
<blockquote>
<p>참고: <a href="https://nginx.org/en/docs/http/websocket.html">Nginx WebSocket 프록시</a></p>
</blockquote>
<pre><code class="language-nginx">location /api/v1/voice/ws/ {
    proxy_pass http://app:8000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 3600s;
}
</code></pre>
<h3>3. 일반 HTTP 프록시</h3>
<pre><code class="language-nginx">server {
    listen 80;
    server_name _;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        proxy_pass http://app:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
</code></pre>
<hr>
<h2>docker-compose.yml 주요 포인트</h2>
<h3>nginx 볼륨 — certbot 경로 마운트 필수</h3>
<pre><code class="language-yaml">nginx:
  volumes:
    - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    - ./certbot/www:/var/www/certbot:ro     # ← Certbot 인증용
    - ./certbot/conf:/etc/letsencrypt:ro    # ← 발급된 인증서
</code></pre>
<h3>nginx 수동 재시작</h3>
<p>CI/CD 파이프라인에 nginx 재시작이 포함되어 있지 않으므로,<br>
nginx 설정 변경 후에는 EC2에서 직접 실행한다.</p>
<pre><code class="language-bash">cd ~/app &amp;&amp; docker compose restart nginx
</code></pre>
<hr>
<h2>Docker Hub</h2>
<ul>
<li>레포지토리: <code>malbeot-diary</code> (Public)</li>
<li>이미지: <code>solrim/malbeot-diary:latest</code></li>
<li>GitHub Actions가 빌드 후 Docker Hub에 push → EC2에서 pull하는 방식으로 배포</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🐳 Docker 구성

> 관련 문서: [[AWS EC2 배포 가이드 & CI-CD]] | [[자주 겪은 오류 모음]]

---

## 컨테이너 구성

```
● EC2 서버
  └── Docker
      ├── nginx 컨테이너      ← 외부 요청 수신 및 app 전달 (port 80 / 443)
      ├── app 컨테이너        ← FastAPI + uvicorn (port 8000, 외부 비공개)
      ├── db 컨테이너         ← PostgreSQL
      └── redis 컨테이너      ← 캐시 / 세션
```

**데이터 흐름**
```
브라우저 → EC2:80/443 → nginx → app:8000 → db / redis
```

**볼륨 (데이터 영속성)**

| 볼륨명 | 용도 |
|--------|------|
| `postgres_data` | DB 데이터 — 컨테이너 재시작 후에도 유지 |
| `img_data` | 사용자 업로드 이미지 |

---

## nginx 설정 포인트

### 1. Let's Encrypt webroot 인증 경로

Certbot 인증 시 Let's Encrypt가 `/.well-known/acme-challenge/` 경로로 접근한다.  
이 `location` 블록이 없으면 요청이 FastAPI로 프록시되어 **404 → 인증 실패**가 발생한다.

> 참고: [[Let's Encrypt 챌린지 유형](https://letsencrypt.org/docs/challenge-types/)](https://letsencrypt.org/docs/challenge-types/)

```nginx
location /.well-known/acme-challenge/ {
    root /var/www/certbot;
}
```

### 2. WebSocket 프록시 헤더

nginx 기본 설정은 WebSocket 업그레이드 핸드셰이크를 처리하지 못한다.  
`Upgrade` / `Connection` 헤더가 없으면 클라이언트 측 `readyState: 3` (즉시 종료) 에러가 발생한다.

> 참고: [[Nginx WebSocket 프록시](https://nginx.org/en/docs/http/websocket.html)](https://nginx.org/en/docs/http/websocket.html)

```nginx
location /api/v1/voice/ws/ {
    proxy_pass http://app:8000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 3600s;
}
```

### 3. 일반 HTTP 프록시

```nginx
server {
    listen 80;
    server_name _;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        proxy_pass http://app:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

---

## docker-compose.yml 주요 포인트

### nginx 볼륨 — certbot 경로 마운트 필수

```yaml
nginx:
  volumes:
    - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    - ./certbot/www:/var/www/certbot:ro     # ← Certbot 인증용
    - ./certbot/conf:/etc/letsencrypt:ro    # ← 발급된 인증서
```

### nginx 수동 재시작

CI/CD 파이프라인에 nginx 재시작이 포함되어 있지 않으므로,  
nginx 설정 변경 후에는 EC2에서 직접 실행한다.

```bash
cd ~/app && docker compose restart nginx
```

---

## Docker Hub

- 레포지토리: `malbeot-diary` (Public)  
- 이미지: `solrim/malbeot-diary:latest`  
- GitHub Actions가 빌드 후 Docker Hub에 push → EC2에서 pull하는 방식으로 배포