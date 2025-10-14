# Amazon Bedrock AgentCore 프로젝트 및 라이브러리 사용 방법

## 1. 프로젝트 개요

Amazon Bedrock AgentCore는 AI 에이전트를 안전하고 확장 가능하게 배포, 운영할 수 있는 엔터프라이즈급 플랫폼입니다. 이 가이드는 프로젝트 설정부터 배포까지의 전체 과정을 다룹니다.

## 2. 사전 요구사항

### 2.1 시스템 요구사항
- **Python**: 3.10 이상
- **AWS 계정**: 적절한 권한을 가진 AWS 계정
- **Docker 또는 Finch**: 로컬 개발용 (선택사항)
- **AWS CLI**: 구성된 AWS 자격 증명

### 2.2 AWS 권한 설정
```bash
# AWS CLI 구성
aws configure

# 필요한 AWS IAM 정책:
# - BedrockAgentCoreFullAccess (관리형 정책)
# - AmazonBedrockFullAccess (관리형 정책)
# - 추가 개발자 권한
```

### 2.3 모델 액세스 활성화
Amazon Bedrock 콘솔에서 다음 모델에 대한 액세스를 활성화해야 합니다:
- Anthropic Claude 4.0 (최소 요구사항)
- 기타 선호하는 LLM 모델

## 3. 설치 및 환경 구성

### 3.1 기본 설치
```bash
# 가상 환경 생성 및 활성화
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# 또는 .venv\Scripts\activate  # Windows

# 필수 패키지 설치
pip install bedrock-agentcore strands-agents bedrock-agentcore-starter-toolkit
```

### 3.2 개발 환경 설정
```bash
# 전체 개발 의존성 설치 (SDK 개발자용)
pip install -e ".[dev]"

# Jupyter 커널 등록
python -m ipykernel install --user --name=agentcore-venv --display-name="Python (AgentCore)"

# Pre-commit 훅 설정 (기여자용)
pre-commit install
```

### 3.3 프로젝트 구조
```
my-agent-project/
├── my_agent.py              # 메인 에이전트 코드
├── requirements.txt         # 의존성 목록
├── .bedrock_agentcore.yaml  # AgentCore 구성 파일
├── tests/                   # 테스트 파일
└── README.md               # 프로젝트 문서
```

## 4. 첫 번째 에이전트 생성

### 4.1 기본 에이전트 구현
```python
# my_agent.py
from bedrock_agentcore import BedrockAgentCoreApp
from strands import Agent

# AgentCore 앱 초기화
app = BedrockAgentCoreApp()

# Strands Agent 초기화
agent = Agent()

@app.entrypoint
def invoke(payload):
    """메인 에이전트 진입점"""
    user_message = payload.get("prompt", "Hello! How can I help you today?")
    result = agent(user_message)
    return {"result": result.message}

if __name__ == "__main__":
    app.run()
```

### 4.2 요구사항 파일 생성
```txt
# requirements.txt
bedrock-agentcore>=0.1.7
strands-agents>=1.1.0
```

### 4.3 로컬 테스트
```bash
# 에이전트 실행
python my_agent.py

# 다른 터미널에서 테스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello!"}'
```

## 5. AgentCore 서비스 활용

### 5.1 Runtime 서비스 활용
```python
from bedrock_agentcore import BedrockAgentCoreApp, RequestContext

app = BedrockAgentCoreApp(debug=True)

@app.entrypoint
def invoke(payload, context: RequestContext):
    """컨텍스트를 활용한 에이전트"""
    session_id = context.session_id
    headers = context.request_headers
    
    # 세션 기반 처리 로직
    return {"message": f"Processing for session: {session_id}"}

# 비동기 작업 추적
@app.async_task
async def long_running_task():
    """장시간 실행 작업 예제"""
    import asyncio
    await asyncio.sleep(30)  # 30초 작업 시뮬레이션
    return "Task completed"
```

### 5.2 Memory 서비스 활용
```python
from bedrock_agentcore.memory import MemoryClient

# 메모리 클라이언트 초기화
memory_client = MemoryClient()

@app.entrypoint
def invoke_with_memory(payload, context: RequestContext):
    user_message = payload.get("prompt")
    session_id = context.session_id
    
    # 메모리에서 컨텍스트 검색
    memory_context = memory_client.retrieve(
        session_id=session_id,
        query=user_message
    )
    
    # 에이전트 처리
    agent_response = agent(user_message, context=memory_context)
    
    # 메모리에 저장
    memory_client.store(
        session_id=session_id,
        content={"query": user_message, "response": agent_response}
    )
    
    return {"result": agent_response}
```

### 5.3 Identity 서비스 활용
```python
from bedrock_agentcore.identity import get_user_identity

@app.entrypoint
def invoke_with_identity(payload, context: RequestContext):
    # 사용자 신원 정보 획득
    user_identity = get_user_identity(context)
    
    # 권한 기반 처리
    if user_identity.has_permission("admin"):
        # 관리자 기능
        return {"result": "Admin function executed"}
    else:
        # 일반 사용자 기능
        return {"result": "User function executed"}
```

### 5.4 Browser Tool 활용
```python
from bedrock_agentcore.tools import BrowserClient

browser_client = BrowserClient()

@app.entrypoint
async def web_automation_agent(payload):
    url = payload.get("url")
    task = payload.get("task")
    
    # 브라우저 세션 시작
    session = await browser_client.create_session()
    
    try:
        # 웹페이지 이동
        await session.navigate(url)
        
        # 페이지 스크린샷
        screenshot = await session.screenshot()
        
        # 특정 작업 수행 (예: 폼 작성)
        if task == "fill_form":
            await session.fill_input("#name", "John Doe")
            await session.click("#submit")
        
        return {
            "result": "Web automation completed",
            "screenshot": screenshot
        }
    finally:
        await session.close()
```

### 5.5 Code Interpreter 활용
```python
from bedrock_agentcore.tools import CodeInterpreterClient

code_client = CodeInterpreterClient()

@app.entrypoint
async def code_execution_agent(payload):
    code = payload.get("code")
    language = payload.get("language", "python")
    
    # 코드 실행
    result = await code_client.execute(
        code=code,
        language=language,
        timeout=30
    )
    
    return {
        "result": result.output,
        "errors": result.errors,
        "execution_time": result.execution_time
    }
```

## 6. 배포 및 운영

### 6.1 AgentCore Starter Toolkit 사용
```bash
# 프로젝트 구성
agentcore configure -e my_agent.py

# 배포
agentcore launch

# 배포된 에이전트 테스트
agentcore invoke '{"prompt": "Hello from production!"}'

# 상태 확인
agentcore status

# 로그 확인
agentcore logs
```

### 6.2 수동 배포 (고급)
```bash
# Docker 이미지 빌드
docker build -t my-agent .

# ECR에 푸시
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account>.dkr.ecr.us-east-1.amazonaws.com
docker tag my-agent:latest <account>.dkr.ecr.us-east-1.amazonaws.com/my-agent:latest
docker push <account>.dkr.ecr.us-east-1.amazonaws.com/my-agent:latest
```

### 6.3 환경 구성 파일
```yaml
# .bedrock_agentcore.yaml
service_name: my-agent
runtime:
  memory: 1024
  timeout: 300
  environment:
    LOG_LEVEL: INFO
gateway:
  enabled: true
  apis:
    - name: external-api
      url: https://api.example.com
memory:
  enabled: true
  storage_class: standard
observability:
  enabled: true
  log_level: INFO
```

## 7. 프레임워크 통합

### 7.1 Strands Agents
```python
from bedrock_agentcore import BedrockAgentCoreApp
from strands import Agent

app = BedrockAgentCoreApp()
agent = Agent()

@app.entrypoint
def strands_agent(payload):
    result = agent(payload["prompt"])
    return {"result": result.message}
```

### 7.2 LangGraph
```python
from bedrock_agentcore import BedrockAgentCoreApp
from langgraph import StateGraph, END
from langchain_core.messages import HumanMessage

app = BedrockAgentCoreApp()

# LangGraph 워크플로 정의
def agent_node(state):
    messages = state["messages"]
    # 에이전트 로직
    return {"messages": messages + [HumanMessage(content="Response")]}

workflow = StateGraph({"messages": list})
workflow.add_node("agent", agent_node)
workflow.set_entry_point("agent")
workflow.add_edge("agent", END)
graph = workflow.compile()

@app.entrypoint
def langgraph_agent(payload):
    result = graph.invoke({"messages": [HumanMessage(content=payload["prompt"])]})
    return {"result": result["messages"][-1].content}
```

### 7.3 CrewAI
```python
from bedrock_agentcore import BedrockAgentCoreApp
from crewai import Agent, Task, Crew

app = BedrockAgentCoreApp()

# CrewAI 에이전트 설정
researcher = Agent(
    role="Researcher",
    goal="Research information",
    backstory="Expert researcher"
)

@app.entrypoint
def crewai_agent(payload):
    task = Task(
        description=payload["prompt"],
        agent=researcher
    )
    
    crew = Crew(agents=[researcher], tasks=[task])
    result = crew.kickoff()
    
    return {"result": str(result)}
```

## 8. 모니터링 및 디버깅

### 8.1 로깅 설정
```python
import logging
from bedrock_agentcore import BedrockAgentCoreApp

# 로깅 구성
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = BedrockAgentCoreApp(debug=True)

@app.entrypoint
def logged_agent(payload, context):
    logger.info(f"Processing request for session: {context.session_id}")
    # 에이전트 로직
    logger.info("Request processed successfully")
    return {"result": "Success"}
```

### 8.2 헬스 체크 커스터마이징
```python
from bedrock_agentcore import BedrockAgentCoreApp, PingStatus

app = BedrockAgentCoreApp()

@app.ping
def custom_health_check():
    """커스텀 헬스 체크"""
    # 외부 의존성 체크
    if external_service_available():
        return PingStatus.HEALTHY
    else:
        return PingStatus.HEALTHY_BUSY
```

### 8.3 비동기 작업 추적
```python
@app.entrypoint
async def tracked_agent(payload):
    # 수동 작업 추적
    task_id = app.add_async_task("data_processing", {"file": "data.csv"})
    
    try:
        # 장시간 작업 수행
        result = await process_data()
        return {"result": result}
    finally:
        app.complete_async_task(task_id)
```

## 9. 성능 최적화

### 9.1 캐싱 전략
```python
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_computation(input_data):
    # 비용이 많이 드는 계산
    return complex_calculation(input_data)

@app.entrypoint
def optimized_agent(payload):
    result = expensive_computation(payload["data"])
    return {"result": result}
```

### 9.2 스트리밍 응답
```python
@app.entrypoint
def streaming_agent(payload):
    """스트리밍 응답 제공"""
    def generate_response():
        for i in range(10):
            yield {"chunk": i, "data": f"Processing step {i}"}
            time.sleep(1)
    
    return generate_response()
```

## 10. 보안 모범 사례

### 10.1 환경 변수 사용
```python
import os
from bedrock_agentcore import BedrockAgentCoreApp

app = BedrockAgentCoreApp()

@app.entrypoint
def secure_agent(payload, context):
    # 환경 변수에서 민감한 정보 획득
    api_key = os.environ.get("API_KEY")
    database_url = os.environ.get("DATABASE_URL")
    
    # 안전한 처리
    return {"result": "Secure processing completed"}
```

### 10.2 입력 검증
```python
from pydantic import BaseModel, validator

class AgentRequest(BaseModel):
    prompt: str
    max_tokens: int = 1000
    
    @validator('prompt')
    def prompt_must_not_be_empty(cls, v):
        if not v.strip():
            raise ValueError('Prompt cannot be empty')
        return v

@app.entrypoint
def validated_agent(payload):
    # 입력 검증
    request = AgentRequest(**payload)
    
    # 안전한 처리
    result = agent(request.prompt)
    return {"result": result}
```

## 11. 문제 해결

### 11.1 일반적인 오류
```python
# 타임아웃 처리
@app.entrypoint
async def timeout_handled_agent(payload):
    try:
        result = await asyncio.wait_for(
            long_running_process(payload),
            timeout=60.0
        )
        return {"result": result}
    except asyncio.TimeoutError:
        return {"error": "Request timed out"}
```

### 11.2 연결 오류 처리
```python
import boto3
from botocore.exceptions import ClientError

@app.entrypoint
def resilient_agent(payload):
    try:
        # AWS 서비스 호출
        bedrock = boto3.client('bedrock-runtime')
        response = bedrock.invoke_model(...)
        return {"result": response}
    except ClientError as e:
        logger.error(f"AWS service error: {e}")
        return {"error": "Service temporarily unavailable"}
```

## 12. 다음 단계

1. **고급 튜토리얼**: `/01-tutorials/` 디렉토리의 Jupyter 노트북 실행
2. **사용 사례 탐색**: `/02-use-cases/` 디렉토리의 실제 구현 예제 확인
3. **프레임워크 통합**: `/03-integrations/` 디렉토리의 통합 가이드 참조
4. **커뮤니티 참여**: [Discord 채널](https://discord.gg/bedrockagentcore-preview) 가입

---

*이 가이드는 Amazon Bedrock AgentCore SDK v0.1.7을 기준으로 작성되었습니다. 최신 버전에 대한 업데이트는 공식 문서를 참조하세요.*
