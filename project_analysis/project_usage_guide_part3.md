# Amazon Bedrock AgentCore 프로젝트 사용 방법 가이드 - Part 3: 고급 기능 활용

## 목차
- Part 1: 설치 및 초기 설정
- Part 2: 기본 에이전트 구현 및 배포
- Part 3: 고급 기능 활용 (Memory, Tools, Gateway) (현재 문서)
- Part 4: 프레임워크 통합 및 프로덕션 배포
- Part 5: 모니터링, 디버깅 및 최적화

---

## 5. Memory 서비스 통합

### 5.1 Memory 서비스 기본 사용법

#### Memory 클라이언트 초기화 및 메모리 생성
```python
# src/my_agent/memory_enhanced_agent.py
import asyncio
from datetime import datetime
from bedrock_agentcore import BedrockAgentCoreApp
from bedrock_agentcore.memory import MemoryClient
from bedrock_agentcore.memory.constants import StrategyType

app = BedrockAgentCoreApp()

class MemoryEnabledAgent:
    """Memory 서비스를 사용하는 에이전트"""
    
    def __init__(self):
        # Memory 클라이언트 초기화
        self.memory_client = MemoryClient(region_name="us-west-2")
        self.memory_id = None
        
    async def initialize_memory(self):
        """메모리 리소스 초기화"""
        if self.memory_id is None:
            # 메모리 전략 구성
            strategies = [
                {
                    StrategyType.SEMANTIC.value: {
                        "name": "ConversationSemanticStrategy",
                        "description": "의미론적 대화 검색을 위한 전략"
                    }
                },
                {
                    StrategyType.SUMMARY.value: {
                        "name": "ConversationSummaryStrategy", 
                        "description": "대화 요약을 위한 전략",
                        "configuration": {
                            "triggerEveryNMessages": 5
                        }
                    }
                }
            ]
            
            # 메모리 생성 및 활성화 대기
            memory = await asyncio.to_thread(
                self.memory_client.create_memory_and_wait,
                name=f"agent-memory-{datetime.now().strftime('%Y%m%d')}",
                strategies=strategies,
                event_expiry_days=90,
                max_wait=300
            )
            
            self.memory_id = memory["memoryId"]
            print(f"Memory initialized: {self.memory_id}")
    
    async def store_conversation(self, actor_id: str, session_id: str, 
                               user_message: str, ai_response: str):
        """대화를 메모리에 저장"""
        if not self.memory_id:
            await self.initialize_memory()
        
        # 대화 메시지 구성
        messages = [
            (user_message, "USER"),
            (ai_response, "ASSISTANT")
        ]
        
        # 메모리에 이벤트 저장
        event = await asyncio.to_thread(
            self.memory_client.create_event,
            memory_id=self.memory_id,
            actor_id=actor_id,
            session_id=session_id,
            messages=messages
        )
        
        return event
    
    async def retrieve_relevant_context(self, query: str, actor_id: str, 
                                      session_id: str, max_results: int = 5):
        """관련 컨텍스트 검색"""
        if not self.memory_id:
            return []
        
        try:
            # 의미론적 검색을 통한 관련 기억 조회
            memories = await asyncio.to_thread(
                self.memory_client.retrieve_memories,
                memory_id=self.memory_id,
                namespace=f"/actor/{actor_id}/strategy/ConversationSemanticStrategy/{session_id}",
                query=query,
                retrieval_config={
                    "top_k": max_results,
                    "relevance_score": 0.7
                }
            )
            
            return memories
            
        except Exception as e:
            print(f"Error retrieving memories: {e}")
            return []

# 글로벌 메모리 에이전트 인스턴스
memory_agent = MemoryEnabledAgent()

@app.entrypoint
async def memory_enhanced_agent(payload, context):
    """
    Memory 서비스 통합 에이전트
    
    특징:
    - 대화 기억 저장
    - 의미론적 컨텍스트 검색
    - 장기 기억 활용
    """
    
    user_message = payload.get("message", "")
    actor_id = payload.get("user_id", "anonymous_user")
    session_id = context.session_id or "default_session"
    
    # 관련 컨텍스트 검색
    relevant_memories = await memory_agent.retrieve_relevant_context(
        query=user_message,
        actor_id=actor_id,
        session_id=session_id
    )
    
    # 컨텍스트 기반 응답 생성
    if relevant_memories:
        context_info = "\n".join([
            f"- {memory.get('content', {}).get('text', '')[:100]}..."
            for memory in relevant_memories[:3]
        ])
        ai_response = f"Based on our previous conversations:\n{context_info}\n\n" \
                     f"Regarding '{user_message}': This is my contextual response."
    else:
        ai_response = f"I understand you're asking about '{user_message}'. " \
                     f"This appears to be a new topic in our conversation."
    
    # 대화를 메모리에 저장
    try:
        await memory_agent.store_conversation(
            actor_id=actor_id,
            session_id=session_id,
            user_message=user_message,
            ai_response=ai_response
        )
        memory_stored = True
    except Exception as e:
        print(f"Failed to store conversation: {e}")
        memory_stored = False
    
    return {
        "response": ai_response,
        "memory_status": {
            "memory_id": memory_agent.memory_id,
            "relevant_memories_found": len(relevant_memories),
            "memory_stored": memory_stored
        },
        "context": {
            "actor_id": actor_id,
            "session_id": session_id,
            "memories_used": [
                {
                    "relevance_score": memory.get("relevanceScore", 0),
                    "content_preview": memory.get("content", {}).get("text", "")[:50] + "..."
                }
                for memory in relevant_memories[:2]
            ]
        }
    }

if __name__ == "__main__":
    memory_enhanced_agent.serve(host="0.0.0.0", port=8080)
```

#### Memory 에이전트 테스트
```bash
# Memory 에이전트 실행
python src/my_agent/memory_enhanced_agent.py

# 시리즈 대화 테스트로 기억 기능 확인
USER_ID="test_user_001"
SESSION_ID="conversation_$(date +%s)"

# 첫 번째 대화 - 정보 저장
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $SESSION_ID" \
  -d '{
    "message": "My name is John and I love programming in Python",
    "user_id": "'$USER_ID'"
  }'

# 잠시 대기 (메모리 처리 시간)
sleep 10

# 두 번째 대화 - 이전 정보 활용 가능한지 확인
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $SESSION_ID" \
  -d '{
    "message": "What programming language do I like?",
    "user_id": "'$USER_ID'"
  }'

# 세 번째 대화 - 더 복합적인 컨텍스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: $SESSION_ID" \
  -d '{
    "message": "Can you recommend some Python libraries for my projects?",
    "user_id": "'$USER_ID'"
  }'
```

### 5.2 고급 Memory 패턴

#### 사용자 프로파일 관리
```python
# src/my_agent/profile_aware_agent.py
from bedrock_agentcore.memory.constants import StrategyType

class UserProfileManager:
    """사용자 프로파일 기반 메모리 관리"""
    
    def __init__(self, memory_client):
        self.memory_client = memory_client
        self.profile_memory_id = None
    
    async def initialize_profile_memory(self):
        """사용자 프로파일 전용 메모리 초기화"""
        strategies = [
            {
                StrategyType.USER_PREFERENCE.value: {
                    "name": "UserProfileStrategy",
                    "description": "사용자 선호도 및 프로파일 정보 관리"
                }
            }
        ]
        
        memory = await asyncio.to_thread(
            self.memory_client.create_memory_and_wait,
            name="user-profiles-memory",
            strategies=strategies,
            event_expiry_days=365  # 1년간 보관
        )
        
        self.profile_memory_id = memory["memoryId"]
    
    async def update_user_profile(self, user_id: str, profile_data: dict):
        """사용자 프로파일 업데이트"""
        if not self.profile_memory_id:
            await self.initialize_profile_memory()
        
        # 프로파일 데이터를 블롭 이벤트로 저장
        await asyncio.to_thread(
            self.memory_client.create_blob_event,
            memory_id=self.profile_memory_id,
            actor_id=user_id,
            session_id="profile_session",
            data=profile_data
        )
    
    async def get_user_preferences(self, user_id: str):
        """사용자 선호도 조회"""
        if not self.profile_memory_id:
            return {}
        
        try:
            memories = await asyncio.to_thread(
                self.memory_client.retrieve_memories,
                memory_id=self.profile_memory_id,
                namespace=f"/actor/{user_id}/strategy/UserProfileStrategy",
                query="user preferences settings profile"
            )
            
            # 가장 최근의 프로파일 정보 반환
            if memories:
                return memories[0].get("content", {})
            
        except Exception as e:
            print(f"Error retrieving user preferences: {e}")
        
        return {}
```

## 6. Tools 서비스 활용

### 6.1 Code Interpreter 통합

#### 코드 실행 에이전트
```python
# src/my_agent/code_execution_agent.py
import json
import re
from bedrock_agentcore import BedrockAgentCoreApp
from bedrock_agentcore.tools import CodeInterpreter, code_session

app = BedrockAgentCoreApp()

class CodeExecutionAgent:
    """코드 실행 기능이 있는 에이전트"""
    
    def __init__(self):
        self.code_interpreter = None
    
    def extract_python_code(self, text: str):
        """텍스트에서 Python 코드 블록 추출"""
        # 코드 블록 패턴 매칭
        code_pattern = r'```(?:python)?\n(.*?)```'
        matches = re.findall(code_pattern, text, re.DOTALL)
        
        if matches:
            return matches[0].strip()
        
        # 간단한 파이썬 문법 감지
        python_keywords = ['print', 'import', 'def ', 'for ', 'if ', 'while ', '=']
        lines = text.split('\n')
        code_lines = []
        
        for line in lines:
            if any(keyword in line for keyword in python_keywords):
                code_lines.append(line)
        
        return '\n'.join(code_lines) if code_lines else None
    
    async def execute_code_safely(self, code: str):
        """안전한 코드 실행"""
        try:
            # 코드 인터프리터 세션 사용
            async with code_session() as interpreter:
                result = await asyncio.to_thread(
                    interpreter.invoke,
                    "executeCode",
                    {"code": code}
                )
                
                return {
                    "success": True,
                    "output": result.get("output", ""),
                    "error": result.get("error"),
                    "execution_time": result.get("executionTime", 0)
                }
                
        except Exception as e:
            return {
                "success": False,
                "output": "",
                "error": str(e),
                "execution_time": 0
            }

code_agent = CodeExecutionAgent()

@app.entrypoint
async def code_execution_agent(payload):
    """
    코드 실행 에이전트
    
    특징:
    - Python 코드 자동 감지 및 실행
    - 안전한 샌드박스 환경
    - 실행 결과 반환
    """
    
    user_message = payload.get("message", "")
    
    # 사용자 메시지에서 코드 추출
    python_code = code_agent.extract_python_code(user_message)
    
    response_parts = []
    
    if python_code:
        response_parts.append("I found Python code in your message. Let me execute it:")
        response_parts.append(f"\n```python\n{python_code}\n```\n")
        
        # 코드 실행
        execution_result = await code_agent.execute_code_safely(python_code)
        
        if execution_result["success"]:
            if execution_result["output"]:
                response_parts.append(f"**Output:**\n```\n{execution_result['output']}\n```")
            else:
                response_parts.append("Code executed successfully with no output.")
            
            response_parts.append(f"Execution time: {execution_result['execution_time']:.3f}s")
        else:
            response_parts.append(f"**Error:**\n```\n{execution_result['error']}\n```")
        
        ai_response = "\n\n".join(response_parts)
        
        return {
            "response": ai_response,
            "code_execution": {
                "code_found": True,
                "code": python_code,
                "execution_result": execution_result
            }
        }
    else:
        # 코드가 없는 경우 일반 응답
        return {
            "response": f"I understand your message: '{user_message}'. " \
                       f"If you want me to execute Python code, please include it in your message.",
            "code_execution": {
                "code_found": False,
                "suggestion": "Include Python code in ```python``` blocks for execution."
            }
        }

if __name__ == "__main__":
    code_execution_agent.serve(host="0.0.0.0", port=8080)
```

#### Code Interpreter 테스트
```bash
# 코드 실행 에이전트 시작
python src/my_agent/code_execution_agent.py

# 간단한 계산 테스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Can you execute this code?\n```python\nresult = 15 * 8 + 42\nprint(f\"The result is: {result}\")\n```"
  }'

# 데이터 분석 예제
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Please run this data analysis:\n```python\nimport statistics\ndata = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]\nprint(f\"Mean: {statistics.mean(data)}\")\nprint(f\"Median: {statistics.median(data)}\")\nprint(f\"Standard deviation: {statistics.stdev(data):.2f}\")\n```"
  }'

# 에러 처리 테스트
curl -X POST http://localhost:8080/invocations \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What happens with this code?\n```python\nprint(undefined_variable)\n```"
  }'
```

### 6.2 Browser Tool 통합

#### 웹 스크래핑 에이전트
```python
# src/my_agent/web_browsing_agent.py
import asyncio
import websockets
import json
from bedrock_agentcore import BedrockAgentCoreApp
from bedrock_agentcore.tools import BrowserClient

app = BedrockAgentCoreApp()

class WebBrowsingAgent:
    """웹 브라우징 기능이 있는 에이전트"""
    
    def __init__(self):
        self.browser_client = BrowserClient(region="us-west-2")
    
    async def browse_website(self, url: str, actions: list = None):
        """웹사이트 탐색 및 정보 추출"""
        try:
            # 브라우저 세션 시작
            websocket_url = await asyncio.to_thread(
                self.browser_client.start_browser_session
            )
            
            # WebSocket 헤더 생성
            headers = await asyncio.to_thread(
                self.browser_client.get_websocket_headers
            )
            
            # WebSocket 연결 및 브라우징
            async with websockets.connect(websocket_url, extra_headers=headers) as websocket:
                
                # 페이지 로드
                await websocket.send(json.dumps({
                    "method": "Page.navigate",
                    "params": {"url": url}
                }))
                
                # 페이지 로드 대기
                await asyncio.sleep(3)
                
                # 페이지 스크린샷 캡처
                await websocket.send(json.dumps({
                    "method": "Page.captureScreenshot",
                    "params": {"format": "png"}
                }))
                
                screenshot_response = await websocket.recv()
                screenshot_data = json.loads(screenshot_response)
                
                # 페이지 내용 추출
                await websocket.send(json.dumps({
                    "method": "Runtime.evaluate",
                    "params": {
                        "expression": "document.title + '\\n' + document.body.innerText.substring(0, 1000)"
                    }
                }))
                
                content_response = await websocket.recv()
                content_data = json.loads(content_response)
                
                return {
                    "success": True,
                    "url": url,
                    "content": content_data.get("result", {}).get("value", ""),
                    "screenshot_available": "data" in screenshot_data.get("result", {})
                }
                
        except Exception as e:
            return {
                "success": False,
                "url": url,
                "error": str(e)
            }
        
        finally:
            # 브라우저 세션 정리
            try:
                await asyncio.to_thread(self.browser_client.stop_browser_session)
            except Exception:
                pass

web_agent = WebBrowsingAgent()

@app.entrypoint
async def web_browsing_agent(payload):
    """
    웹 브라우징 에이전트
    
    특징:
    - 실제 웹페이지 방문
    - 내용 추출 및 분석
    - 스크린샷 캡처
    """
    
    user_message = payload.get("message", "")
    
    # URL 패턴 감지
    import re
    url_pattern = r'https?://[^\s<>"{}|\\^`[\]]+'
    urls = re.findall(url_pattern, user_message)
    
    if urls:
        url = urls[0]  # 첫 번째 URL 사용
        
        # 웹사이트 탐색
        browse_result = await web_agent.browse_website(url)
        
        if browse_result["success"]:
            ai_response = f"I visited {url} and here's what I found:\n\n" \
                         f"**Content Preview:**\n{browse_result['content'][:500]}..."
            
            if browse_result["screenshot_available"]:
                ai_response += "\n\nI also captured a screenshot of the page."
        else:
            ai_response = f"I tried to visit {url} but encountered an error: {browse_result['error']}"
        
        return {
            "response": ai_response,
            "web_browsing": {
                "url_visited": url,
                "browsing_result": browse_result
            }
        }
    else:
        return {
            "response": f"I understand your message: '{user_message}'. " \
                       f"If you want me to browse a website, please include a URL in your message.",
            "web_browsing": {
                "url_found": False,
                "suggestion": "Include a URL (http://... or https://...) for me to browse."
            }
        }

if __name__ == "__main__":
    web_browsing_agent.serve(host="0.0.0.0", port=8080)
```

## 7. Gateway 서비스 활용

### 7.1 API 통합 에이전트

#### 외부 API를 활용하는 에이전트
```python
# src/my_agent/api_integration_agent.py
import json
from bedrock_agentcore import BedrockAgentCoreApp
from bedrock_agentcore.gateway import GatewayClient

app = BedrockAgentCoreApp()

class APIIntegrationAgent:
    """외부 API 통합 에이전트"""
    
    def __init__(self, gateway_id: str):
        self.gateway_client = GatewayClient(region="us-west-2")
        self.gateway_id = gateway_id
    
    async def call_external_api(self, target_name: str, method: str, params: dict):
        """Gateway를 통한 외부 API 호출"""
        try:
            result = await asyncio.to_thread(
                self.gateway_client.invoke_target,
                gateway_id=self.gateway_id,
                target_name=target_name,
                method=method,
                parameters=params
            )
            
            return {
                "success": True,
                "data": result
            }
            
        except Exception as e:
            return {
                "success": False,
                "error": str(e)
            }

# Gateway ID는 환경 변수에서 가져오기
import os
gateway_id = os.environ.get("AGENTCORE_GATEWAY_ID")

if gateway_id:
    api_agent = APIIntegrationAgent(gateway_id)
else:
    api_agent = None

@app.entrypoint
async def api_integration_agent(payload):
    """
    API 통합 에이전트
    
    특징:
    - Gateway를 통한 외부 서비스 연동
    - MCP 호환 API 호출
    - 다양한 외부 도구 활용
    """
    
    if not api_agent:
        return {
            "response": "API Gateway is not configured. Please set AGENTCORE_GATEWAY_ID environment variable.",
            "error": "Gateway not configured"
        }
    
    user_message = payload.get("message", "")
    
    # 간단한 의도 분석 (실제로는 더 정교한 NLP 사용)
    if "weather" in user_message.lower():
        # 날씨 API 호출 예제
        api_result = await api_agent.call_external_api(
            target_name="weather-api",
            method="get_current_weather",
            params={"location": "Seoul"}
        )
        
        if api_result["success"]:
            return {
                "response": f"Current weather information: {api_result['data']}",
                "api_integration": {
                    "service_used": "weather-api",
                    "success": True
                }
            }
        else:
            return {
                "response": "Sorry, I couldn't get weather information right now.",
                "api_integration": {
                    "service_used": "weather-api",
                    "success": False,
                    "error": api_result["error"]
                }
            }
    
    else:
        return {
            "response": f"I understand your message: '{user_message}'. " \
                       f"I can help with weather information and other API-based services.",
            "api_integration": {
                "available_services": ["weather-api", "calendar-api", "email-api"]
            }
        }

if __name__ == "__main__":
    api_integration_agent.serve(host="0.0.0.0", port=8080)
```

---

*Part 3 완료. 다음 Part 4에서는 프레임워크 통합 및 프로덕션 배포를 다룹니다.*
