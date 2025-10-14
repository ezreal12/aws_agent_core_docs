# Amazon Bedrock AgentCore 배포 및 운영 가이드

## 1. 배포 개요

Amazon Bedrock AgentCore는 로컬 개발부터 엔터프라이즈 프로덕션 환경까지 다양한 배포 옵션을 제공합니다. 이 가이드는 전체 배포 라이프사이클을 다룹니다.

## 2. 배포 아키텍처

### 2.1 배포 환경 구분
- **로컬 개발**: Docker 기반 로컬 테스트
- **스테이징**: AgentCore Starter Toolkit 활용
- **프로덕션**: AWS CDK 기반 Infrastructure as Code

### 2.2 핵심 배포 컴포넌트
```
┌─────────────────────────────────────────────────────────┐
│                   AWS Cloud                            │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  AgentCore      │  │  AgentCore      │              │
│  │  Runtime        │  │  Gateway        │              │
│  └─────────────────┘  └─────────────────┘              │
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  AgentCore      │  │  AgentCore      │              │
│  │  Memory         │  │  Identity       │              │
│  └─────────────────┘  └─────────────────┘              │
│  ┌─────────────────────────────────────────────────────┐│
│  │           Observability & Monitoring                ││
│  └─────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

## 3. 사전 요구사항

### 3.1 개발 환경
```bash
# Python 3.10+ 설치 확인
python --version

# AWS CLI 설치 및 구성
aws configure

# Docker 설치 확인
docker --version

# 필수 권한 확인
aws sts get-caller-identity
```

### 3.2 AWS 권한 설정
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock-agentcore:*",
        "bedrock:*",
        "iam:CreateRole",
        "iam:AttachRolePolicy",
        "ecr:*",
        "logs:*",
        "cloudwatch:*"
      ],
      "Resource": "*"
    }
  ]
}
```

### 3.3 모델 접근 권한
Amazon Bedrock 콘솔에서 다음 모델에 대한 접근 활성화:
- Anthropic Claude 4.0 Sonnet
- Anthropic Claude 3.5 Haiku

## 4. 로컬 개발 배포

### 4.1 기본 설정
```bash
# 프로젝트 생성
mkdir my-agent
cd my-agent

# 가상 환경 설정
python -m venv .venv
source .venv/bin/activate

# 의존성 설치
pip install bedrock-agentcore strands-agents
```

### 4.2 최소 에이전트 구현
```python
# app.py
from bedrock_agentcore import BedrockAgentCoreApp
from strands import Agent

app = BedrockAgentCoreApp()
agent = Agent()

@app.entrypoint
def invoke(payload):
    user_message = payload.get("prompt", "Hello!")
    result = agent(user_message)
    return {"result": result.message}

if __name__ == "__main__":
    app.run()
```

### 4.3 로컬 테스트
```bash
# 에이전트 실행
python app.py

# 다른 터미널에서 테스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello, World!"}'
```

## 5. AgentCore Starter Toolkit 배포

### 5.1 도구 설치
```bash
pip install bedrock-agentcore-starter-toolkit
```

### 5.2 프로젝트 구성
```bash
# 프로젝트 구성
agentcore configure -e app.py

# 생성된 .bedrock_agentcore.yaml 확인
cat .bedrock_agentcore.yaml
```

### 5.3 배포 실행
```bash
# 배포
agentcore launch

# 상태 확인
agentcore status

# 테스트
agentcore invoke '{"prompt": "Test deployment"}'
```

### 5.4 모니터링
```bash
# 로그 확인
agentcore logs

# 메트릭 확인
agentcore metrics
```

## 6. 프로덕션 배포

### 6.1 컨테이너화
#### Dockerfile 작성
```dockerfile
FROM public.ecr.aws/docker/library/python:3.12-slim

WORKDIR /app

# 의존성 복사 및 설치
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 애플리케이션 코드 복사
COPY . .

# 비루트 사용자 생성
RUN useradd -m -u 1000 agentcore
USER agentcore

EXPOSE 8080

# OpenTelemetry 계측 활성화
CMD ["opentelemetry-instrument", "python", "app.py"]
```

#### requirements.txt
```txt
bedrock-agentcore>=0.1.7
strands-agents>=1.1.0
aws-opentelemetry-distro-genai-beta>=0.1.2
aws-xray-sdk>=2.12.0
```

### 6.2 ECR 이미지 빌드 및 푸시
```bash
# ECR 레지스트리 생성
aws ecr create-repository --repository-name my-agent

# Docker 이미지 빌드
docker build -t my-agent .

# ECR 로그인
aws ecr get-login-password --region us-west-2 | \
  docker login --username AWS --password-stdin \
  <account>.dkr.ecr.us-west-2.amazonaws.com

# 이미지 태깅 및 푸시
docker tag my-agent:latest <account>.dkr.ecr.us-west-2.amazonaws.com/my-agent:latest
docker push <account>.dkr.ecr.us-west-2.amazonaws.com/my-agent:latest
```

### 6.3 Runtime 배포
```python
# deploy_runtime.py
import boto3
import json

def deploy_agent_runtime():
    client = boto3.client('bedrock-agentcore')
    
    response = client.create_agent_runtime(
        agentRuntimeName='my-agent-production',
        containerImageUri='<account>.dkr.ecr.us-west-2.amazonaws.com/my-agent:latest',
        executionRoleArn='arn:aws:iam::<account>:role/AgentCoreExecutionRole',
        environmentVariables={
            'AWS_REGION': 'us-west-2',
            'LOG_LEVEL': 'INFO'
        }
    )
    
    print(f"Agent Runtime ARN: {response['agentRuntimeArn']}")
    return response

if __name__ == "__main__":
    deploy_agent_runtime()
```

## 7. 서비스별 배포 가이드

### 7.1 Memory 서비스 배포
```python
from bedrock_agentcore.memory import MemoryClient

def setup_memory():
    client = MemoryClient()
    
    memory = client.create_memory_and_wait(
        name="production-memory",
        strategies=[{
            "semantic": {
                "name": "ProductionSemanticStrategy",
                "description": "Production semantic search strategy"
            }
        }],
        event_expiry_days=365,
        max_wait=600
    )
    
    return memory["memoryId"]
```

### 7.2 Gateway 서비스 배포
```bash
# Gateway 생성 스크립트
#!/bin/bash

GATEWAY_NAME="production-gateway"
TARGET_NAME="api-target"
API_ENDPOINT="https://api.example.com/v1"

# Gateway 생성
aws bedrock-agentcore create-gateway \
    --gateway-name "$GATEWAY_NAME" \
    --description "Production API Gateway"

# Target 생성
aws bedrock-agentcore create-target \
    --gateway-id "$GATEWAY_ID" \
    --target-name "$TARGET_NAME" \
    --target-uri "$API_ENDPOINT" \
    --api-schema file://api-schema.json
```

### 7.3 Identity 서비스 설정
```python
# identity_setup.py
import boto3

def setup_identity_provider():
    client = boto3.client('bedrock-agentcore')
    
    # Cognito 자격 증명 공급자 생성
    response = client.create_credentials_provider(
        providerName='production-cognito',
        providerType='COGNITO',
        configuration={
            'userPoolId': 'us-west-2_XXXXXXXXX',
            'userPoolClientId': 'xxxxxxxxxxxxxxxxxxxxxxxxxx',
            'identityPoolId': 'us-west-2:xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
        }
    )
    
    return response['providerArn']
```

## 8. 환경별 설정 관리

### 8.1 환경 변수 관리
```yaml
# .bedrock_agentcore.yaml
service_name: my-agent
environment: production

runtime:
  memory: 2048
  timeout: 300
  environment_variables:
    LOG_LEVEL: INFO
    AWS_REGION: us-west-2
    MEMORY_ID: ${MEMORY_ID}
    GATEWAY_URL: ${GATEWAY_URL}

observability:
  enabled: true
  cloudwatch:
    log_group: "/aws/bedrock-agentcore/my-agent"
  xray:
    trace_enabled: true

security:
  vpc_config:
    subnet_ids:
      - subnet-xxxxxxxxx
      - subnet-yyyyyyyyy
    security_group_ids:
      - sg-xxxxxxxxx
```

### 8.2 파라미터 스토어 통합
```python
import boto3

def get_secure_config():
    ssm = boto3.client('ssm')
    
    parameters = ssm.get_parameters(
        Names=[
            '/agentcore/production/database_url',
            '/agentcore/production/api_key'
        ],
        WithDecryption=True
    )
    
    config = {}
    for param in parameters['Parameters']:
        key = param['Name'].split('/')[-1]
        config[key] = param['Value']
    
    return config
```

## 9. 모니터링 및 관찰 가능성

### 9.1 CloudWatch 설정
```python
# observability_setup.py
import boto3

def setup_cloudwatch_dashboard():
    cloudwatch = boto3.client('cloudwatch')
    
    dashboard_body = {
        "widgets": [
            {
                "type": "metric",
                "properties": {
                    "metrics": [
                        ["AWS/BedrockAgentCore", "InvocationCount"],
                        ["AWS/BedrockAgentCore", "ErrorRate"],
                        ["AWS/BedrockAgentCore", "Duration"]
                    ],
                    "period": 300,
                    "stat": "Average",
                    "region": "us-west-2",
                    "title": "Agent Performance"
                }
            }
        ]
    }
    
    cloudwatch.put_dashboard(
        DashboardName='AgentCore-Production',
        DashboardBody=json.dumps(dashboard_body)
    )
```

### 9.2 알람 설정
```python
def setup_cloudwatch_alarms():
    cloudwatch = boto3.client('cloudwatch')
    
    # 에러율 알람
    cloudwatch.put_metric_alarm(
        AlarmName='AgentCore-HighErrorRate',
        ComparisonOperator='GreaterThanThreshold',
        EvaluationPeriods=2,
        MetricName='ErrorRate',
        Namespace='AWS/BedrockAgentCore',
        Period=300,
        Statistic='Average',
        Threshold=5.0,
        ActionsEnabled=True,
        AlarmActions=[
            'arn:aws:sns:us-west-2:123456789012:agentcore-alerts'
        ],
        AlarmDescription='High error rate detected'
    )
```

## 10. 운영 절차

### 10.1 배포 파이프라인
```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-west-2
    
    - name: Build and push Docker image
      run: |
        docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$GITHUB_SHA .
        docker push $ECR_REGISTRY/$ECR_REPOSITORY:$GITHUB_SHA
    
    - name: Deploy to AgentCore
      run: |
        agentcore deploy --image $ECR_REGISTRY/$ECR_REPOSITORY:$GITHUB_SHA
```

### 10.2 롤백 절차
```bash
# 이전 버전으로 롤백
agentcore rollback --version previous

# 특정 버전으로 롤백
agentcore rollback --version v1.2.3

# 롤백 상태 확인
agentcore status --show-history
```

### 10.3 스케일링
```python
def scale_agent_runtime(target_capacity):
    client = boto3.client('bedrock-agentcore')
    
    response = client.update_agent_runtime(
        agentRuntimeId='runtime-id',
        autoScaling={
            'minCapacity': 2,
            'maxCapacity': target_capacity,
            'targetUtilization': 70
        }
    )
    
    return response
```

## 11. 보안 및 컴플라이언스

### 11.1 네트워크 보안
```yaml
# VPC 설정
vpc_config:
  vpc_id: vpc-xxxxxxxxx
  subnet_ids:
    - subnet-private-1
    - subnet-private-2
  security_groups:
    - sg-agentcore-runtime
```

### 11.2 IAM 역할 설정
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "xray:PutTraceSegments"
      ],
      "Resource": "*"
    }
  ]
}
```

## 12. 트러블슈팅

### 12.1 일반적인 문제
#### 배포 실패
```bash
# 로그 확인
agentcore logs --tail 100

# 상태 진단
agentcore diagnose

# 리소스 정리 후 재배포
agentcore cleanup
agentcore launch
```

#### 성능 문제
```python
# 메트릭 수집
def collect_performance_metrics():
    cloudwatch = boto3.client('cloudwatch')
    
    metrics = cloudwatch.get_metric_statistics(
        Namespace='AWS/BedrockAgentCore',
        MetricName='Duration',
        StartTime=datetime.now() - timedelta(hours=1),
        EndTime=datetime.now(),
        Period=300,
        Statistics=['Average', 'Maximum']
    )
    
    return metrics
```

## 13. 비용 최적화

### 13.1 리소스 모니터링
```python
def monitor_costs():
    ce = boto3.client('ce')
    
    response = ce.get_cost_and_usage(
        TimePeriod={
            'Start': (datetime.now() - timedelta(days=30)).strftime('%Y-%m-%d'),
            'End': datetime.now().strftime('%Y-%m-%d')
        },
        Granularity='DAILY',
        Metrics=['BlendedCost'],
        GroupBy=[
            {
                'Type': 'DIMENSION',
                'Key': 'SERVICE'
            }
        ]
    )
    
    return response
```

### 13.2 자동 스케일링 최적화
```yaml
auto_scaling:
  metrics:
    - type: "RequestCount"
      target_value: 1000
    - type: "CPUUtilization"
      target_value: 70
  scale_down_cooldown: 300
  scale_up_cooldown: 60
```

## 14. 백업 및 재해 복구

### 14.1 메모리 백업
```python
def backup_memory_data():
    memory_client = MemoryClient()
    
    # 메모리 데이터 내보내기
    events = memory_client.list_events(
        memory_id="prod-memory",
        actor_id="system",
        session_id="backup"
    )
    
    # S3에 백업 저장
    s3 = boto3.client('s3')
    s3.put_object(
        Bucket='agentcore-backups',
        Key=f'memory-backup-{datetime.now().isoformat()}.json',
        Body=json.dumps(events)
    )
```

### 14.2 재해 복구 계획
```bash
#!/bin/bash
# disaster_recovery.sh

# 1. 백업 검증
aws s3 ls s3://agentcore-backups/

# 2. 대체 리전에서 서비스 재시작
export AWS_REGION=us-east-1
agentcore launch --region us-east-1

# 3. 데이터 복원
python restore_memory_data.py --backup-date 2024-01-01
```

---

*이 가이드는 Amazon Bedrock AgentCore의 완전한 배포 및 운영 전략을 제공합니다. 조직의 특정 요구사항에 맞게 조정하여 사용하세요.*
