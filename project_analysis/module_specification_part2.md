# Amazon Bedrock AgentCore 모듈/기능 명세서 - Part 2: Memory 모듈 완전 명세

## 목차
- Part 1: Runtime 모듈 상세 분석
- Part 2: Memory 모듈 완전 명세 (현재 문서)
- Part 3: Identity 및 Tools 모듈
- Part 4: 통합 및 확장 기능
- Part 5: API 호환성 및 성능 특성

---

## 3. Memory 모듈 개요

### 3.1 모듈 구조
```
bedrock_agentcore.memory/
├── __init__.py              # 모듈 진입점
├── client.py               # MemoryClient 메인 클래스
├── controlplane.py         # 제어 평면 클라이언트
├── session.py              # 세션 관리자
├── constants.py            # 상수 및 열거형
├── models/                 # 데이터 모델
│   ├── __init__.py
│   ├── DictWrapper.py      # 딕셔너리 래퍼
│   └── models.py           # 핵심 모델들
└── integrations/           # 프레임워크 통합
    ├── __init__.py
    ├── strands/            # Strands 통합
    └── langchain/          # LangChain 통합 (예정)
```

### 3.2 핵심 의존성 및 버전 요구사항
```python
# 필수 의존성
boto3>=1.34.0               # AWS SDK
botocore>=1.34.0            # Boto3 코어
pydantic>=2.0.0             # 데이터 검증

# 선택적 의존성 (통합 기능용)
strands-agents>=1.1.0       # Strands 통합
langchain>=0.1.0            # LangChain 통합 (예정)
```

## 4. MemoryClient 클래스 완전 명세

### 4.1 클래스 정의 및 초기화
```python
class MemoryClient:
    """
    Bedrock AgentCore Memory 서비스의 고수준 클라이언트
    
    이 클래스는 제어 평면(Control Plane)과 데이터 평면(Data Plane)을 통합하여
    메모리 리소스 관리와 이벤트 처리를 단일 인터페이스로 제공합니다.
    
    주요 책임:
    1. 메모리 리소스 생명주기 관리 (생성, 조회, 업데이트, 삭제)
    2. 이벤트 저장 및 검색 (대화형, 블롭 데이터)
    3. 메모리 전략 구성 및 최적화
    4. API 호환성 관리 (필드명 정규화 등)
    5. 에러 처리 및 재시도 로직
    
    아키텍처:
    MemoryClient
    ├── gmcp_client (제어 평면) - 메모리 리소스 관리
    └── gmdp_client (데이터 평면) - 이벤트 및 검색
    """
    
    def __init__(self,
                 region_name: Optional[str] = None,
                 boto3_session: Optional[boto3.Session] = None,
                 boto_client_config: Optional[BotocoreConfig] = None,
                 endpoint_urls: Optional[Dict[str, str]] = None):
        """
        MemoryClient 초기화
        
        Args:
            region_name: AWS 리전명 (기본값: boto3 기본 리전)
            boto3_session: 사용자 정의 boto3 세션
            boto_client_config: Botocore 클라이언트 설정
            endpoint_urls: 사용자 정의 엔드포인트 URL
                {
                    "control_plane": "https://...",
                    "data_plane": "https://..."
                }
        
        Raises:
            ValueError: 잘못된 리전명 또는 설정
            NoCredentialsError: AWS 자격 증명 없음
            EndpointConnectionError: 서비스 엔드포인트 연결 실패
        """
```

### 4.2 인스턴스 속성
```python
# 지역 및 세션 관리
self.region_name: str
    # 사용 중인 AWS 리전

self.session: boto3.Session 
    # Boto3 세션 객체

# 서비스 클라이언트들
self.gmcp_client: boto3.client
    # General Memory Control Plane 클라이언트
    # 메모리 리소스 CRUD 작업 담당

self.gmdp_client: boto3.client 
    # General Memory Data Plane 클라이언트
    # 이벤트 저장/검색 작업 담당

# 내부 설정
self._endpoint_urls: Dict[str, str]
    # 제어/데이터 평면 엔드포인트 URL들

self._client_config: Optional[BotocoreConfig]
    # Boto3 클라이언트 설정

# 캐싱 및 최적화
self._memory_cache: Dict[str, Any] = {}
    # 메모리 메타데이터 캐시

self._strategy_cache: Dict[str, List[Dict]] = {}
    # 전략 설정 캐시
```

### 4.3 메모리 리소스 관리 메서드

#### create_memory()
```python
def create_memory(self,
                 name: str,
                 strategies: Optional[List[Dict[str, Any]]] = None,
                 event_expiry_days: int = 90,
                 description: Optional[str] = None,
                 memory_execution_role_arn: Optional[str] = None,
                 client_token: Optional[str] = None) -> Dict[str, Any]:
    """
    새로운 메모리 리소스 생성
    
    Args:
        name: 메모리 리소스 이름 (고유해야 함)
        strategies: 메모리 전략 설정 목록
            [
                {
                    "semanticMemoryStrategy": {
                        "name": "MySemanticStrategy",
                        "description": "의미론적 검색 전략",
                        "configuration": {
                            "embeddingModel": "amazon.titan-embed-text-v1",
                            "similarityThreshold": 0.7,
                            "maxResults": 10
                        }
                    }
                },
                {
                    "summaryMemoryStrategy": {
                        "name": "MySummaryStrategy", 
                        "description": "대화 요약 전략",
                        "configuration": {
                            "triggerEveryNMessages": 5,
                            "contextWindow": 10,
                            "summaryModel": "anthropic.claude-3-haiku"
                        }
                    }
                }
            ]
        event_expiry_days: 이벤트 보관 기간 (일)
        description: 메모리 설명
        memory_execution_role_arn: 실행 역할 ARN
        client_token: 멱등성을 위한 클라이언트 토큰
    
    Returns:
        {
            "memoryId": str,
            "memoryArn": str,
            "name": str,
            "description": str,
            "status": "CREATING" | "ACTIVE" | "FAILED",
            "createdAt": datetime,
            "eventExpiryDuration": int,
            "memoryStrategies": [...],
            "failureReasons": [...] or None
        }
    
    Raises:
        ValidationException: 잘못된 입력 매개변수
        ResourceLimitExceededException: 메모리 할당량 초과
        ServiceException: 내부 서비스 오류
    """
```

#### create_memory_and_wait()
```python
async def create_memory_and_wait(self,
                               name: str,
                               strategies: Optional[List[Dict[str, Any]]] = None,
                               event_expiry_days: int = 90,
                               max_wait: int = 300,
                               poll_interval: int = 10,
                               **kwargs) -> Dict[str, Any]:
    """
    메모리 생성 후 ACTIVE 상태까지 대기
    
    Args:
        name: 메모리 이름
        strategies: 메모리 전략들
        event_expiry_days: 이벤트 만료 일수
        max_wait: 최대 대기 시간 (초)
        poll_interval: 상태 확인 간격 (초)
        **kwargs: create_memory()에 전달할 추가 인수
    
    Returns:
        ACTIVE 상태의 메모리 정보
    
    Raises:
        TimeoutError: 지정된 시간 내에 ACTIVE 되지 않음
        MemoryCreationError: 메모리 생성 실패
    
    상태 전이:
    CREATING → ACTIVE (성공)
    CREATING → FAILED (실패)
    CREATING → UPDATING → ACTIVE (전략 업데이트 중)
    """
```

#### get_memory()
```python
def get_memory(self, memory_id: str) -> Dict[str, Any]:
    """
    메모리 리소스 정보 조회
    
    Args:
        memory_id: 메모리 ID
    
    Returns:
        메모리 상세 정보 (create_memory 응답과 동일 구조)
    
    Raises:
        ResourceNotFoundException: 메모리가 존재하지 않음
    """
```

#### update_memory()
```python
def update_memory(self,
                 memory_id: str,
                 name: Optional[str] = None,
                 description: Optional[str] = None) -> Dict[str, Any]:
    """
    메모리 메타데이터 업데이트 (전략은 별도 메서드 사용)
    
    Args:
        memory_id: 메모리 ID
        name: 새로운 이름 (선택적)
        description: 새로운 설명 (선택적)
    
    Returns:
        업데이트된 메모리 정보
    """
```

#### delete_memory()
```python
def delete_memory(self, memory_id: str) -> bool:
    """
    메모리 리소스 삭제
    
    Args:
        memory_id: 삭제할 메모리 ID
    
    Returns:
        삭제 성공 여부
    
    Note:
        - 삭제는 비가역적 작업
        - 모든 관련 이벤트와 데이터도 함께 삭제
        - ACTIVE 상태의 메모리만 삭제 가능
    """
```

#### list_memories()
```python
def list_memories(self,
                 max_results: int = 10,
                 next_token: Optional[str] = None,
                 name_contains: Optional[str] = None) -> Dict[str, Any]:
    """
    메모리 리스트 조회 (페이지네이션 지원)
    
    Args:
        max_results: 반환할 최대 결과 수 (1-100)
        next_token: 다음 페이지 토큰
        name_contains: 이름 필터 (부분 일치)
    
    Returns:
        {
            "memories": [
                {
                    "memoryId": str,
                    "name": str,
                    "description": str,
                    "status": str,
                    "createdAt": datetime,
                    "lastModifiedAt": datetime
                }
            ],
            "nextToken": str or None
        }
    """
```

### 4.4 이벤트 관리 메서드

#### create_event()
```python
def create_event(self,
                memory_id: str,
                actor_id: str,
                session_id: str,
                messages: List[Tuple[str, str]],
                event_timestamp: Optional[datetime] = None,
                metadata: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """
    대화형 이벤트 생성
    
    Args:
        memory_id: 대상 메모리 ID
        actor_id: 행위자(사용자) ID
        session_id: 세션 ID
        messages: 메시지 튜플 리스트 [(content, role), ...]
            role: "USER" | "ASSISTANT" | "TOOL" | "OTHER"
        event_timestamp: 이벤트 타임스탬프 (기본값: 현재 시간)
        metadata: 추가 메타데이터
    
    Returns:
        {
            "event": {
                "eventId": str,
                "memoryId": str,
                "actorId": str,
                "sessionId": str,
                "createdAt": datetime,
                "payload": [
                    {
                        "conversational": {
                            "content": {"text": str},
                            "role": str
                        }
                    }
                ]
            }
        }
    
    Example:
        client.create_event(
            memory_id="mem-123",
            actor_id="user-456", 
            session_id="sess-789",
            messages=[
                ("Hello, how are you?", "USER"),
                ("I'm doing well, thank you!", "ASSISTANT")
            ]
        )
    """
```

#### create_blob_event()
```python
def create_blob_event(self,
                     memory_id: str,
                     actor_id: str,
                     session_id: str,
                     data: Any,
                     blob_type: str = "json",
                     content_type: Optional[str] = None,
                     metadata: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """
    블롭(Binary Large Object) 이벤트 생성
    
    Args:
        memory_id: 대상 메모리 ID
        actor_id: 행위자 ID
        session_id: 세션 ID
        data: 저장할 데이터 (JSON 직렬화 가능한 객체)
        blob_type: 블롭 타입 ("json", "binary", "text")
        content_type: MIME 타입 (선택적)
        metadata: 추가 메타데이터
    
    Returns:
        생성된 블롭 이벤트 정보
    
    Use Cases:
        - 사용자 프로파일 데이터 저장
        - 파일 업로드 메타데이터 저장
        - 구조화된 설정 데이터 저장
    """
```

#### get_event()
```python
def get_event(self, memory_id: str, event_id: str) -> Dict[str, Any]:
    """
    특정 이벤트 조회
    
    Args:
        memory_id: 메모리 ID
        event_id: 이벤트 ID
    
    Returns:
        이벤트 상세 정보
    """
```

#### list_events()
```python
def list_events(self,
               memory_id: str,
               actor_id: Optional[str] = None,
               session_id: Optional[str] = None,
               max_results: int = 50,
               next_token: Optional[str] = None,
               start_time: Optional[datetime] = None,
               end_time: Optional[datetime] = None) -> Dict[str, Any]:
    """
    이벤트 리스트 조회 (필터링 및 페이지네이션 지원)
    
    Args:
        memory_id: 메모리 ID
        actor_id: 특정 행위자로 필터링 (선택적)
        session_id: 특정 세션으로 필터링 (선택적)
        max_results: 반환할 최대 결과 수
        next_token: 페이지네이션 토큰
        start_time: 시작 시간 필터
        end_time: 종료 시간 필터
    
    Returns:
        {
            "events": [이벤트 객체들],
            "nextToken": str or None,
            "totalCount": int (근사치)
        }
    """
```

### 4.5 메모리 검색 메서드

#### retrieve_memories()
```python
def retrieve_memories(self,
                     memory_id: str,
                     namespace: str,
                     query: str,
                     retrieval_config: Optional[RetrievalConfig] = None) -> List[Dict[str, Any]]:
    """
    의미론적 메모리 검색
    
    Args:
        memory_id: 검색 대상 메모리 ID
        namespace: 검색 네임스페이스
            형식: "/actor/{actorId}/strategy/{strategyId}[/{sessionId}]"
            예시: "/actor/user123/strategy/semantic_strategy/session456"
        query: 검색 쿼리 문자열
        retrieval_config: 검색 설정
            {
                "top_k": 10,              # 반환할 최대 결과 수
                "relevance_score": 0.7,   # 최소 관련성 점수
                "strategy_id": None,      # 특정 전략으로 제한
                "retrieval_query": None   # 사용자 정의 검색 쿼리
            }
    
    Returns:
        [
            {
                "content": {
                    "text": str,
                    "metadata": {...}
                },
                "relevanceScore": float,
                "recordId": str,
                "namespace": str,
                "createdAt": datetime,
                "lastAccessedAt": datetime
            }
        ]
    
    검색 알고리즘:
        1. 쿼리 벡터화 (임베딩 모델 사용)
        2. 벡터 유사도 검색 (코사인 유사도)
        3. 관련성 점수 계산 및 필터링
        4. Top-K 결과 선정 및 반환
    """
```

#### retrieve_memory_records()
```python
def retrieve_memory_records(self,
                          memory_id: str,
                          namespace: str,
                          query: str,
                          top_k: int = 10,
                          relevance_score: float = 0.0) -> List[Dict[str, Any]]:
    """
    하위 수준 메모리 레코드 검색 (고급 사용자용)
    
    Args:
        memory_id: 메모리 ID
        namespace: 네임스페이스
        query: 검색 쿼리
        top_k: 최대 결과 수 (1-100)
        relevance_score: 최소 관련성 점수 (0.0-1.0)
    
    Returns:
        원시 메모리 레코드 리스트 (API 응답 형식)
    
    Note:
        이 메서드는 retrieve_memories()보다 낮은 수준의 인터페이스로,
        고급 사용자나 디버깅 목적으로 사용됩니다.
    """
```

---

*Part 2 완료. 다음 Part 3에서는 Identity 및 Tools 모듈을 다룹니다.*
