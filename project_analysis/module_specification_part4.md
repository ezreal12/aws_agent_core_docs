# Amazon Bedrock AgentCore 모듈/기능 명세서 - Part 4: 통합 및 확장 기능

## 목차
- Part 1: Runtime 모듈 상세 분석
- Part 2: Memory 모듈 완전 명세
- Part 3: Identity 및 Tools 모듈
- Part 4: 통합 및 확장 기능 (현재 문서)
- Part 5: API 호환성 및 성능 특성

---

## 7. Gateway 모듈 명세

### 7.1 모듈 구조
```
bedrock_agentcore.gateway/
├── __init__.py              # 모듈 진입점
├── client.py               # GatewayClient 클래스
├── target_manager.py       # API 대상 관리
├── auth_manager.py         # 인증 관리
└── transformers/           # 데이터 변환기
    ├── __init__.py
    ├── openapi_to_mcp.py   # OpenAPI → MCP 변환
    └── response_transformer.py # 응답 변환
```

### 7.2 GatewayClient 클래스 명세

#### 클래스 정의
```python
class GatewayClient:
    """
    AgentCore Gateway 서비스 클라이언트
    
    Gateway는 외부 API를 MCP(Model Context Protocol) 호환 도구로 변환하여
    에이전트가 표준화된 인터페이스로 다양한 서비스에 접근할 수 있게 합니다.
    
    주요 기능:
    1. OpenAPI 사양을 MCP 도구로 자동 변환
    2. 양방향 인증 (Inbound/Outbound) 지원
    3. 실시간 API 스키마 업데이트
    4. 요청/응답 로깅 및 모니터링
    5. 에러 처리 및 재시도 로직
    
    지원하는 API 형식:
    - OpenAPI 3.0/3.1 사양
    - GraphQL 스키마 (계획)
    - gRPC 서비스 정의 (계획)
    """
    
    def __init__(self,
                 region: str = "us-west-2",
                 gateway_id: Optional[str] = None,
                 boto3_session: Optional[boto3.Session] = None):
        """
        GatewayClient 초기화
        
        Args:
            region: AWS 리전
            gateway_id: 기존 Gateway ID (없으면 새로 생성)
            boto3_session: 사용자 정의 boto3 세션
        """
```

#### Gateway 관리 메서드
```python
def create_gateway(self,
                  name: str,
                  description: Optional[str] = None,
                  inbound_config: Optional[Dict[str, Any]] = None,
                  outbound_config: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """
    새 Gateway 생성
    
    Args:
        name: Gateway 이름
        description: Gateway 설명
        inbound_config: 인바운드 설정 (에이전트 → Gateway)
            {
                "authentication": {
                    "type": "API_KEY" | "JWT" | "OAUTH2",
                    "config": {...}
                },
                "rate_limiting": {
                    "requests_per_second": int,
                    "burst_capacity": int
                },
                "cors": {
                    "allowed_origins": [str],
                    "allowed_methods": [str],
                    "allowed_headers": [str]
                }
            }
        outbound_config: 아웃바운드 설정 (Gateway → 외부 API)
            {
                "default_timeout": int,
                "retry_policy": {
                    "max_attempts": int,
                    "backoff_strategy": "exponential" | "linear"
                },
                "circuit_breaker": {
                    "failure_threshold": int,
                    "recovery_timeout": int
                }
            }
    
    Returns:
        {
            "gatewayId": str,
            "gatewayArn": str,
            "name": str,
            "description": str,
            "status": "CREATING" | "ACTIVE" | "FAILED",
            "createdAt": datetime,
            "endpoint": str  # Gateway 엔드포인트 URL
        }
    """

def get_gateway(self, gateway_id: str) -> Dict[str, Any]:
    """Gateway 정보 조회"""

def update_gateway(self,
                  gateway_id: str,
                  name: Optional[str] = None,
                  description: Optional[str] = None,
                  inbound_config: Optional[Dict[str, Any]] = None,
                  outbound_config: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """Gateway 설정 업데이트"""

def delete_gateway(self, gateway_id: str) -> bool:
    """Gateway 삭제"""

def list_gateways(self,
                 max_results: int = 10,
                 next_token: Optional[str] = None) -> Dict[str, Any]:
    """Gateway 목록 조회"""
```

#### API Target 관리
```python
def add_target(self,
              gateway_id: str,
              target_name: str,
              api_spec: Dict[str, Any],
              auth_config: Optional[Dict[str, Any]] = None,
              transform_config: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """
    Gateway에 API 대상 추가
    
    Args:
        gateway_id: Gateway ID
        target_name: API 대상 이름
        api_spec: OpenAPI 사양
            {
                "openapi": "3.0.1",
                "info": {
                    "title": "Example API",
                    "version": "1.0.0"
                },
                "servers": [
                    {"url": "https://api.example.com/v1"}
                ],
                "paths": {
                    "/users": {
                        "get": {
                            "summary": "List users",
                            "parameters": [...],
                            "responses": {...}
                        }
                    }
                }
            }
        auth_config: 인증 설정
            {
                "type": "API_KEY" | "BEARER_TOKEN" | "BASIC_AUTH" | "OAUTH2",
                "config": {
                    # 인증 타입별 설정
                    "header_name": str,      # API_KEY용
                    "token_url": str,        # OAUTH2용
                    "client_id": str,        # OAUTH2용
                    "client_secret": str     # OAUTH2용
                }
            }
        transform_config: 변환 설정
            {
                "request_mapping": {
                    # 요청 필드 매핑
                    "field_mappings": {
                        "source_field": "target_field"
                    }
                },
                "response_mapping": {
                    # 응답 필드 매핑
                    "field_mappings": {...},
                    "error_mapping": {...}
                }
            }
    
    Returns:
        {
            "targetId": str,
            "targetName": str,
            "gatewayId": str,
            "status": "ACTIVE" | "INACTIVE" | "ERROR",
            "mcp_tools": [
                {
                    "name": str,
                    "description": str,
                    "input_schema": {...},
                    "endpoint": str
                }
            ],
            "createdAt": datetime,
            "lastUpdatedAt": datetime
        }
    
    변환 과정:
    1. OpenAPI 사양 검증
    2. 경로별 MCP 도구 생성
    3. 스키마 변환 (OpenAPI → JSON Schema)
    4. 인증 설정 적용
    5. 테스트 호출 수행
    """

def get_target(self, gateway_id: str, target_name: str) -> Dict[str, Any]:
    """API 대상 정보 조회"""

def update_target(self,
                 gateway_id: str,
                 target_name: str,
                 api_spec: Optional[Dict[str, Any]] = None,
                 auth_config: Optional[Dict[str, Any]] = None,
                 transform_config: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """API 대상 업데이트"""

def remove_target(self, gateway_id: str, target_name: str) -> bool:
    """API 대상 제거"""

def list_targets(self, gateway_id: str) -> List[Dict[str, Any]]:
    """Gateway의 모든 API 대상 조회"""
```

#### API 호출 메서드
```python
def invoke_target(self,
                 gateway_id: str,
                 target_name: str,
                 method: str,
                 parameters: Dict[str, Any],
                 timeout: Optional[int] = None) -> Dict[str, Any]:
    """
    Gateway를 통한 API 호출
    
    Args:
        gateway_id: Gateway ID
        target_name: API 대상 이름
        method: 호출할 메서드/경로 이름
        parameters: 메서드 매개변수
        timeout: 호출 타임아웃 (초)
    
    Returns:
        {
            "success": bool,
            "data": Any,                # 성공 시 응답 데이터
            "error": {                  # 실패 시 에러 정보
                "code": str,
                "message": str,
                "details": {...}
            },
            "metadata": {
                "request_id": str,
                "execution_time": float,
                "target_response_time": float,
                "status_code": int
            }
        }
    
    호출 플로우:
    1. 매개변수 검증
    2. 인증 토큰 획득/갱신
    3. 요청 변환 (MCP → 외부 API 형식)
    4. 외부 API 호출
    5. 응답 변환 (외부 API → MCP 형식)
    6. 에러 처리 및 재시도
    """

async def invoke_target_async(self,
                             gateway_id: str,
                             target_name: str,
                             method: str,
                             parameters: Dict[str, Any],
                             timeout: Optional[int] = None) -> Dict[str, Any]:
    """비동기 API 호출 (invoke_target의 비동기 버전)"""
```

## 8. Session 모듈 명세

### 8.1 MemorySessionManager 클래스

```python
class MemorySessionManager:
    """
    대화형 AI 세션을 위한 고수준 메모리 관리자
    
    이 클래스는 MemoryClient를 기반으로 하여 대화 세션에 특화된
    편의 기능들을 제공합니다:
    
    1. 단기/장기 메모리 통합 관리
    2. 자동 대화 흐름 처리
    3. 컨텍스트 윈도우 관리
    4. LLM 통합 및 콜백 처리
    5. 세션별 메타데이터 관리
    """
    
    def __init__(self,
                 memory_client: MemoryClient,
                 memory_id: str,
                 default_actor_id: Optional[str] = None,
                 default_session_id: Optional[str] = None,
                 context_window_size: int = 10):
        """
        MemorySessionManager 초기화
        
        Args:
            memory_client: MemoryClient 인스턴스
            memory_id: 사용할 메모리 리소스 ID
            default_actor_id: 기본 행위자 ID
            default_session_id: 기본 세션 ID
            context_window_size: 컨텍스트 윈도우 크기 (턴 수)
        """

    def add_turn(self,
                user_message: str,
                assistant_message: str,
                actor_id: Optional[str] = None,
                session_id: Optional[str] = None,
                metadata: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
        """
        대화 턴 추가 (사용자 + 어시스턴트 메시지 쌍)
        
        Args:
            user_message: 사용자 메시지
            assistant_message: 어시스턴트 응답
            actor_id: 행위자 ID (기본값 사용 가능)
            session_id: 세션 ID (기본값 사용 가능)
            metadata: 추가 메타데이터
        
        Returns:
            생성된 이벤트 정보
        """

    def get_conversation_history(self,
                               actor_id: Optional[str] = None,
                               session_id: Optional[str] = None,
                               max_turns: int = 50) -> List[Dict[str, Any]]:
        """
        대화 히스토리 조회
        
        Returns:
            [
                {
                    "turn": int,
                    "user_message": str,
                    "assistant_message": str,
                    "timestamp": datetime,
                    "metadata": {...}
                }
            ]
        """

    def search_relevant_context(self,
                              query: str,
                              actor_id: Optional[str] = None,
                              session_id: Optional[str] = None,
                              max_results: int = 5) -> List[Dict[str, Any]]:
        """관련 컨텍스트 검색 (의미론적 검색)"""

    async def process_turn_with_llm(self,
                                  user_message: str,
                                  llm_callback: Callable[[str, List[Dict]], Awaitable[str]],
                                  actor_id: Optional[str] = None,
                                  session_id: Optional[str] = None,
                                  include_context: bool = True) -> Dict[str, Any]:
        """
        LLM과 통합된 턴 처리
        
        Args:
            user_message: 사용자 메시지
            llm_callback: LLM 호출 함수 (메시지, 컨텍스트) -> 응답
            actor_id: 행위자 ID
            session_id: 세션 ID
            include_context: 관련 컨텍스트 포함 여부
        
        Returns:
            {
                "user_message": str,
                "assistant_message": str,
                "context_used": [Dict],
                "turn_number": int,
                "processing_time": float
            }
        
        처리 플로우:
        1. 관련 컨텍스트 검색 (옵션)
        2. LLM 호출 (사용자 메시지 + 컨텍스트)
        3. 응답 생성
        4. 대화 턴 메모리에 저장
        5. 결과 반환
        """
```

## 9. 프레임워크 통합 모듈

### 9.1 Strands Agents 통합

```python
# bedrock_agentcore.memory.integrations.strands
class StrandsMemoryIntegration:
    """
    Strands Agents 프레임워크와의 메모리 통합
    
    Strands의 Agent와 Task 객체가 AgentCore Memory를 
    자동으로 활용할 수 있도록 하는 통합 레이어입니다.
    """
    
    def __init__(self, memory_client: MemoryClient):
        self.memory_client = memory_client
    
    def create_memory_enabled_agent(self,
                                  agent_config: Dict[str, Any],
                                  memory_config: Dict[str, Any]) -> 'StrandsAgent':
        """
        메모리 기능이 통합된 Strands Agent 생성
        
        Args:
            agent_config: Strands Agent 설정
            memory_config: 메모리 설정
                {
                    "memory_id": str,
                    "actor_id": str,
                    "auto_store": bool,      # 자동 대화 저장
                    "context_retrieval": bool # 자동 컨텍스트 검색
                }
        
        Returns:
            메모리 기능이 확장된 Strands Agent
        """
    
    def wrap_task_with_memory(self,
                            task: 'StrandsTask',
                            memory_config: Dict[str, Any]) -> 'StrandsTask':
        """
        기존 Strands Task에 메모리 기능 추가
        
        기능:
        - 작업 실행 전 관련 컨텍스트 자동 검색
        - 작업 결과 자동 저장
        - 작업 간 컨텍스트 공유
        """

class StrandsAgentCoreAgent(BedrockAgent):
    """
    AgentCore 통합 Strands Agent
    
    기본 Strands BedrockAgent를 확장하여 AgentCore의
    Memory, Identity, Tools 서비스를 자동으로 활용합니다.
    """
    
    def __init__(self,
                 role: str,
                 goal: str,
                 backstory: str,
                 memory_config: Optional[Dict[str, Any]] = None,
                 identity_config: Optional[Dict[str, Any]] = None,
                 tools_config: Optional[Dict[str, Any]] = None,
                 **kwargs):
        """
        AgentCore 통합 에이전트 초기화
        
        Args:
            role, goal, backstory: 표준 Strands Agent 매개변수
            memory_config: 메모리 서비스 설정
            identity_config: 신원 서비스 설정 
            tools_config: 도구 서비스 설정
        """
        
        super().__init__(role=role, goal=goal, backstory=backstory, **kwargs)
        
        # AgentCore 서비스 클라이언트 초기화
        if memory_config:
            self.memory_client = MemoryClient(**memory_config)
            self.session_manager = MemorySessionManager(
                self.memory_client, 
                memory_config["memory_id"]
            )
        
        if identity_config:
            self.identity_client = IdentityClient(**identity_config)
        
        if tools_config:
            self._setup_agentcore_tools(tools_config)
    
    async def execute_task(self, task: 'Task') -> str:
        """
        메모리 통합 작업 실행
        
        실행 플로우:
        1. 작업 컨텍스트 검색 (메모리에서)
        2. 표준 Strands 작업 실행
        3. 실행 결과 메모리에 저장
        4. 결과 반환
        """
        
        # 관련 컨텍스트 검색
        if hasattr(self, 'session_manager'):
            context = self.session_manager.search_relevant_context(
                query=task.description,
                max_results=5
            )
            
            # 컨텍스트를 작업에 추가
            if context:
                task.context = context
        
        # 표준 작업 실행
        result = await super().execute_task(task)
        
        # 결과 저장
        if hasattr(self, 'session_manager'):
            self.session_manager.add_turn(
                user_message=task.description,
                assistant_message=result,
                metadata={
                    "task_type": type(task).__name__,
                    "agent_role": self.role
                }
            )
        
        return result
```

### 9.2 LangChain 통합 (계획)

```python
# bedrock_agentcore.memory.integrations.langchain (향후 구현)
class LangChainMemoryIntegration:
    """
    LangChain과의 메모리 통합 (계획 중)
    
    LangChain의 Memory 클래스들을 AgentCore Memory로 
    대체할 수 있는 어댑터를 제공합니다.
    """
    
    def create_agentcore_memory(self, 
                               memory_id: str) -> 'BaseChatMemory':
        """
        LangChain 호환 메모리 객체 생성
        
        AgentCore Memory를 LangChain의 BaseChatMemory 
        인터페이스로 래핑합니다.
        """
        pass
    
    def create_retrieval_qa_chain(self,
                                 llm: 'BaseLanguageModel',
                                 memory_id: str) -> 'RetrievalQA':
        """
        AgentCore Memory 기반 검색-질답 체인 생성
        """
        pass
```

## 10. 유틸리티 및 헬퍼 함수들

### 10.1 공통 유틸리티

```python
# bedrock_agentcore._utils
def normalize_api_response(response: Dict[str, Any], 
                          field_mappings: Dict[str, str]) -> Dict[str, Any]:
    """
    API 응답 필드명 정규화
    
    AgentCore 서비스들 간의 일관성을 위해 필드명을 표준화합니다.
    예: memoryId ↔ memory_id
    """

def generate_namespace(actor_id: str, 
                      strategy_id: str, 
                      session_id: Optional[str] = None) -> str:
    """
    메모리 네임스페이스 생성
    
    표준 형식: /actor/{actor_id}/strategy/{strategy_id}[/{session_id}]
    """

def validate_memory_strategy(strategy: Dict[str, Any]) -> bool:
    """메모리 전략 설정 검증"""

def parse_agentcore_error(error: Exception) -> Dict[str, Any]:
    """
    AgentCore 에러 파싱 및 분류
    
    Returns:
        {
            "error_type": str,
            "error_code": str, 
            "message": str,
            "retry_after": Optional[int],
            "is_retryable": bool
        }
    """

class AgentCoreException(Exception):
    """AgentCore 기본 예외 클래스"""
    pass

class MemoryException(AgentCoreException):
    """메모리 서비스 관련 예외"""
    pass

class IdentityException(AgentCoreException):
    """신원 서비스 관련 예외"""
    pass

class ToolsException(AgentCoreException):
    """도구 서비스 관련 예외"""
    pass

class GatewayException(AgentCoreException):
    """게이트웨이 서비스 관련 예외"""
    pass
```

### 10.2 설정 관리

```python
# bedrock_agentcore.config
class AgentCoreConfig:
    """
    AgentCore SDK 전역 설정 관리
    """
    
    def __init__(self):
        self.region = os.environ.get("AWS_REGION", "us-west-2")
        self.debug = os.environ.get("AGENTCORE_DEBUG", "false").lower() == "true"
        self.timeout = int(os.environ.get("AGENTCORE_TIMEOUT", "300"))
        
        # 서비스별 설정
        self.memory_config = self._load_memory_config()
        self.identity_config = self._load_identity_config()
        self.tools_config = self._load_tools_config()
    
    def _load_memory_config(self) -> Dict[str, Any]:
        """메모리 서비스 설정 로드"""
        return {
            "default_namespace": os.environ.get("MEMORY_NAMESPACE", "default"),
            "cache_ttl": int(os.environ.get("MEMORY_CACHE_TTL", "3600")),
            "max_results": int(os.environ.get("MEMORY_MAX_RESULTS", "10"))
        }
    
    def _load_identity_config(self) -> Dict[str, Any]:
        """신원 서비스 설정 로드"""
        return {
            "token_cache_ttl": int(os.environ.get("IDENTITY_TOKEN_CACHE_TTL", "3600")),
            "auto_refresh": os.environ.get("IDENTITY_AUTO_REFRESH", "true").lower() == "true"
        }
    
    def _load_tools_config(self) -> Dict[str, Any]:
        """도구 서비스 설정 로드"""
        return {
            "code_interpreter_timeout": int(os.environ.get("CODE_INTERPRETER_TIMEOUT", "300")),
            "browser_timeout": int(os.environ.get("BROWSER_TIMEOUT", "30")),
            "auto_cleanup": os.environ.get("TOOLS_AUTO_CLEANUP", "true").lower() == "true"
        }

# 전역 설정 인스턴스
config = AgentCoreConfig()
```

---

*Part 4 완료. 다음 Part 5에서는 API 호환성 및 성능 특성을 다룹니다.*
