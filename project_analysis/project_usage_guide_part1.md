# Amazon Bedrock AgentCore 프로젝트 사용 방법 가이드 - Part 1: 설치 및 초기 설정

## 목차
- Part 1: 설치 및 초기 설정 (현재 문서)
- Part 2: 기본 에이전트 구현 및 배포
- Part 3: 고급 기능 활용 (Memory, Tools, Gateway)
- Part 4: 프레임워크 통합 및 프로덕션 배포
- Part 5: 모니터링, 디버깅 및 최적화

---

## 1. 시스템 요구사항 및 사전 준비

### 1.1 하드웨어 요구사항

#### 개발 환경
```bash
최소 요구사항:
├── CPU: 2 cores (Intel/AMD x86_64 또는 ARM64)
├── RAM: 4GB (8GB 권장)
├── Storage: 10GB 여유 공간
├── Network: 인터넷 연결 (AWS 서비스 접근)
└── OS: Linux, macOS, Windows (WSL2)

권장 요구사항:
├── CPU: 4+ cores
├── RAM: 16GB+
├── Storage: SSD 50GB+
├── Network: 고속 인터넷 (1Gbps+)
└── Docker: 컨테이너 지원
```

#### 프로덕션 환경
```bash
최소 프로덕션 환경:
├── AWS Account: 활성 AWS 계정
├── IAM Permissions: BedrockAgentCore 서비스 접근 권한
├── VPC: 격리된 네트워크 환경
├── Security Groups: 적절한 방화벽 설정
└── Load Balancer: 고가용성을 위한 로드 밸런서

확장 가능한 프로덕션 환경:
├── Multi-AZ Deployment: 다중 가용 영역 배포
├── Auto Scaling: 자동 스케일링 설정
├── Monitoring: CloudWatch, X-Ray 통합
├── CI/CD Pipeline: 자동 배포 파이프라인
└── Disaster Recovery: 재해 복구 계획
```

### 1.2 소프트웨어 요구사항

#### Python 환경
```bash
# Python 버전 확인
python --version  # Python 3.10+ 필수

# 지원되는 Python 버전
지원 버전:
├── Python 3.10.x (최소 요구사항)
├── Python 3.11.x (권장)
├── Python 3.12.x (최신, 성능 최적화)
└── Python 3.13.x (베타 지원)

비지원 버전:
├── Python 3.9 이하 (EOL)
├── Python 2.x (완전 비지원)
└── PyPy (공식 지원 예정)
```

#### 필수 도구 설치
```bash
# 1. AWS CLI 설치 (최신 버전)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# AWS CLI 버전 확인
aws --version  # aws-cli/2.15.0+ 권장

# 2. Docker 설치 (선택적, 컨테이너 개발용)
# Ubuntu/Debian
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# macOS
brew install docker

# 3. Git 설치
sudo apt-get install git  # Ubuntu/Debian
brew install git         # macOS

# 4. 개발 도구
sudo apt-get install build-essential python3-dev  # Ubuntu/Debian
xcode-select --install                             # macOS
```

### 1.3 AWS 계정 및 권한 설정

#### AWS 계정 준비
```bash
# 1. AWS 계정 생성 (없는 경우)
# https://aws.amazon.com/console/ 에서 계정 생성

# 2. 결제 정보 등록
# AWS 프리 티어 활용 권장

# 3. MFA (Multi-Factor Authentication) 설정
# 보안 강화를 위해 필수 권장
```

#### IAM 사용자 생성 및 권한 설정
```bash
# AWS CLI로 IAM 사용자 생성 (관리자 권한이 있는 경우)
aws iam create-user --user-name bedrock-agentcore-developer

# 프로그래밍 방식 액세스 키 생성
aws iam create-access-key --user-name bedrock-agentcore-developer
```

**필수 IAM 정책 (JSON)**:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "BedrockAgentCoreFullAccess",
            "Effect": "Allow",
            "Action": [
                "bedrock-agentcore:*"
            ],
            "Resource": "*"
        },
        {
            "Sid": "BedrockModelAccess",
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream",
                "bedrock:GetFoundationModel",
                "bedrock:ListFoundationModels"
            ],
            "Resource": "*"
        },
        {
            "Sid": "SupportingServices",
            "Effect": "Allow",
            "Action": [
                "iam:PassRole",
                "iam:GetRole",
                "iam:CreateRole",
                "iam:AttachRolePolicy",
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents",
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams",
                "cloudwatch:PutMetricData",
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:ListMetrics",
                "ecr:GetAuthorizationToken",
                "ecr:BatchCheckLayerAvailability",
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage",
                "ecs:CreateCluster",
                "ecs:CreateService",
                "ecs:UpdateService",
                "ecs:DescribeClusters",
                "ecs:DescribeServices",
                "ecs:DescribeTasks",
                "ecs:ListTasks"
            ],
            "Resource": "*"
        }
    ]
}
```

#### AWS CLI 설정
```bash
# AWS CLI 자격 증명 구성
aws configure

# 입력 정보:
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json

# 설정 확인
aws sts get-caller-identity

# 예상 출력:
{
    "UserId": "AIDACKCEVSQ6C2EXAMPLE",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/bedrock-agentcore-developer"
}
```

### 1.4 Bedrock 모델 접근 활성화

#### 콘솔을 통한 모델 접근 활성화
```bash
# 1. AWS 콘솔에서 Amazon Bedrock 서비스로 이동
# 2. "Model access" 메뉴 선택
# 3. 다음 모델들에 대해 접근 요청:

필수 모델:
├── Anthropic
│   ├── Claude 3.5 Sonnet
│   ├── Claude 3.5 Haiku  
│   └── Claude 3 Opus
├── Amazon Nova (Preview)
│   ├── Nova Pro
│   ├── Nova Lite
│   └── Nova Micro
└── Amazon Titan
    ├── Titan Text G1 - Express
    └── Titan Embeddings G1 - Text

선택적 모델:
├── Meta Llama 3.1 (70B, 8B)
├── Cohere Command R+
└── Mistral Large 2
```

#### CLI를 통한 모델 접근 확인
```bash
# 사용 가능한 모델 목록 조회
aws bedrock list-foundation-models --region us-west-2

# 특정 모델 접근 확인
aws bedrock get-foundation-model \
    --model-identifier anthropic.claude-3-5-sonnet-20241022-v2:0 \
    --region us-west-2

# 모델 호출 테스트
aws bedrock-runtime invoke-model \
    --model-id anthropic.claude-3-5-haiku-20241022-v1:0 \
    --body '{"anthropic_version": "bedrock-2023-05-31", "max_tokens": 100, "messages": [{"role": "user", "content": "Hello"}]}' \
    --content-type application/json \
    --accept application/json \
    --region us-west-2 \
    output.json

# 응답 확인
cat output.json
```

## 2. 패키지 설치 및 환경 구성

### 2.1 가상 환경 설정

#### Python 가상 환경 생성
```bash
# 프로젝트 디렉토리 생성
mkdir my-agentcore-project
cd my-agentcore-project

# 가상 환경 생성 (venv 사용)
python -m venv agentcore-env

# 가상 환경 활성화
# Linux/macOS
source agentcore-env/bin/activate

# Windows
agentcore-env\Scripts\activate

# 가상 환경 활성화 확인
which python  # 가상환경 경로가 출력되어야 함
python --version  # Python 3.10+ 확인
```

#### 고급 가상 환경 관리 (선택적)
```bash
# Poetry를 사용한 의존성 관리 (권장)
pip install poetry

# Poetry 프로젝트 초기화
poetry init

# pyproject.toml 예시
[tool.poetry]
name = "my-agentcore-project"
version = "0.1.0"
description = "AgentCore 기반 AI 에이전트"
authors = ["Your Name <your.email@example.com>"]

[tool.poetry.dependencies]
python = "^3.10"
bedrock-agentcore = "^0.1.7"
strands-agents = "^1.1.0"

[tool.poetry.group.dev.dependencies]
pytest = "^7.4.0"
black = "^23.0.0"
ruff = "^0.1.0"
mypy = "^1.6.0"

# Poetry로 의존성 설치
poetry install
```

### 2.2 AgentCore SDK 설치

#### 기본 설치
```bash
# 최신 안정 버전 설치
pip install bedrock-agentcore

# 특정 버전 설치
pip install bedrock-agentcore==0.1.7

# 개발 버전 설치 (최신 기능)
pip install bedrock-agentcore --pre

# 설치 확인
python -c "import bedrock_agentcore; print(bedrock_agentcore.__version__)"
```

#### 추가 종속성 설치
```bash
# 프레임워크별 종속성
pip install strands-agents       # Strands Agents 프레임워크
pip install langchain           # LangChain 통합
pip install langgraph          # LangGraph 통합  
pip install crewai             # CrewAI 통합
pip install llama-index        # LlamaIndex 통합

# 개발 도구
pip install pytest pytest-asyncio  # 테스트 프레임워크
pip install black ruff mypy        # 코드 품질 도구
pip install jupyter                # Jupyter Notebook
pip install ipython               # 향상된 Python REPL

# 모니터링 및 관찰 가능성
pip install aws-opentelemetry-distro-genai-beta  # OpenTelemetry
pip install aws-xray-sdk                        # AWS X-Ray
pip install prometheus-client                   # Prometheus 메트릭

# 전체 종속성을 requirements.txt로 관리
cat > requirements.txt << 'EOF'
# Core AgentCore
bedrock-agentcore>=0.1.7
strands-agents>=1.1.0

# AI Frameworks
langchain>=0.1.0
langgraph>=0.0.40
crewai>=0.1.0
llama-index>=0.9.0

# AWS Integration  
boto3>=1.34.0
botocore>=1.34.0
aws-opentelemetry-distro-genai-beta>=0.1.2
aws-xray-sdk>=2.12.0

# Development Tools
pytest>=7.4.0
pytest-asyncio>=0.21.0
black>=23.0.0
ruff>=0.1.0
mypy>=1.6.0
jupyter>=1.0.0

# Monitoring
prometheus-client>=0.19.0
opentelemetry-api>=1.20.0
opentelemetry-sdk>=1.20.0

# Optional: Performance
uvloop>=0.19.0  # Linux/macOS only
orjson>=3.9.0   # Fast JSON parsing
EOF

# requirements.txt로 설치
pip install -r requirements.txt
```

### 2.3 개발 환경 설정

#### IDE 설정 (VS Code)
```bash
# VS Code 설치 (Ubuntu/Debian)
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/trusted.gpg.d/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code

# 필수 VS Code 확장 프로그램
code --install-extension ms-python.python
code --install-extension ms-python.pylint  
code --install-extension ms-python.black-formatter
code --install-extension charliermarsh.ruff
code --install-extension ms-python.mypy-type-checker
code --install-extension amazonwebservices.aws-toolkit-vscode
```

#### VS Code 작업 공간 설정
```json
// .vscode/settings.json
{
    "python.defaultInterpreterPath": "./agentcore-env/bin/python",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": false,
    "python.linting.ruffEnabled": true,
    "python.formatting.provider": "black",
    "python.formatting.blackArgs": ["--line-length", "120"],
    "python.testing.pytestEnabled": true,
    "python.testing.pytestArgs": ["tests/"],
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    },
    "files.exclude": {
        "**/__pycache__": true,
        "**/*.pyc": true,
        ".pytest_cache": true,
        ".mypy_cache": true,
        "agentcore-env/": true
    }
}
```

#### 프로젝트 구조 설정
```bash
# 표준 프로젝트 구조 생성
mkdir -p {src,tests,docs,scripts,config}

# 프로젝트 구조
my-agentcore-project/
├── src/                    # 소스 코드
│   └── my_agent/
│       ├── __init__.py
│       ├── agent.py        # 메인 에이전트 로직
│       ├── handlers/       # 요청 핸들러
│       ├── services/       # 비즈니스 서비스
│       └── utils/          # 유틸리티 함수
├── tests/                  # 테스트 코드
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── docs/                   # 문서
├── scripts/                # 배포 스크립트
├── config/                 # 설정 파일
├── .env.example           # 환경 변수 템플릿
├── .gitignore            # Git 무시 파일
├── requirements.txt       # Python 종속성
├── pyproject.toml        # 프로젝트 메타데이터
└── README.md             # 프로젝트 설명서

# 기본 파일들 생성
touch src/my_agent/__init__.py
touch src/my_agent/agent.py
touch tests/__init__.py
touch .env.example
```

### 2.4 환경 변수 및 구성

#### 환경 변수 템플릿
```bash
# .env.example 파일 내용
cat > .env.example << 'EOF'
# AWS Configuration
AWS_REGION=us-west-2
AWS_PROFILE=default

# AgentCore Configuration
AGENTCORE_LOG_LEVEL=INFO
AGENTCORE_DEBUG=false
AGENTCORE_TIMEOUT=300

# Memory Service
MEMORY_ID=your-memory-id-here
MEMORY_NAMESPACE=default

# Identity Service  
IDENTITY_PROVIDER=your-provider-name
WORKLOAD_NAME=your-workload-name

# Tools Configuration
CODE_INTERPRETER_TIMEOUT=300
BROWSER_TOOL_TIMEOUT=30

# Monitoring
ENABLE_XRAY=true
ENABLE_METRICS=true
METRICS_NAMESPACE=MyAgent

# Development
DEVELOPMENT_MODE=true
RELOAD_ON_CHANGE=true
PORT=8080
HOST=0.0.0.0
EOF

# 실제 환경 변수 파일 생성 (Git에서 제외)
cp .env.example .env

# .env 파일 편집 (실제 값으로 채우기)
nano .env
```

#### 구성 파일 관리
```python
# config/settings.py - 구성 관리 클래스
import os
from typing import Optional
from pydantic import BaseSettings, Field

class AgentCoreSettings(BaseSettings):
    """AgentCore 설정 관리"""
    
    # AWS 설정
    aws_region: str = Field(default="us-west-2", env="AWS_REGION")
    aws_profile: Optional[str] = Field(default=None, env="AWS_PROFILE")
    
    # AgentCore 설정
    log_level: str = Field(default="INFO", env="AGENTCORE_LOG_LEVEL")
    debug: bool = Field(default=False, env="AGENTCORE_DEBUG")
    timeout: int = Field(default=300, env="AGENTCORE_TIMEOUT")
    
    # Memory 설정
    memory_id: Optional[str] = Field(default=None, env="MEMORY_ID")
    memory_namespace: str = Field(default="default", env="MEMORY_NAMESPACE")
    
    # 서버 설정
    host: str = Field(default="0.0.0.0", env="HOST")
    port: int = Field(default=8080, env="PORT")
    
    class Config:
        env_file = ".env"
        case_sensitive = False

# 전역 설정 인스턴스
settings = AgentCoreSettings()
```

---

*Part 1 완료. 다음 Part 2에서는 기본 에이전트 구현 및 배포를 다룹니다.*
