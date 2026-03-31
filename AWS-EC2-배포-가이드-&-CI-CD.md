<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 AWS EC2 배포 가이드 &amp; CI/CD</h1>
<blockquote>
<p>관련 문서: [[Docker 구성]] | [[자주 겪은 오류 모음]]</p>
</blockquote>
<hr>
<h2>1. Docker 설치</h2>
<h3>배경</h3>
<p>Ubuntu 기본 저장소(<code>apt</code>)의 <code>docker.io</code>는 구버전이며 <code>docker-compose-plugin</code>을 포함하지 않는다.<br>
최신 버전과 Compose V2 플러그인을 함께 사용하려면 <strong>Docker 공식 저장소</strong>를 직접 추가해야 한다.</p>
<blockquote>
<p>참고: <a href="https://docs.docker.com/engine/install/ubuntu/">Docker 공식 설치 문서 (Ubuntu)</a></p>
</blockquote>
<pre><code class="language-bash"># 1. 기존 설치 제거
sudo apt remove docker.io docker-compose-plugin -y

# 2. 필수 패키지 설치
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# 3. Docker 공식 GPG 키 추가
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 4. Docker 공식 저장소 추가
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release &amp;&amp; echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list &gt; /dev/null

# 5. 설치
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 6. 설치 확인
docker --version          # Docker version 29.3.1, build c2be9cc
docker compose version    # Docker Compose version v5.1.1
</code></pre>
<hr>
<h2>2. EC2 사용자 권한 설정</h2>
<p>Docker 명령어는 기본적으로 <code>root</code> 권한이 필요하다.<br>
CI/CD 자동배포 스크립트가 <code>sudo</code> 없이 <code>docker</code> 명령을 실행하려면 EC2 사용자(<code>ubuntu</code>)를 <code>docker</code> 그룹에 추가해야 한다.</p>
<blockquote>
<p>참고: <a href="https://docs.docker.com/engine/install/linux-postinstall/">Docker 후설치 단계 (Linux)</a></p>
</blockquote>
<pre><code class="language-bash"># ubuntu 유저를 docker 그룹에 추가
sudo usermod -aG docker ubuntu

# 그룹 변경 즉시 반영 (재로그인 없이)
newgrp docker

# .env 파일 권한 보호
chmod 600 ~/app/.env
</code></pre>
<hr>
<h2>3. DuckDNS 도메인 + HTTPS 인증서 발급</h2>
<h3>도메인 설정</h3>
<p><a href="https://www.duckdns.org/">duckdns.org</a>에서 무료 도메인 발급 후, EC2 <strong>탄력적 IP</strong>를 등록한다.</p>
<ul>
<li>도메인: <code>malbeot.duckdns.org</code></li>
</ul>
<h3>인증서 발급 순서</h3>
<pre><code class="language-bash"># 1. nginx만 먼저 실행 (certbot이 nginx를 통해 도메인 소유권 확인)
docker compose up -d nginx

# 2. certbot으로 인증서 발급
docker run --rm \
  -v ~/app/certbot/conf:/etc/letsencrypt \
  -v ~/app/certbot/www:/var/www/certbot \
  certbot/certbot certonly \
  --webroot -w /var/www/certbot \
  -d malbeot.duckdns.org \
  --email solrim.na@gmail.com \
  --agree-tos --no-eff-email

# 3. 전체 서비스 실행
docker compose up -d
</code></pre>
<blockquote>
<p>⚠️ nginx.conf에 <code>/.well-known/acme-challenge/</code> location 블록과<br>
docker-compose.yml에 certbot 볼륨 마운트가 없으면 인증이 실패한다.<br>
→ [[Docker 구성]] 참고 / 자세한 트러블슈팅은 [[자주 겪은 오류 모음]] 참고</p>
</blockquote>
<hr>
<h2>4. GitHub Actions CI/CD</h2>
<h3>배포 흐름</h3>
<pre><code>main 브랜치 push
  → GitHub Actions 트리거
  → Docker 이미지 빌드 &amp; Docker Hub push  (solrim/malbeot-diary:latest)
  → EC2 SSH 접속
  → docker pull &amp; docker compose up -d
</code></pre>
<h3>GitHub Secrets 등록</h3>
<pre><code>GitHub 레포 → Settings → Secrets and variables → Actions → New repository secret
</code></pre>

Secret 이름 | 값
-- | --
DOCKER_USERNAME | Docker Hub 사용자명
DOCKER_PASSWORD | Docker Hub 비밀번호
EC2_HOST | EC2 탄력적 IP ← 반드시 탄력적 IP로 설정
EC2_USER | ubuntu
EC2_SSH_KEY | EC2 접속용 SSH 개인키 (PEM 파일 전체 내용)


<blockquote>
<p><strong>주의</strong>: <code>EC2_HOST</code>에 일반 퍼블릭 IP를 사용하면 EC2 재시작 시 IP가 바뀌어 배포가 실패한다.<br>
반드시 <strong>탄력적 IP(Elastic IP)</strong> 를 할당하고 등록해야 한다.</p>
</blockquote>
<h3>Docker Hub 레포 생성</h3>
<p><a href="https://hub.docker.com/">hub.docker.com</a> → <strong>Create repository</strong> → 이름: <code>malbeot-diary</code> (Public)</p></body></html><!--EndFragment-->
</body>
</html># 🚀 AWS EC2 배포 가이드 & CI/CD

> 관련 문서: [[Docker 구성]] | [[자주 겪은 오류 모음]]

---

## 1. Docker 설치

### 배경

Ubuntu 기본 저장소(`apt`)의 `docker.io`는 구버전이며 `docker-compose-plugin`을 포함하지 않는다.  
최신 버전과 Compose V2 플러그인을 함께 사용하려면 **Docker 공식 저장소**를 직접 추가해야 한다.

> 참고: [[Docker 공식 설치 문서 (Ubuntu)](https://docs.docker.com/engine/install/ubuntu/)](https://docs.docker.com/engine/install/ubuntu/)

```bash
# 1. 기존 설치 제거
sudo apt remove docker.io docker-compose-plugin -y

# 2. 필수 패키지 설치
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# 3. Docker 공식 GPG 키 추가
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 4. Docker 공식 저장소 추가
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. 설치
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 6. 설치 확인
docker --version          # Docker version 29.3.1, build c2be9cc
docker compose version    # Docker Compose version v5.1.1
```

---

## 2. EC2 사용자 권한 설정

Docker 명령어는 기본적으로 `root` 권한이 필요하다.  
CI/CD 자동배포 스크립트가 `sudo` 없이 `docker` 명령을 실행하려면 EC2 사용자(`ubuntu`)를 `docker` 그룹에 추가해야 한다.

> 참고: [[Docker 후설치 단계 (Linux)](https://docs.docker.com/engine/install/linux-postinstall/)](https://docs.docker.com/engine/install/linux-postinstall/)

```bash
# ubuntu 유저를 docker 그룹에 추가
sudo usermod -aG docker ubuntu

# 그룹 변경 즉시 반영 (재로그인 없이)
newgrp docker

# .env 파일 권한 보호
chmod 600 ~/app/.env
```

---

## 3. DuckDNS 도메인 + HTTPS 인증서 발급

### 도메인 설정

[[duckdns.org](https://www.duckdns.org/)](https://www.duckdns.org)에서 무료 도메인 발급 후, EC2 **탄력적 IP**를 등록한다.

- 도메인: `malbeot.duckdns.org`

### 인증서 발급 순서

```bash
# 1. nginx만 먼저 실행 (certbot이 nginx를 통해 도메인 소유권 확인)
docker compose up -d nginx

# 2. certbot으로 인증서 발급
docker run --rm \
  -v ~/app/certbot/conf:/etc/letsencrypt \
  -v ~/app/certbot/www:/var/www/certbot \
  certbot/certbot certonly \
  --webroot -w /var/www/certbot \
  -d malbeot.duckdns.org \
  --email solrim.na@gmail.com \
  --agree-tos --no-eff-email

# 3. 전체 서비스 실행
docker compose up -d
```

> ⚠️ nginx.conf에 `/.well-known/acme-challenge/` location 블록과  
> docker-compose.yml에 certbot 볼륨 마운트가 없으면 인증이 실패한다.  
> → [[Docker 구성]] 참고 / 자세한 트러블슈팅은 [[자주 겪은 오류 모음]] 참고

---

## 4. GitHub Actions CI/CD

### 배포 흐름

```
main 브랜치 push
  → GitHub Actions 트리거
  → Docker 이미지 빌드 & Docker Hub push  (solrim/malbeot-diary:latest)
  → EC2 SSH 접속
  → docker pull & docker compose up -d
```

### GitHub Secrets 등록

```
GitHub 레포 → Settings → Secrets and variables → Actions → New repository secret
```

| Secret 이름 | 값 |
|------------|-----|
| `DOCKER_USERNAME` | Docker Hub 사용자명 |
| `DOCKER_PASSWORD` | Docker Hub 비밀번호 |
| `EC2_HOST` | EC2 **탄력적 IP** ← 반드시 탄력적 IP로 설정 |
| `EC2_USER` | `ubuntu` |
| `EC2_SSH_KEY` | EC2 접속용 SSH 개인키 (PEM 파일 전체 내용) |

> **주의**: `EC2_HOST`에 일반 퍼블릭 IP를 사용하면 EC2 재시작 시 IP가 바뀌어 배포가 실패한다.  
> 반드시 **탄력적 IP(Elastic IP)** 를 할당하고 등록해야 한다.

### Docker Hub 레포 생성

[[hub.docker.com](https://hub.docker.com/)](https://hub.docker.com) → **Create repository** → 이름: `malbeot-diary` (Public)