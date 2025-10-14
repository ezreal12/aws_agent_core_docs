# AWS CLI 설치 및 설정 가이드

## 개요

Amazon Web Services Command Line Interface (AWS CLI)는 AWS 서비스를 관리하기 위한 통합 명령줄 도구입니다. AWS CLI를 통해 다양한 AWS 서비스를 스크립트화하고 자동화할 수 있습니다.

## AWS CLI 버전

- **AWS CLI v2**: 현재 권장 버전, 향상된 보안성과 새로운 기능 포함
- **AWS CLI v1**: 레거시 버전, 유지보수 모드

본 가이드는 AWS CLI v2를 기준으로 작성되었습니다.

## 1. 시스템 요구사항

### Linux 시스템 요구사항
- **압축 해제 도구**: unzip 명령어 또는 동등한 도구
- **필수 라이브러리**: glibc, groff, less (대부분의 Linux 배포판에 기본 포함)
- **지원 배포판**: 
  - CentOS (64-bit)
  - Fedora (64-bit)
  - Ubuntu (64-bit)
  - Amazon Linux 1
  - Amazon Linux 2
  - Amazon Linux 2023
  - Linux ARM (64-bit)

## 2. AWS CLI v2 설치

### 2.1 빠른 설치 (Linux)

```bash
# AWS CLI v2 다운로드 및 설치
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### 2.2 단계별 설치 (검증 포함)

#### 단계 1: AWS CLI 다운로드
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
```

#### 단계 2: GPG 키 및 서명 파일 다운로드 (선택사항, 보안 강화)
```bash
# GPG 키 파일 생성
cat > aws-cli-public-key.txt << 'EOF'
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQINBF2Cr7UBEADJZHcgusOJl7ENSyumXh85z0TRV0xJorM2B/JL0kHOyigQluUG
ZMLhENaG0bYatdrKP+3H91lvK050pXwnO/R7fB/FSTouki4ciIx5OuLlnJZIxSzx
PqGl0mkxImLNbGWoi6Lto0LYxqHN2iQtzlwTVmq9733zd3XfcXrZ3+LblHAgEt5G
TfNxEKJ8soPLyWmwDH6HWCnjZ/aIQRBTIQ05uVeEoYxSh6wOai7ss/KveoSNBbYz
gbdzoqI2Y8cgH2nbfgp3DSasaLZEdCSsIsK1u05CinE7k2qZ7KgKAUIcT/cR/grk
C6VwsnDU0OUCideXcQ8WeHutqvgZH1JgKDbznoIzeQHJD238GEu+eKhRHcz8/jeG
94zkcgJOz3KbZGYMiTh277Fvj9zzvZsbMBCedV1BTg3TqgvdX4bdkhf5cH+7NtWO
lrFj6UwAsGukBTAOxC0l/dnSmZhJ7Z1KmEWilro/gOrjtOxqRQutlIqG22TaqoPG
fYVN+en3Zwbt97kcgZDwqbuykNt64oZWc4XKCa3mprEGC3IbJTBFqglXmZ7l9ywG
EEUJYOlb2XrSuPWml39beWdKM8kzr1OjnlOm6+lpTRCBfo0wa9F8YZRhHPAkwKkX
XDeOGpWRj4ohOx0d2GWkyV5xyN14p2tQOCdOODmz80yUTgRpPVQUtOEhXQARAQAB
tCFBV1MgQ0xJIFRlYW0gPGF3cy1jbGlAYW1hem9uLmNvbT6JAlQEEwEIAD4CGwMF
CwkIBwIGFQoJCAsCBBYCAwECHgECF4AWIQT7Xbd/1cEYuAURraimMQrMRnJHXAUC
aGveYQUJDMpiLAAKCRCmMQrMRnJHXKBYD/9Ab0qQdGiO5hObchG8xh8Rpb4Mjyf6
0JrVo6m8GNjNj6BHkSc8fuTQJ/FaEhaQxj3pjZ3GXPrXjIIVChmICLlFuRXYzrXc
Pw0lniybypsZEVai5kO0tCNBCCFuMN9RsmmRG8mf7lC4FSTbUDmxG/QlYK+0IV/l
uJkzxWa+rySkdpm0JdqumjegNRgObdXHAQDWlubWQHWyZyIQ2B4U7AxqSpcdJp6I
S4Zds4wVLd1WE5pquYQ8vS2cNlDm4QNg8wTj58e3lKN47hXHMIb6CHxRnb947oJa
pg189LLPR5koh+EorNkA1wu5mAJtJvy5YMsppy2y/kIjp3lyY6AmPT1posgGk70Z
CmToEZ5rbd7ARExtlh76A0cabMDFlEHDIK8RNUOSRr7L64+KxOUegKBfQHb9dADY
qqiKqpCbKgvtWlds909Ms74JBgr2KwZCSY1HaOxnIr4CY43QRqAq5YHOay/mU+6w
hhmdF18vpyK0vfkvvGresWtSXbag7Hkt3XjaEw76BzxQH21EBDqU8WJVjHgU6ru+
DJTs+SxgJbaT3hb/vyjlw0lK+hFfhWKRwgOXH8vqducF95NRSUxtS4fpqxWVaw3Q
V2OWSjbne99A5EPEySzryFTKbMGwaTlAwMCwYevt4YT6eb7NmFhTx0Fis4TalUs+
j+c7Kg92pDx2uQ==
=OBAt
-----END PGP PUBLIC KEY BLOCK-----
EOF

# GPG 키 가져오기
gpg --import aws-cli-public-key.txt

# 서명 파일 다운로드
curl -o awscliv2.sig https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip.sig

# 서명 검증
gpg --verify awscliv2.sig awscliv2.zip
```

#### 단계 3: 압축 해제 및 설치
```bash
unzip awscliv2.zip
sudo ./aws/install
```

#### 단계 4: 설치 확인
```bash
aws --version
```

예상 출력:
```
aws-cli/2.x.x Python/3.x.x Linux/x.x.x exe/x86_64.x
```

### 2.3 기존 설치 업데이트

기존 설치를 업데이트하려면 동일한 설치 과정을 반복하면 됩니다:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install --update
```

### 2.4 Amazon Linux에서 yum 버전 제거

Amazon Linux에 미리 설치된 AWS CLI v1을 제거:

```bash
sudo yum remove awscli
```

## 3. AWS CLI 설정

### 3.1 자격 증명 설정

#### 기본 설정
```bash
aws configure
```

설정 시 입력해야 할 정보:
- **AWS Access Key ID**: IAM 사용자의 액세스 키
- **AWS Secret Access Key**: IAM 사용자의 비밀 액세스 키
- **Default region name**: 기본 AWS 리전 (예: us-east-1, ap-northeast-2)
- **Default output format**: 출력 형식 (json, yaml, text, table)

#### 프로필을 사용한 설정
```bash
# 명명된 프로필 생성
aws configure --profile myprofile

# 특정 프로필로 명령 실행
aws s3 ls --profile myprofile
```

### 3.2 환경변수를 통한 설정

```bash
export AWS_ACCESS_KEY_ID=your-access-key
export AWS_SECRET_ACCESS_KEY=your-secret-key
export AWS_DEFAULT_REGION=us-east-1
export AWS_DEFAULT_OUTPUT=json
```

### 3.3 설정 파일 위치

- **자격 증명 파일**: `~/.aws/credentials`
- **설정 파일**: `~/.aws/config`

#### credentials 파일 예제:
```ini
[default]
aws_access_key_id = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

[myprofile]
aws_access_key_id = AKIAI44QH8DHBEXAMPLE
aws_secret_access_key = je7MtGbClwBF/2Zp9Utk/h3yCo8nvbEXAMPLEKEY
```

#### config 파일 예제:
```ini
[default]
region = us-east-1
output = json

[profile myprofile]
region = ap-northeast-2
output = table
```

## 4. 기본 사용법

### 4.1 도움말 보기
```bash
# 전체 도움말
aws help

# 특정 서비스 도움말
aws s3 help

# 특정 명령 도움말
aws s3 ls help
```

### 4.2 주요 명령어 예제

#### S3 서비스 사용
```bash
# 버킷 목록 보기
aws s3 ls

# 버킷 생성
aws s3 mb s3://my-bucket-name

# 파일 업로드
aws s3 cp local-file.txt s3://my-bucket-name/

# 파일 다운로드
aws s3 cp s3://my-bucket-name/remote-file.txt ./

# 디렉토리 동기화
aws s3 sync ./local-folder s3://my-bucket-name/folder/
```

#### EC2 서비스 사용
```bash
# EC2 인스턴스 목록
aws ec2 describe-instances

# 특정 리전의 인스턴스 목록
aws ec2 describe-instances --region us-west-2

# 인스턴스 시작
aws ec2 start-instances --instance-ids i-1234567890abcdef0

# 인스턴스 중지
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
```

#### IAM 서비스 사용
```bash
# 사용자 목록
aws iam list-users

# 그룹 목록
aws iam list-groups

# 정책 목록
aws iam list-policies
```

## 5. 고급 설정

### 5.1 출력 형식 설정

```bash
# JSON 형식 (기본값)
aws s3 ls --output json

# 테이블 형식
aws s3 ls --output table

# 텍스트 형식
aws s3 ls --output text

# YAML 형식
aws s3 ls --output yaml
```

### 5.2 필터링 및 쿼리

#### JMESPath 쿼리 사용
```bash
# 특정 필드만 출력
aws ec2 describe-instances --query 'Reservations[*].Instances[*].{ID:InstanceId,State:State.Name}'

# 필터링된 결과
aws ec2 describe-instances --query 'Reservations[*].Instances[?State.Name==`running`].InstanceId'
```

#### 서버 측 필터링
```bash
# 태그로 필터링
aws ec2 describe-instances --filters "Name=tag:Environment,Values=production"

# 상태로 필터링
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running"
```

### 5.3 페이지네이션

```bash
# 페이지 크기 설정
aws s3 ls --page-size 100

# 최대 항목 수 제한
aws s3 ls --max-items 50
```

## 6. 보안 모범 사례

### 6.1 자격 증명 관리
- **루트 계정 사용 금지**: IAM 사용자 사용
- **최소 권한 원칙**: 필요한 권한만 부여
- **액세스 키 순환**: 정기적으로 액세스 키 교체
- **MFA 사용**: 가능한 경우 다중 인증 활용

### 6.2 네트워크 보안
```bash
# 특정 IP에서만 접근 허용하는 정책 예제
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": ["203.0.113.0/24", "198.51.100.0/24"]
        }
      }
    }
  ]
}
```

### 6.3 임시 자격 증명 사용

#### STS를 통한 임시 자격 증명
```bash
# 역할 가정
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/MyRole --role-session-name MySession

# 세션 토큰으로 설정
export AWS_ACCESS_KEY_ID=ASIAXXXXXXXXXXX
export AWS_SECRET_ACCESS_KEY=XXXXXXXXXXXXXXX
export AWS_SESSION_TOKEN=XXXXXXXXXXXXXXX
```

## 7. 문제 해결

### 7.1 일반적인 오류

#### "aws: command not found"
```bash
# PATH 확인
echo $PATH

# AWS CLI 설치 위치 확인
which aws

# PATH에 추가 (필요한 경우)
export PATH=$PATH:/usr/local/bin
```

#### 권한 오류
```bash
# 자격 증명 확인
aws sts get-caller-identity

# 권한 확인
aws iam get-user
aws iam list-attached-user-policies --user-name your-username
```

#### 리전 관련 오류
```bash
# 현재 설정 확인
aws configure list

# 기본 리전 설정
aws configure set region us-east-1
```

### 7.2 디버깅

```bash
# 상세 로그 출력
aws s3 ls --debug

# HTTP 요청/응답 로그
aws s3 ls --debug 2>&1 | grep -E "(DEBUG|ERROR)"
```

## 8. 성능 최적화

### 8.1 병렬 처리
```bash
# S3 동기화 시 병렬 처리 설정
aws configure set default.s3.max_concurrent_requests 20
aws configure set default.s3.max_bandwidth 100MB/s
```

### 8.2 CLI 설정 최적화
```bash
# CLI 설정 확인
aws configure list

# 프로필별 설정
aws configure set max_concurrent_requests 20 --profile myprofile
aws configure set max_bandwidth 100MB/s --profile myprofile
```

## 9. 자동화 및 스크립팅

### 9.1 스크립트 예제

#### EC2 인스턴스 관리 스크립트
```bash
#!/bin/bash

# 모든 인스턴스 시작
start_instances() {
    local instances=$(aws ec2 describe-instances \
        --query 'Reservations[*].Instances[?State.Name==`stopped`].InstanceId' \
        --output text)
    
    if [ -n "$instances" ]; then
        aws ec2 start-instances --instance-ids $instances
        echo "Starting instances: $instances"
    else
        echo "No stopped instances found"
    fi
}

# 모든 인스턴스 중지
stop_instances() {
    local instances=$(aws ec2 describe-instances \
        --query 'Reservations[*].Instances[?State.Name==`running`].InstanceId' \
        --output text)
    
    if [ -n "$instances" ]; then
        aws ec2 stop-instances --instance-ids $instances
        echo "Stopping instances: $instances"
    else
        echo "No running instances found"
    fi
}
```

#### S3 백업 스크립트
```bash
#!/bin/bash

# 날짜별 백업 폴더 생성
DATE=$(date +%Y%m%d)
BACKUP_PATH="s3://my-backup-bucket/$DATE/"

# 로컬 디렉토리를 S3에 백업
aws s3 sync /path/to/local/data $BACKUP_PATH --delete

# 백업 완료 알림
echo "Backup completed: $BACKUP_PATH"
```

## 10. 마이그레이션 및 호환성

### 10.1 AWS CLI v1에서 v2로 마이그레이션

#### 주요 변경사항
- Python 2.7 지원 중단
- 일부 출력 형식 변경
- 새로운 기능 추가 (자동완성, 대화형 모드 등)

#### 마이그레이션 단계
```bash
# 현재 v1 설정 백업
cp ~/.aws/config ~/.aws/config.backup
cp ~/.aws/credentials ~/.aws/credentials.backup

# v1 제거 (필요한 경우)
sudo pip uninstall awscli

# v2 설치 (위 설치 섹션 참조)

# 설정 확인 및 테스트
aws --version
aws configure list
```

## 11. 추가 리소스

### 11.1 공식 문서
- [AWS CLI 사용자 가이드](https://docs.aws.amazon.com/cli/latest/userguide/)
- [AWS CLI 명령 참조](https://docs.aws.amazon.com/cli/latest/reference/)
- [AWS CLI GitHub 저장소](https://github.com/aws/aws-cli)

### 11.2 유용한 도구
- **AWS Shell**: 대화형 AWS CLI 환경
- **AWS CloudShell**: 브라우저 기반 셸 환경
- **AWS Tools for PowerShell**: Windows PowerShell 사용자용

### 11.3 커뮤니티 리소스
- AWS CLI 예제 스크립트 모음
- AWS 커뮤니티 포럼
- Stack Overflow AWS CLI 태그

---

## 요약

AWS CLI는 AWS 서비스를 효율적으로 관리하고 자동화하는 핵심 도구입니다. 본 가이드를 통해 설치부터 고급 사용법까지 단계적으로 학습하여 AWS 인프라를 효과적으로 관리할 수 있습니다.
