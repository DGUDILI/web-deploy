# AWS 배포 가이드 — DGUDILI Web

GitHub 설정부터 EC2 운영까지 전체 절차를 순서대로 정리합니다.

---

## 전체 흐름

```
[로컬] git push (main)
    ↓
[GitHub Actions] SSH로 EC2 접속
    ↓
[EC2] git pull → docker compose up --build -d
    ↓
[브라우저] http://<Elastic IP> 접속
```

---

## Step 1. GitHub 저장소 준비

### 1-1. .github/workflows 폴더 생성

프로젝트 루트에 아래 경로로 파일을 만듭니다.

```
Origin_StackDILI/
└── .github/
    └── workflows/
        └── deploy.yml
```

### 1-2. deploy.yml 작성

```yaml
name: Deploy to EC2

on:
  push:
    branches: [main]
    paths:
      - 'webapp/**'   # webapp 폴더 변경 시에만 배포 트리거

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: SSH & Deploy
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd ~/Origin_StackDILI/webapp
            git pull origin main
            docker compose up --build -d
            docker image prune -f
```

### 1-3. GitHub Secrets 등록

GitHub 저장소 → **Settings → Secrets and variables → Actions → New repository secret**

| Secret 이름 | 값 |
|------------|-----|
| `EC2_HOST` | EC2 Elastic IP 주소 (예: `13.124.xx.xx`) |
| `EC2_USER` | `ubuntu` (Ubuntu AMI 기준) |
| `EC2_SSH_KEY` | `.pem` 파일 전체 내용 (`-----BEGIN RSA PRIVATE KEY-----` 포함) |

> `.pem` 파일 내용 복사: `cat ~/Downloads/your-key.pem` 출력 결과 전체를 붙여넣기

---

## Step 2. AWS EC2 인스턴스 생성

### 2-1. 인스턴스 설정

AWS Console → EC2 → Launch Instance

| 항목 | 설정값 |
|------|--------|
| Name | `dgudili-web` |
| AMI | Ubuntu Server 22.04 LTS |
| Instance type | `t3.large` (8GB RAM — PyTorch 추론 최소 사양) |
| Key pair | 새로 생성 후 `.pem` 다운로드 (분실 시 재접속 불가) |
| Storage | **40GB** (기본 8GB는 Docker 이미지 용량 부족) |

### 2-2. 보안 그룹 설정

**Inbound rules:**

| 포트 | 프로토콜 | 소스 | 용도 |
|------|---------|------|------|
| 22 | TCP | 내 IP (`My IP` 선택) | SSH 접속 |
| 80 | TCP | 0.0.0.0/0 | HTTP |
| 443 | TCP | 0.0.0.0/0 | HTTPS (추후 인증서 연결 시) |

> 백엔드 8000 포트는 **열지 않습니다** — Docker 내부 네트워크로만 통신합니다.

### 2-3. Elastic IP 연결

EC2 → **Elastic IPs → Allocate Elastic IP address → Associate**

- 대상: 방금 만든 인스턴스 선택
- 연결 후 이 IP가 영구 주소가 됩니다 (인스턴스 재시작해도 유지)

---

## Step 3. EC2 초기 환경 설정

### 3-1. SSH 접속

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<Elastic IP>
```

### 3-2. Docker 설치

```bash
# 패키지 업데이트
sudo apt-get update

# Docker 설치
sudo apt-get install -y docker.io docker-compose-plugin

# sudo 없이 docker 명령 사용 가능하도록 권한 추가
sudo usermod -aG docker ubuntu

# 권한 적용을 위해 재접속
exit
ssh -i your-key.pem ubuntu@<Elastic IP>

# 설치 확인
docker --version
docker compose version
```

### 3-3. 코드 클론

```bash
git clone https://github.com/<your-org>/Origin_StackDILI.git
cd Origin_StackDILI/webapp
```

> Private 저장소인 경우 GitHub Personal Access Token(PAT) 또는 Deploy Key 설정이 필요합니다.
> PAT 사용 시: `git clone https://<PAT>@github.com/<your-org>/Origin_StackDILI.git`

---

## Step 4. 환경변수 설정

`webapp/docker-compose.yml`의 ALLOWED_ORIGINS를 실제 IP로 수정합니다.

```bash
# EC2에서 직접 편집
nano ~/Origin_StackDILI/webapp/docker-compose.yml
```

변경 전:
```yaml
- ALLOWED_ORIGINS=http://localhost:3000
```

변경 후:
```yaml
- ALLOWED_ORIGINS=http://<Elastic IP>
```

> 나중에 도메인을 연결하면 `https://your-domain.com` 으로 교체합니다.

---

## Step 5. 첫 배포 (수동)

```bash
cd ~/Origin_StackDILI/webapp

# 빌드 및 실행 (첫 빌드는 PyTorch 다운로드로 10~15분 소요)
docker compose up --build -d

# 로그 확인
docker compose logs -f

# 헬스체크 (backend 준비 완료 확인)
curl http://localhost:8000/health
```

브라우저에서 `http://<Elastic IP>` 접속 → 프론트엔드 화면 확인

---

## Step 6. CI/CD 동작 확인

로컬에서 코드 수정 후 push:

```bash
git add webapp/
git commit -m "feat: 배포 테스트"
git push origin main
```

GitHub → **Actions 탭**에서 워크플로우 실행 상태 확인
- 초록 체크 → 배포 성공
- 빨간 X → Actions 로그에서 오류 확인

---

## 자주 쓰는 EC2 관리 명령

```bash
# 컨테이너 상태 확인
docker compose ps

# 실시간 로그 (Ctrl+C로 종료)
docker compose logs -f

# 수동 재배포
cd ~/Origin_StackDILI/webapp
git pull origin main
docker compose up --build -d

# 컨테이너 재시작 (코드 변경 없이)
docker compose restart

# 컨테이너 중지
docker compose down

# 디스크 정리 (오래된 이미지 삭제)
docker image prune -f
```

---

## 트러블슈팅

### 백엔드가 시작되지 않을 때
```bash
# 백엔드 로그만 확인
docker compose logs backend

# 모델 가중치 파일 존재 확인
ls ~/Origin_StackDILI/webapp/backend/weights/
```

### 디스크 용량 부족
```bash
df -h                         # 전체 용량 확인
docker system df              # Docker 사용 용량 확인
docker system prune -f        # 미사용 리소스 전체 정리
```

### GitHub Actions SSH 연결 실패
- EC2 보안 그룹에서 포트 22가 GitHub Actions IP를 허용하는지 확인
- 보안 그룹 소스를 `My IP`로만 설정한 경우 `0.0.0.0/0`으로 변경 필요
  (또는 GitHub Actions IP 범위를 별도 허용)

---

## 아키텍처 요약

```
Developer
  │ git push (main / webapp/**)
  ▼
GitHub Actions
  │ SSH + docker compose up --build
  ▼
AWS EC2 t3.large (ap-northeast-2)
  │ Elastic IP   Security Group: 80, 443, 22
  │
  ├── [Container] Frontend — nginx:80
  │     React SPA 서빙
  │     /api/* → backend 프록시 (내부 네트워크)
  │
  └── [Container] Backend — uvicorn:8000
        FastAPI + PyTorch + ChemBERTa
        DILI 예측 추론
```
