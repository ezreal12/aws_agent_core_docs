# Amazon Bedrock AgentCore 모듈/기능 명세서

## 1. 개요

Amazon Bedrock AgentCore SDK는 모듈형 설계를 채택하여 각 서비스가 독립적으로 사용될 수 있도록 구성되어 있습니다. 본 문서는 각 모듈의 기능과 API 명세를 상세히 설명합니다.

## 2. 핵심 모듈 구조

```
bedrock_agentcore/
├── runtime/          # 런타임 서비스 모듈
├── memory/           # 메모리 서비스 모듈
├── identity/         # 신원 관리 모듈
├── tools/            # 내장 도구 모듈
├── services/         # 서비스 클라이언트 모듈
└── _utils/           # 유틸리티 모듈
```

## 3. Runtime 모듈

### 3.1 BedrockAgentCoreApp 클래스

**목적**: 에이전트 애플리케이션의 메인 진입점 및 HTTP 서버 래퍼

**주요 기능**:
- Starlette 기반 HTTP 서버 구현
- 에이전트 함수를 HTTP 엔드포인트로 래핑
- 요청 컨텍스트 관리
- 비동기 작업 추적 및 헬스 체크

#### 3.1.1 초기화 매개변수
```python
def __init__(self, debug: bool = False, lifespan: Optional[Lifespan] = None)
```

| 매개변수 | 타입 | 설명 |
|---------|------|------|
| debug | bool | 디버그 모드 활성화 (기본값: False) |
| lifespan | Optional[Lifespan] | 시작/종료 시 라이프사이클 매니저 |

#### 3.1.2 데코레이터 메서드

##### @app.entrypoint
```python
def entrypoint(self, func: Callable) -> Callable
```
- **목적**: 함수를 메인 진입점으로 등록
- **반환값**: 데코레이트된 함수 (run 메서드 추가)
- **HTTP 엔드포인트**: `/invocations` (POST)

##### @app.ping
```python
def ping(self, func: Callable) -> Callable
```
- **목적**: 커스텀 핑 상태 핸들러 등록
- **반환값**: 데코레이트된 함수
- **HTTP 엔드포인트**: `/ping` (GET)

##### @app.async_task
```python
def async_task(self, func: Callable) -> Callable
```
- **목적**: 비동기 작업 추적 데코레이터
- **기능**: 실행 중 HEALTHY_BUSY 상태로 변경
- **제약**: async 함수에만 적용 가능

#### 3.1.3 상태 관리 메서드

##### get_current_ping_status()
```python
def get_current_ping_status(self) -> PingStatus
```
- **반환값**: 현재 핑 상태 (HEALTHY, HEALTHY_BUSY)
- **우선순위**: 강제 상태 > 커스텀 핸들러 > 자동 감지

##### 비동기 작업 관리
```python
def add_async_task(self, name: str, metadata: Optional[Dict] = None) -> int
def complete_async_task(self, task_id: int) -> bool
```

#### 3.1.4 서버 실행
```python
def run(self, port: int = 8080, host: Optional[str] = None, **kwargs)
```
- **기본 포트**: 8080
- **호스트 자동 감지**: Docker 환경에서 0.0.0.0, 로컬에서 127.0.0.1

### 3.2 BedrockAgentCoreContext 클래스

**목적**: 요청 컨텍스트 관리 및 글로벌 상태 보관

**주요 기능**:
- 요청 및 세션 ID 관리
- 워크로드 액세스 토큰 관리
- 요청 헤더 저장

### 3.3 RequestContext 클래스

**목적**: 개별 요청에 대한 컨텍스트 정보 제공

**속성**:
```python
@dataclass
class RequestContext:
    session_id: Optional[str]
    request_headers: Optional[Dict[str, str]] = None
```

## 4. Memory 모듈

### 4.1 MemoryClient 클래스

**목적**: Bedrock AgentCore Memory 서비스의 고수준 클라이언트

**초기화**:
```python
def __init__(self, region_name: Optional[str] = None)
```

#### 4.1.1 메모리 관리 메서드

##### create_memory()
```python
def create_memory(
    self,
    name: str,
    strategies: Optional[List[Dict[str, Any]]] = None,
    description: Optional[str] = None,
    event_expiry_days: int = 90,
    memory_execution_role_arn: Optional[str] = None,
) -> Dict[str, Any]
```

##### create_memory_and_wait()
```python
def create_memory_and_wait(
    self,
    name: str,
    strategies: List[Dict[str, Any]],
    description: Optional[str] = None,
    event_expiry_days: int = 90,
    memory_execution_role_arn: Optional[str] = None,
    max_wait: int = 300,
    poll_interval: int = 10,
) -> Dict[str, Any]
```
- **기능**: 메모리 생성 후 ACTIVE 상태까지 대기
- **타임아웃**: 300초 (기본값)
- **폴링 간격**: 10초

#### 4.1.2 메모리 검색 메서드

##### retrieve_memories()
```python
def retrieve_memories(
    self, 
    memory_id: str, 
    namespace: str, 
    query: str, 
    actor_id: Optional[str] = None, 
    top_k: int = 3
) -> List[Dict[str, Any]]
```
- **제약사항**: 네임스페이스에서 와일드카드(*) 미지원
- **반환값**: 관련 메모리 레코드 목록

#### 4.1.3 이벤트 관리 메서드

##### create_event()
```python
def create_event(
    self,
    memory_id: str,
    actor_id: str,
    session_id: str,
    messages: List[Tuple[str, str]],
    event_timestamp: Optional[datetime] = None,
    branch: Optional[Dict[str, str]] = None,
) -> Dict[str, Any]
```

**메시지 형식**:
- 튜플 형태: `(text: str, role: str)`
- 지원 역할: USER, ASSISTANT, TOOL

**브랜치 형식**:
- 새 브랜치: `{"rootEventId": "...", "name": "..."}`
- 기존 브랜치 계속: `{"name": "..."}`

##### create_blob_event()
```python
def create_blob_event(
    self,
    memory_id: str,
    actor_id: str,
    session_id: str,
    blob_data: Any,
    event_timestamp: Optional[datetime] = None,
    branch: Optional[Dict[str, str]] = None,
) -> Dict[str, Any]
```

#### 4.1.4 고급 기능

##### process_turn_with_llm()
```python
def process_turn_with_llm(
    self,
    memory_id: str,
    actor_id: str,
    session_id: str,
    user_input: str,
    llm_callback: Callable[[str, List[Dict[str, Any]]], str],
    retrieval_namespace: Optional[str] = None,
    retrieval_query: Optional[str] = None,
    top_k: int = 3,
    event_timestamp: Optional[datetime] = None,
) -> Tuple[List[Dict[str, Any]], str, Dict[str, Any]]
```
- **기능**: 메모리 검색, LLM 호출, 응답 저장을 하나의 호출로 처리
- **콜백 시그니처**: `(user_input: str, memories: List[Dict]) -> str`

### 4.2 메모리 상수 및 열거형

#### MemoryStatus
```python
class MemoryStatus(Enum):
    CREATING = "CREATING"
    ACTIVE = "ACTIVE"
    FAILED = "FAILED"
```

#### MessageRole
```python
class MessageRole(Enum):
    USER = "USER"
    ASSISTANT = "ASSISTANT"
    TOOL = "TOOL"
```

## 5. Identity 모듈

### 5.1 인증 데코레이터

#### @requires_access_token
```python
def requires_access_token(
    *,
    provider_name: str,
    into: str = "access_token",
    scopes: List[str],
    on_auth_url: Optional[Callable[[str], Any]] = None,
    auth_flow: Literal["M2M", "USER_FEDERATION"],
    callback_url: Optional[str] = None,
    force_authentication: bool = False,
    token_poller: Optional[TokenPoller] = None,
) -> Callable
```

**매개변수**:
| 이름 | 타입 | 설명 |
|------|------|------|
| provider_name | str | 자격 증명 제공자 이름 |
| into | str | 토큰을 주입할 매개변수 이름 |
| scopes | List[str] | OAuth2 스코프 목록 |
| auth_flow | Literal | 인증 플로우 ("M2M" 또는 "USER_FEDERATION") |

#### @requires_api_key
```python
def requires_api_key(*, provider_name: str, into: str = "api_key") -> Callable
```

### 5.2 워크로드 인증

#### 로컬 개발 환경 설정
- **구성 파일**: `.agentcore.json`
- **자동 생성**: 워크로드 ID 및 사용자 ID
- **권한 관리**: AWS IAM과 통합

## 6. Tools 모듈

### 6.1 CodeInterpreter 클래스

**목적**: 안전한 코드 실행 샌드박스 관리

#### 6.1.1 초기화 및 세션 관리
```python
def __init__(self, region: str, session: Optional[boto3.Session] = None)
def start(
    self,
    identifier: Optional[str] = DEFAULT_IDENTIFIER,
    name: Optional[str] = None,
    session_timeout_seconds: Optional[int] = DEFAULT_TIMEOUT,
) -> str
def stop(self)
```

#### 6.1.2 코드 실행
```python
def invoke(self, method: str, params: Optional[Dict] = None)
```

**기본 설정**:
- **식별자**: `aws.codeinterpreter.v1`
- **타임아웃**: 900초
- **지원 언어**: Python (기본), 추가 언어 확장 가능

#### 6.1.3 컨텍스트 매니저
```python
@contextmanager
def code_session(region: str, session: Optional[boto3.Session] = None) -> Generator[CodeInterpreter, None, None]
```

### 6.2 BrowserClient 클래스

**목적**: 웹 자동화를 위한 브라우저 샌드박스 관리

#### 6.2.1 초기화 및 세션 관리
```python
def __init__(self, region: str)
def start(
    self,
    identifier: Optional[str] = DEFAULT_IDENTIFIER,
    name: Optional[str] = None,
    session_timeout_seconds: Optional[int] = DEFAULT_SESSION_TIMEOUT,
    viewport: Optional[Dict[str, int]] = None,
) -> str
def stop(self)
```

#### 6.2.2 웹소켓 연결
```python
def generate_ws_headers(self) -> Tuple[str, Dict[str, str]]
```
- **기능**: 브라우저 자동화를 위한 WebSocket 헤더 생성
- **인증**: AWS SigV4 서명 포함

**기본 설정**:
- **식별자**: `aws.browser.v1`
- **세션 타임아웃**: 3600초
- **뷰포트**: 서비스 기본값 또는 사용자 지정

## 7. 서비스 통합

### 7.1 동적 메서드 포워딩

MemoryClient는 `__getattr__` 메서드를 통해 boto3 클라이언트 메서드를 동적으로 포워딩합니다:

- **Data Plane 메서드**: `bedrock-agentcore` 서비스
- **Control Plane 메서드**: `bedrock-agentcore-control` 서비스

### 7.2 에러 처리

각 모듈은 일관된 에러 처리를 제공합니다:

#### 공통 예외 타입
- `ClientError`: AWS 서비스 오류
- `ValidationException`: 입력 검증 오류
- `ResourceNotFoundException`: 리소스 없음
- `TimeoutError`: 작업 타임아웃

#### 로깅 전략
- 모든 모듈에서 Python `logging` 모듈 사용
- 구조화된 로그 형식 (JSON)
- 요청 ID 및 세션 ID 자동 포함

## 8. 확장성 및 커스터마이징

### 8.1 커스텀 핸들러

#### 커스텀 핑 핸들러
```python
@app.ping
def custom_health_check():
    if external_service_available():
        return PingStatus.HEALTHY
    else:
        return PingStatus.HEALTHY_BUSY
```

#### 커스텀 LLM 콜백
```python
def my_llm_callback(user_input: str, memories: List[Dict]) -> str:
    # 커스텀 LLM 로직
    return response
```

### 8.2 환경별 구성

#### 로컬 개발
- Docker 자동 감지
- 자동 워크로드 ID 생성
- 로컬 구성 파일 관리

#### 프로덕션 배포
- IAM 역할 기반 인증
- 환경 변수 구성
- 자동 확장 지원

## 9. 성능 특성

### 9.1 메모리 서비스
- **이벤트 만료**: 기본 90일
- **검색 결과**: 기본 top_k=3
- **네임스페이스**: 와일드카드 미지원

### 9.2 도구 서비스
- **Code Interpreter**: 최대 900초 실행
- **Browser**: 최대 3600초 세션
- **WebSocket**: 실시간 브라우저 제어

### 9.3 런타임 서비스
- **비동기 작업**: 자동 상태 추적
- **HTTP 서버**: Uvicorn 기반
- **요청 처리**: 동기/비동기 모두 지원

## 10. API 호환성

### 10.1 필드 이름 정규화

Memory API는 입력과 출력에서 서로 다른 필드 이름을 사용합니다:

**입력 (Old Names)**:
- `memoryStrategies`
- `memoryStrategyId`
- `memoryExecutionRoleArn`

**출력 (New Names)**:
- `strategies`
- `strategyId`
- `executionRoleArn`

SDK는 이러한 비대칭성을 자동으로 처리하여 일관된 인터페이스를 제공합니다.

### 10.2 하위 호환성

#### 지원 중단된 메서드
- `save_turn()` → `create_event()` 사용 권장
- `process_turn()` → `retrieve_memories()` + `save_conversation()` 분리 사용

#### 마이그레이션 경로
- 지원 중단 경고 제공
- 점진적 마이그레이션 지원
- v1.0.0에서 완전 제거 예정

---

*이 명세서는 Amazon Bedrock AgentCore SDK v0.1.7을 기준으로 작성되었습니다. API 변경사항은 CHANGELOG.md를 참조하세요.*
