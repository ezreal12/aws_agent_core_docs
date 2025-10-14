# Amazon Bedrock AgentCore 모듈/기능 명세서 - Part 1: Runtime 모듈 상세 분석

## 목차
- Part 1: Runtime 모듈 상세 분석 (현재 문서)
- Part 2: Memory 모듈 완전 명세
- Part 3: Identity 및 Tools 모듈
- Part 4: 통합 및 확장 기능
- Part 5: API 호환성 및 성능 특성

---

## 1. Runtime 모듈 개요

### 1.1 모듈 구조
```
bedrock_agentcore.runtime/
├── __init__.py           # 모듈 진입점
├── app.py               # BedrockAgentCoreApp 메인 클래스
├── context.py           # 컨텍스트 관리 시스템
├── models.py            # 데이터 모델 정의
├── utils.py             # 유틸리티 함수
└── middleware/          # 미들웨어 컴포넌트
    ├── auth.py
    ├── logging.py
    └── metrics.py
```

### 1.2 핵심 의존성
```python
# 외부 의존성
starlette>=0.27.0        # ASGI 웹 프레임워크
uvicorn>=0.23.0          # ASGI 서버
pydantic>=2.0.0          # 데이터 검증
boto3>=1.34.0            # AWS SDK

# 내부 의존성  
bedrock_agentcore._utils  # 공통 유틸리티
bedrock_agentcore.memory  # 메모리 서비스 (선택적)
bedrock_agentcore.identity # 인증 서비스 (선택적)
```

## 2. BedrockAgentCoreApp 클래스 완전 명세

### 2.1 클래스 정의 및 상속
```python
class BedrockAgentCoreApp(Starlette):
    """
    Bedrock AgentCore의 메인 애플리케이션 클래스
    
    Starlette 웹 프레임워크를 기반으로 하여 AgentCore 특화 기능을 추가:
    - 에이전트 핸들러 등록 및 관리
    - 컨텍스트 기반 요청 처리
    - 비동기 작업 추적 및 관리
    - 내장 헬스체크 및 메트릭 엔드포인트
    - AgentCore 서비스와의 통합
    
    상속 계층:
    Starlette (ASGI Application)
        ↓
    BedrockAgentCoreApp
    """
    
    # 클래스 변수
    _DEFAULT_ROUTES = [
        ("GET", "/ping", "_ping_handler"),
        ("POST", "/invocations", "_invocations_handler"),
        ("GET", "/health", "_health_handler"),
        ("GET", "/metrics", "_metrics_handler")
    ]
    
    _DEFAULT_MIDDLEWARE = [
        "CORSMiddleware",
        "RequestLoggingMiddleware", 
        "MetricsCollectionMiddleware",
        "ContextManagementMiddleware",
        "ErrorHandlingMiddleware"
    ]
```

### 2.2 초기화 메서드
```python
def __init__(self,
             debug: bool = False,
             routes: Optional[List[BaseRoute]] = None,
             middleware: Optional[Sequence[Middleware]] = None,
             exception_handlers: Optional[Dict[Any, Callable]] = None,
             on_startup: Optional[Sequence[Callable]] = None,
             on_shutdown: Optional[Sequence[Callable]] = None,
             lifespan: Optional[Lifespan] = None,
             agentcore_config: Optional[Dict[str, Any]] = None) -> None:
    """
    BedrockAgentCoreApp 초기화
    
    Args:
        debug: 디버그 모드 활성화 여부
        routes: 사용자 정의 라우트 (기본 라우트에 추가됨)
        middleware: 사용자 정의 미들웨어 (기본 미들웨어에 추가됨)
        exception_handlers: 예외 핸들러 매핑
        on_startup: 시작 시 실행할 함수 목록
        on_shutdown: 종료 시 실행할 함수 목록
        lifespan: 애플리케이션 수명 주기 관리자
        agentcore_config: AgentCore 특화 설정
            - enable_metrics: 메트릭 수집 활성화 (기본: True)
            - enable_tracing: 분산 추적 활성화 (기본: True) 
            - max_request_size: 최대 요청 크기 (기본: 10MB)
            - request_timeout: 요청 타임아웃 (기본: 300초)
    
    Raises:
        ValueError: 잘못된 설정값 제공 시
        ImportError: 필수 의존성 누락 시
    """
```

### 2.3 핵심 인스턴스 속성
```python
# 에이전트 관리
self.handlers: Dict[str, Callable] = {}
    # 등록된 에이전트 핸들러들
    # 키: 핸들러 이름, 값: 핸들러 함수

self._handler_metadata: Dict[str, Dict[str, Any]] = {}
    # 핸들러 메타데이터 (시그니처, 설정 등)

# 비동기 작업 관리
self._active_tasks: Set[asyncio.Task] = set()
    # 현재 실행 중인 비동기 작업들

self._task_registry: Dict[str, asyncio.Task] = {}
    # 이름으로 식별 가능한 작업들

# 컨텍스트 관리
self._context_manager: ContextManager
    # 요청별 컨텍스트 관리자

# 메트릭 및 모니터링
self._metrics_collector: Optional[MetricsCollector] = None
    # 메트릭 수집기 (활성화된 경우)

self._health_checker: HealthChecker
    # 헬스체크 관리자

# 설정
self._agentcore_config: Dict[str, Any]
    # AgentCore 특화 설정들
```

### 2.4 데코레이터 메서드들

#### @app.entrypoint 데코레이터
```python
def entrypoint(self, 
               name: str = "main",
               timeout: Optional[int] = None,
               max_retries: int = 0,
               retry_delay: float = 1.0) -> Callable:
    """
    에이전트 엔트리포인트 등록 데코레이터
    
    Args:
        name: 핸들러 식별 이름 (기본: "main")
        timeout: 핸들러별 타임아웃 (초)
        max_retries: 실패 시 최대 재시도 횟수
        retry_delay: 재시도 간격 (초)
    
    Returns:
        데코레이트된 핸들러 함수
        
    Example:
        @app.entrypoint(name="chat_handler", timeout=30)
        def chat_agent(payload, context):
            return {"response": "Hello!"}
            
        @app.entrypoint()
        async def async_agent(payload):
            await some_async_operation()
            return {"status": "completed"}
    
    핸들러 함수 시그니처 패턴:
    1. handler(payload: Dict) -> Dict
    2. handler(payload: Dict, context: RequestContext) -> Dict
    3. async handler(payload: Dict) -> Dict
    4. async handler(payload: Dict, context: RequestContext) -> Dict
    
    자동 추가 기능:
    - 시그니처 분석 및 컨텍스트 주입
    - 에러 처리 및 구조화된 응답
    - 메트릭 수집 (실행 시간, 성공/실패율)
    - 재시도 로직 (설정된 경우)
    - serve() 메서드 자동 추가
    """
```

#### @app.async_task 데코레이터
```python
def async_task(self,
               name: Optional[str] = None,
               auto_cleanup: bool = True,
               error_handler: Optional[Callable] = None) -> Callable:
    """
    백그라운드 비동기 작업 등록 데코레이터
    
    Args:
        name: 작업 식별 이름 (자동 생성 가능)
        auto_cleanup: 완료 시 자동 정리 여부
        error_handler: 사용자 정의 에러 핸들러
    
    Returns:
        비동기 작업 함수
        
    Example:
        @app.async_task(name="data_processor")
        async def process_data():
            # 장시간 실행되는 작업
            pass
            
        @app.async_task(error_handler=custom_error_handler)
        async def risky_operation():
            # 실패 가능성이 있는 작업
            pass
    
    기능:
    - 백그라운드에서 비동기 실행
    - 작업 생명주기 추적
    - 자동 에러 처리 및 로깅
    - 애플리케이션 종료 시 정리
    """
```

#### @app.ping 데코레이터 (내부용)
```python
def ping(self, 
         check_dependencies: bool = True,
         custom_checks: Optional[List[Callable]] = None) -> Callable:
    """
    사용자 정의 핑/헬스체크 핸들러 등록
    
    Args:
        check_dependencies: 의존성 상태 확인 포함 여부
        custom_checks: 추가 헬스체크 함수들
    
    내부적으로 사용되는 데코레이터로, 기본 /ping 엔드포인트를 
    사용자 정의 로직으로 확장할 때 사용
    """
```

### 2.5 핵심 메서드들

#### 핸들러 관리 메서드
```python
def register_handler(self, 
                    name: str, 
                    handler: Callable,
                    **metadata) -> None:
    """
    핸들러를 프로그래밍 방식으로 등록
    
    Args:
        name: 핸들러 이름
        handler: 핸들러 함수
        **metadata: 추가 메타데이터
    
    Raises:
        ValueError: 중복된 핸들러 이름
        TypeError: 잘못된 핸들러 시그니처
    """

def unregister_handler(self, name: str) -> bool:
    """
    등록된 핸들러 제거
    
    Args:
        name: 제거할 핸들러 이름
    
    Returns:
        제거 성공 여부
    """

def get_handler(self, name: str) -> Optional[Callable]:
    """핸들러 조회"""

def list_handlers(self) -> List[str]:
    """등록된 모든 핸들러 이름 조회"""
```

#### 작업 관리 메서드
```python
async def create_task(self, 
                     coro: Coroutine,
                     name: Optional[str] = None) -> asyncio.Task:
    """
    추적 가능한 비동기 작업 생성
    
    Args:
        coro: 코루틴 객체
        name: 작업 식별 이름
    
    Returns:
        생성된 작업 객체
    """

async def wait_for_tasks(self, 
                        timeout: Optional[float] = None) -> None:
    """
    모든 활성 작업 완료 대기
    
    Args:
        timeout: 대기 타임아웃 (None이면 무제한)
    """

def cancel_all_tasks(self) -> int:
    """
    모든 활성 작업 취소
    
    Returns:
        취소된 작업 수
    """

def get_task_status(self) -> Dict[str, Any]:
    """
    현재 작업 상태 조회
    
    Returns:
        {
            "active_count": int,
            "completed_count": int, 
            "failed_count": int,
            "tasks": [{"name": str, "status": str, ...}]
        }
    """
```

### 2.6 내장 엔드포인트 핸들러

#### /ping 엔드포인트
```python
async def _ping_handler(self, request: Request) -> Response:
    """
    기본 핑/헬스체크 엔드포인트
    
    응답 형식:
    {
        "status": "Healthy" | "Degraded" | "Unhealthy",
        "timestamp": int,  # Unix 타임스탬프
        "version": str,    # AgentCore 버전
        "uptime": float,   # 가동 시간 (초)
        "checks": {        # 상세 헬스체크 결과
            "memory_usage": float,
            "cpu_usage": float,
            "active_tasks": int,
            "dependencies": {...}
        }
    }
    
    상태 결정 로직:
    - Healthy: 모든 체크 통과
    - Degraded: 일부 체크 실패하나 서비스 가능
    - Unhealthy: 치명적 오류로 서비스 불가
    """
```

#### /invocations 엔드포인트
```python
async def _invocations_handler(self, request: Request) -> Response:
    """
    메인 에이전트 호출 엔드포인트
    
    요청 형식:
    POST /invocations
    Content-Type: application/json
    X-Amzn-Bedrock-AgentCore-Runtime-Session-Id: optional-session-id
    
    {
        "payload": {...},  # 에이전트별 페이로드
        "handler": str,    # 핸들러 이름 (기본: "main")
        "timeout": int,    # 요청별 타임아웃 (선택적)
        "context": {...}   # 추가 컨텍스트 (선택적)
    }
    
    응답 형식:
    {
        "result": {...},       # 에이전트 응답
        "metadata": {
            "handler": str,
            "execution_time": float,
            "request_id": str,
            "session_id": str
        },
        "error": {            # 오류 시에만 포함
            "type": str,
            "message": str,
            "code": str
        }
    }
    """
```

#### /health 엔드포인트
```python
async def _health_handler(self, request: Request) -> Response:
    """
    상세 헬스체크 엔드포인트
    
    /ping보다 더 자세한 정보 제공:
    - 시스템 리소스 사용량
    - 의존성 서비스 상태
    - 최근 에러 통계
    - 성능 지표
    
    응답 예시:
    {
        "overall_status": "healthy",
        "components": {
            "runtime": {"status": "healthy", "details": {...}},
            "memory_service": {"status": "healthy", "response_time_ms": 45},
            "bedrock": {"status": "healthy", "models_available": 12}
        },
        "metrics": {
            "requests_per_second": 150.5,
            "average_response_time": 0.234,
            "error_rate": 0.001
        }
    }
    """
```

#### /metrics 엔드포인트 (Prometheus 호환)
```python
async def _metrics_handler(self, request: Request) -> Response:
    """
    Prometheus 형식 메트릭 엔드포인트
    
    Content-Type: text/plain
    
    메트릭 예시:
    # HELP agentcore_requests_total Total number of requests
    # TYPE agentcore_requests_total counter
    agentcore_requests_total{handler="main",status="success"} 1234
    
    # HELP agentcore_request_duration_seconds Request duration
    # TYPE agentcore_request_duration_seconds histogram
    agentcore_request_duration_seconds_bucket{le="0.1"} 100
    agentcore_request_duration_seconds_bucket{le="0.5"} 450
    agentcore_request_duration_seconds_bucket{le="+Inf"} 500
    agentcore_request_duration_seconds_sum 67.89
    agentcore_request_duration_seconds_count 500
    """
```

---

*Part 1 완료. 다음 Part 2에서는 Memory 모듈의 완전한 명세를 다룹니다.*
