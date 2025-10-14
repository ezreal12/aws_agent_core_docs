# Amazon Bedrock AgentCore 프로젝트 사용 방법 가이드 - Part 2: 기본 에이전트 구현 및 배포

## 목차
- Part 1: 설치 및 초기 설정
- Part 2: 기본 에이전트 구현 및 배포 (현재 문서)
- Part 3: 고급 기능 활용 (Memory, Tools, Gateway)
- Part 4: 프레임워크 통합 및 프로덕션 배포
- Part 5: 모니터링, 디버깅 및 최적화

---

## 3. 첫 번째 AgentCore 에이전트 구현

### 3.1 Hello World 에이전트

#### 기본 에이전트 생성
```python
# src/my_agent/agent.py
from bedrock_agentcore import BedrockAgentCoreApp

# AgentCore 애플리케이션 초기화
app = BedrockAgentCoreApp()

@app.entrypoint
def hello_agent(payload):
    """
    가장 간단한 AgentCore 에이전트
    
    Args:
        payload (dict): 클라이언트로부터 받은 입력 데이터
        
    Returns:
        dict: 에이전트 응답
    """
    user_message = payload.get("message", "Hello!")
    
    # 간단한 응답 생성
    response = f"Hello! You said: '{user_message}'. This is your AgentCore agent responding!"
    
    return {
        "response": response,
        "timestamp": "2024-01-01T12:00:00Z",
        "agent_version": "1.0.0"
    }

# 개발 서버 실행을 위한 메인 블록
if __name__ == "__main__":
    # 로컬 개발 서버 시작
    hello_agent.serve(host="0.0.0.0", port=8080)
```

#### 에이전트 실행 및 테스트
```bash
# 1. 에이전트 실행
cd my-agentcore-project
python src/my_agent/agent.py

# 예상 출력:
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8080 (Press CTRL+C to quit)

# 2. 다른 터미널에서 테스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello AgentCore!"}'

# 예상 응답:
{
  "response": "Hello! You said: 'Hello AgentCore!'. This is your AgentCore agent responding!",
  "timestamp": "2024-01-01T12:00:00Z",
  "agent_version": "1.0.0"
}

# 3. 헬스체크 엔드포인트 테스트
curl http://localhost:8080/ping

# 예상 응답:
{
  "status": "Healthy",
  "time_of_last_update": 1704110400
}
```

### 3.2 LLM 통합 에이전트

#### Bedrock 모델을 사용하는 에이전트
```python
# src/my_agent/llm_agent.py
import json
import boto3
from bedrock_agentcore import BedrockAgentCoreApp
from botocore.exceptions import ClientError

app = BedrockAgentCoreApp()

class LLMAgent:
    """Bedrock LLM을 사용하는 에이전트 클래스"""
    
    def __init__(self, model_id: str = "anthropic.claude-3-5-haiku-20241022-v1:0"):
        self.model_id = model_id
        self.bedrock_runtime = boto3.client('bedrock-runtime', region_name='us-west-2')
    
    def generate_response(self, user_message: str, conversation_history: list = None) -> str:
        """LLM을 사용하여 응답 생성"""
        
        # 대화 히스토리 구성
        messages = conversation_history or []
        messages.append({"role": "user", "content": user_message})
        
        # Bedrock 요청 구성
        request_body = {
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1000,
            "temperature": 0.7,
            "messages": messages
        }
        
        try:
            # Bedrock 모델 호출
            response = self.bedrock_runtime.invoke_model(
                modelId=self.model_id,
                body=json.dumps(request_body),
                contentType="application/json",
                accept="application/json"
            )
            
            # 응답 파싱
            response_body = json.loads(response['body'].read())
            return response_body['content'][0]['text']
            
        except ClientError as e:
            error_message = f"Bedrock API error: {e}"
            return f"Sorry, I encountered an error: {error_message}"
        except Exception as e:
            return f"Unexpected error: {str(e)}"

# 글로벌 LLM 에이전트 인스턴스
llm_agent = LLMAgent()

@app.entrypoint
def intelligent_agent(payload):
    """
    LLM 기반 지능형 에이전트
    
    기능:
    - 자연어 이해 및 생성
    - 컨텍스트 기반 대화
    - 다양한 질문 유형 처리
    """
    
    user_message = payload.get("message", "")
    conversation_history = payload.get("history", [])
    
    if not user_message.strip():
        return {
            "error": "Empty message provided",
            "response": "Please provide a message for me to respond to."
        }
    
    # LLM을 통한 응답 생성
    ai_response = llm_agent.generate_response(user_message, conversation_history)
    
    # 응답 구조화
    return {
        "response": ai_response,
        "model_used": llm_agent.model_id,
        "conversation_turn": len(conversation_history) + 1,
        "input_tokens": len(user_message.split()),
        "metadata": {
            "timestamp": "2024-01-01T12:00:00Z",
            "session_id": payload.get("session_id"),
            "agent_type": "llm_powered"
        }
    }

if __name__ == "__main__":
    intelligent_agent.serve(host="0.0.0.0", port=8080)
```

#### LLM 에이전트 테스트
```bash
# 지능형 에이전트 실행
python src/my_agent/llm_agent.py

# 다양한 테스트 시나리오
# 1. 기본 대화
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What is artificial intelligence?",
    "session_id": "test-session-001"
  }'

# 2. 대화 히스토리 포함
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Can you explain more about machine learning?",
    "history": [
      {"role": "user", "content": "What is artificial intelligence?"},
      {"role": "assistant", "content": "Artificial intelligence (AI) is..."}
    ],
    "session_id": "test-session-001"
  }'

# 3. 에러 케이스 테스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{"message": ""}'
```

### 3.3 컨텍스트 인식 에이전트

#### 세션 및 컨텍스트 관리
```python
# src/my_agent/context_agent.py
import uuid
from datetime import datetime
from typing import Dict, Any, Optional
from bedrock_agentcore import BedrockAgentCoreApp
from bedrock_agentcore.runtime import BedrockAgentCoreContext

app = BedrockAgentCoreApp()

class SessionManager:
    """세션 기반 컨텍스트 관리자"""
    
    def __init__(self):
        self.sessions: Dict[str, Dict[str, Any]] = {}
    
    def get_or_create_session(self, session_id: Optional[str] = None) -> str:
        """세션 생성 또는 가져오기"""
        if not session_id:
            session_id = str(uuid.uuid4())
        
        if session_id not in self.sessions:
            self.sessions[session_id] = {
                "created_at": datetime.utcnow(),
                "message_count": 0,
                "conversation_history": [],
                "user_preferences": {},
                "context_data": {}
            }
        
        return session_id
    
    def update_session(self, session_id: str, user_message: str, ai_response: str):
        """세션 데이터 업데이트"""
        if session_id in self.sessions:
            session = self.sessions[session_id]
            session["message_count"] += 1
            session["conversation_history"].append({
                "turn": session["message_count"],
                "user_message": user_message,
                "ai_response": ai_response,
                "timestamp": datetime.utcnow().isoformat()
            })
            
            # 최대 10턴까지만 유지 (메모리 관리)
            if len(session["conversation_history"]) > 10:
                session["conversation_history"] = session["conversation_history"][-10:]
    
    def get_session_context(self, session_id: str) -> Dict[str, Any]:
        """세션 컨텍스트 조회"""
        return self.sessions.get(session_id, {})

# 글로벌 세션 매니저
session_manager = SessionManager()

@app.entrypoint
def context_aware_agent(payload, context):
    """
    컨텍스트 인식 에이전트
    
    특징:
    - 세션 기반 대화 기억
    - 사용자 선호도 학습
    - AgentCore 컨텍스트 통합
    """
    
    # AgentCore 컨텍스트에서 세션 ID 추출
    agentcore_session_id = context.session_id if context else None
    payload_session_id = payload.get("session_id")
    
    # 세션 ID 우선순위: AgentCore > Payload > 새로 생성
    session_id = agentcore_session_id or payload_session_id
    session_id = session_manager.get_or_create_session(session_id)
    
    user_message = payload.get("message", "")
    
    # 세션 컨텍스트 조회
    session_context = session_manager.get_session_context(session_id)
    
    # 컨텍스트 기반 응답 생성
    if session_context.get("message_count", 0) == 0:
        # 첫 번째 메시지
        ai_response = f"Hello! This is your first message in this session. You said: '{user_message}'"
    else:
        # 기존 대화 참조
        previous_turns = len(session_context.get("conversation_history", []))
        ai_response = f"Thanks for continuing our conversation! This is turn #{previous_turns + 1}. " \
                     f"You said: '{user_message}'. " \
                     f"I remember we've exchanged {previous_turns} messages so far."
    
    # 세션 업데이트
    session_manager.update_session(session_id, user_message, ai_response)
    
    # 응답 생성
    return {
        "response": ai_response,
        "session_id": session_id,
        "turn_number": session_context.get("message_count", 0) + 1,
        "context": {
            "agentcore_request_id": context.request_id if context else None,
            "agentcore_session_id": agentcore_session_id,
            "previous_messages": len(session_context.get("conversation_history", [])),
            "session_started": session_context.get("created_at").isoformat() if session_context.get("created_at") else None
        }
    }

if __name__ == "__main__":
    context_aware_agent.serve(host="0.0.0.0", port=8080)
```

#### 컨텍스트 에이전트 테스트
```bash
# 컨텍스트 에이전트 실행
python src/my_agent/context_agent.py

# 세션 기반 대화 테스트
SESSION_ID="test-session-$(date +%s)"

# 첫 번째 메시지
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $SESSION_ID" \
  -d '{"message": "Hello, I am a new user"}'

# 두 번째 메시지 (같은 세션)
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $SESSION_ID" \
  -d '{"message": "Do you remember me?"}'

# 세 번째 메시지 (다른 세션)
NEW_SESSION_ID="test-session-$(date +%s)"
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $NEW_SESSION_ID" \
  -d '{"message": "This is a different session"}'
```

## 4. 에이전트 배포

### 4.1 로컬 개발 서버

#### 개발 서버 스크립트 작성
```python
# scripts/run_dev_server.py
#!/usr/bin/env python3
"""
개발 서버 실행 스크립트
"""
import os
import sys
import argparse
from pathlib import Path

# 프로젝트 루트를 Python 경로에 추가
project_root = Path(__file__).parent.parent
sys.path.insert(0, str(project_root / "src"))

def main():
    parser = argparse.ArgumentParser(description="AgentCore 개발 서버 실행")
    parser.add_argument("--agent", default="llm_agent", help="실행할 에이전트 모듈")
    parser.add_argument("--host", default="0.0.0.0", help="서버 호스트")
    parser.add_argument("--port", type=int, default=8080, help="서버 포트")
    parser.add_argument("--reload", action="store_true", help="파일 변경 시 자동 재로드")
    parser.add_argument("--debug", action="store_true", help="디버그 모드")
    
    args = parser.parse_args()
    
    # 환경 변수 설정
    if args.debug:
        os.environ["AGENTCORE_DEBUG"] = "true"
    
    # 에이전트 모듈 동적 임포트
    try:
        agent_module = __import__(f"my_agent.{args.agent}", fromlist=[args.agent])
        agent_app = getattr(agent_module, "app")
        
        print(f"Starting AgentCore development server...")
        print(f"Agent: {args.agent}")
        print(f"URL: http://{args.host}:{args.port}")
        print(f"Reload: {args.reload}")
        print(f"Debug: {args.debug}")
        
        # Uvicorn으로 서버 실행
        import uvicorn
        uvicorn.run(
            agent_app,
            host=args.host,
            port=args.port,
            reload=args.reload,
            log_level="debug" if args.debug else "info"
        )
        
    except ImportError as e:
        print(f"Error: Could not import agent module '{args.agent}': {e}")
        sys.exit(1)
    except AttributeError as e:
        print(f"Error: Agent module '{args.agent}' does not have 'app' attribute: {e}")
        sys.exit(1)

if __name__ == "__main__":
    main()
```

#### 개발 서버 실행
```bash
# 스크립트 실행 권한 부여
chmod +x scripts/run_dev_server.py

# 다양한 방식으로 서버 실행
# 1. 기본 LLM 에이전트
python scripts/run_dev_server.py --agent llm_agent

# 2. 컨텍스트 에이전트 (디버그 모드)
python scripts/run_dev_server.py --agent context_agent --debug --reload

# 3. 사용자 정의 포트
python scripts/run_dev_server.py --agent hello_agent --port 9090

# 4. 외부 접근 차단 (localhost only)
python scripts/run_dev_server.py --agent llm_agent --host 127.0.0.1
```

### 4.2 Docker 컨테이너화

#### Dockerfile 작성
```dockerfile
# Dockerfile
FROM public.ecr.aws/docker/library/python:3.12-slim

# 작업 디렉토리 설정
WORKDIR /app

# 시스템 패키지 업데이트 및 필수 도구 설치
RUN apt-get update && apt-get install -y \
    build-essential \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Python 의존성 먼저 복사 (Docker 레이어 캐싱 최적화)
COPY requirements.txt .

# Python 패키지 설치
RUN pip install --no-cache-dir -r requirements.txt

# 애플리케이션 코드 복사
COPY src/ ./src/
COPY config/ ./config/

# 비루트 사용자 생성 (보안)
RUN useradd -m -u 1000 agentcore && chown -R agentcore:agentcore /app
USER agentcore

# 환경 변수 설정
ENV PYTHONPATH=/app/src
ENV PYTHONUNBUFFERED=1

# 포트 노출
EXPOSE 8080

# 헬스체크 추가
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/ping || exit 1

# 기본 실행 명령
CMD ["python", "-m", "uvicorn", "my_agent.llm_agent:app", "--host", "0.0.0.0", "--port", "8080"]
```

#### Docker 빌드 및 실행
```bash
# Docker 이미지 빌드
docker build -t my-agentcore-app:latest .

# 로컬에서 컨테이너 실행
docker run -d \
  --name agentcore-dev \
  -p 8080:8080 \
  -e AWS_REGION=us-west-2 \
  -e AGENTCORE_DEBUG=true \
  -v ~/.aws:/home/agentcore/.aws:ro \
  my-agentcore-app:latest

# 컨테이너 로그 확인
docker logs -f agentcore-dev

# 컨테이너 내부 접속 (디버깅)
docker exec -it agentcore-dev /bin/bash

# 컨테이너 중지 및 제거
docker stop agentcore-dev
docker rm agentcore-dev
```

#### Docker Compose 설정
```yaml
# docker-compose.yml
version: '3.8'

services:
  agentcore-app:
    build: 
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - AWS_REGION=us-west-2
      - AGENTCORE_DEBUG=false
      - AGENTCORE_LOG_LEVEL=INFO
    volumes:
      - ~/.aws:/home/agentcore/.aws:ro
      - ./logs:/app/logs
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/ping"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  # 선택적: Redis 캐시 (세션 관리용)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    restart: unless-stopped

volumes:
  redis-data:
```

#### Docker Compose 실행
```bash
# 백그라운드에서 서비스 시작
docker-compose up -d

# 로그 모니터링
docker-compose logs -f agentcore-app

# 서비스 중지
docker-compose down

# 볼륨 포함하여 완전 제거
docker-compose down -v
```

---

*Part 2 완료. 다음 Part 3에서는 고급 기능 활용 (Memory, Tools, Gateway)을 다룹니다.*
