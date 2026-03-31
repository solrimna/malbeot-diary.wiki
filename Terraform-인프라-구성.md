# 🏗️ Terraform 인프라 구성

> 관련 문서: [[Docker 구성]] | [[AWS EC2 배포 가이드 & CI-CD]]

---

## 개요

Terraform으로 AWS EC2 인프라를 코드로 관리한다.  
서버에 문제가 생겼을 때 `terraform apply` 한 번으로 동일한 사양의 EC2를 재생성할 수 있다.

> 참고: [Terraform 공식 문서](https://developer.hashicorp.com/terraform/docs)

---

## 디렉토리 구조

```
terraform/
  ├── main.tf             # AWS provider, Ubuntu AMI 자동 조회
  ├── variables.tf        # 변수 선언 (이름/타입만)
  ├── terraform.tfvars    # 실제 값 (gitignore — git에 올라가지 않음)
  ├── security_group.tf   # 방화벽 (22 / 80 / 443 포트)
  ├── ec2.tf              # EC2 t3.micro + Elastic IP + Docker 자동설치
  └── outputs.tf          # apply 후 IP, SSH 명령어 출력, 실행해주는 파일X, 그저 예시
```

---

## .gitignore 처리 파일

| 파일 | 이유 |
|------|------|
| `.terraform/` | `terraform init` 시 자동 생성되는 provider 바이너리 (~100MB). `node_modules/`와 동일한 성격 |
| `terraform.tfstate` | `terraform apply` 후 생성되는 인프라 현재 상태 파일. EC2 ID, IP 등 민감 정보 포함 가능 |
| `terraform.tfstate.backup` | tfstate 백업본, 같은 이유 |
| `terraform.tfvars` | 현재는 민감한 값이 없더라도 나중에 비밀키 등 추가될 수 있어 관행상 제외 |

나머지 `.tf` 파일(`main.tf`, `variables.tf`, `ec2.tf` 등)은 git에 포함된다.

---

## 로컬 환경 설정 (Windows)

### 1. Terraform 및 AWS CLI 설치

```cmd
winget install HashiCorp.Terraform
winget install Amazon.AWSCLI
```

설치 후 **cmd 창을 새로 열어야** PATH가 적용된다.

### 2. AWS 자격증명 설정

```cmd
aws configure
```

| 항목 | 값 |
|------|----|
| AWS Access Key ID | AWS 콘솔 → 우측 상단 계정명 → 보안 자격 증명 → 액세스 키 만들기 |
| AWS Secret Access Key | 위에서 발급할 때 같이 생성된 Secret key |
| Default region name | `ap-northeast-2` |
| Default output format | (공백 Enter) |

> 액세스 키 발급 시 사용 목적은 **Command Line Interface(CLI)** 선택.

---

## 사용 순서

```cmd
cd terraform
terraform init      # AWS provider 다운로드
terraform plan      # 생성/변경/삭제될 리소스 미리 확인 (실제 변경 없음)
terraform apply     # 실제 리소스 생성
```

> ⚠️ `terraform plan`은 아무것도 만들지 않는다. 운영 중인 서비스에 영향 없이 설정 검증 가능.  
> **apply 전에 항상 plan 먼저** 확인하는 습관을 들일 것.

---

## Elastic IP 관련 주의사항

Elastic IP는 인스턴스에 붙어있는 것이지, 인스턴스 자체가 아니다.

| 상황 | 결과 |
|------|------|
| 인스턴스 중지(stop) 후 재시작 | 볼륨(디스크) 유지, 데이터 그대로 |
| `terraform apply`로 새 인스턴스 생성 | 완전히 새 EC2 — DB / Redis / 컨테이너 데이터 없음 |

`terraform apply`로 새 인스턴스를 만들면 **새 Elastic IP가 새로 할당**된다.  
기존 Elastic IP를 재활용하려면 `ec2.tf`에서 기존 EIP를 가져다 붙이는 방식으로 변경해야 한다.

현재 프로젝트는 Elastic IP 정보를 `terraform.tfvars`로 변수 처리하여 관리한다.

### Elastic IP 변경 시 수동 업데이트 필요 항목

`terraform apply` 후 터미널에 출력되는 새 IP를 아래 두 곳에 반영한다.

```
1. GitHub Secrets → EC2_HOST 값 수정
2. DuckDNS → malbeot.duckdns.org IP 수정
```

---

## 새 인스턴스 생성 전 DB 백업

`terraform apply`로 새 인스턴스를 생성하면 기존 PostgreSQL 데이터가 사라진다.  
운영 중인 서비스를 교체할 때는 반드시 아래 순서를 따른다.

```bash
# 1. DB 백업
docker exec <db_container> pg_dump -U <user> <dbname> > backup.sql

# 2. terraform apply로 새 인스턴스 생성

# 3. 새 인스턴스에서 백업 복원
docker exec -i <db_container> psql -U <user> <dbname> < backup.sql
```

---

## 핵심 개념 정리

| 개념 | 설명 |
|------|------|
| 키페어 (PEM) | 한 번 만들어두면 계속 재사용. AWS 계정에 등록된 상태로 유지 |
| Terraform | 인프라를 코드로 찍어내는 도구. 부수고 다시 만들 때 유용 |
| Elastic IP | 인스턴스가 바뀌어도 IP는 그대로 유지 가능 (단, 재연결 필요) |

---

## 알아두면 좋은 명령어

```cmd
terraform destroy   # 만들어진 리소스 전부 삭제
                    # ⚠️ 실수로 실행하면 서버가 삭제되므로 주의
```

> **tfstate 백업**: `terraform.tfstate`는 gitignore 대상이지만 중요한 파일이다.  
> 팀 프로젝트 규모가 커지면 S3에 저장하는 것이 정석.  
> 참고: [Terraform Remote State (S3)](https://developer.hashicorp.com/terraform/language/state/remote)