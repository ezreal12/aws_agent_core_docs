# Amazon Bedrock AgentCore 아키텍처 명세서 - Part 3: Memory 및 Identity 서비스

## 목차
- Part 1: 시스템 개요 및 핵심 설계
- Part 2: Runtime 서비스 상세 분석
- Part 3: Memory 및 Identity 서비스 (현재 문서)
- Part 4: Tools, Gateway 및 Observability
- Part 5: 보안 아키텍처 및 성능 최적화

---

## 4. Memory 서비스 심화 분석

### 4.1 Memory 아키텍처 개요

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        AgentCore Memory Service                                │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                        Control Plane                                       │  │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌───────────┐ │  │
│  │  │Memory Manager   │ │Strategy Manager │ │Lifecycle Manager│ │Config Mgr │ │  │
│  │  │                 │ │                 │ │                 │ │           │ │  │
│  │  │• CRUD Operations│ │• Strategy CRUD  │ │• Status Tracking│ │• Validation│ │  │
│  │  │• Memory Catalog │ │• Config Update  │ │• State Machine  │ │• Templates│ │  │
│  │  │• Access Control │ │• Performance    │ │• Error Recovery │ │• Defaults │ │  │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘ └───────────┘ │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
│                                        ↑↓                                        │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                         Data Plane                                         │  │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌───────────┐ │  │
│  │  │Event Storage    │ │Memory Retrieval │ │Strategy Engine  │ │Query Proc│ │  │
│  │  │                 │ │                 │ │                 │ │           │ │  │
│  │  │• Event CRUD     │ │• Semantic Search│ │• Multi-Strategy │ │• Query Opt│ │  │
│  │  │• Blob Storage   │ │• Filtering      │ │• Processing     │ │• Caching  │ │  │
│  │  │• Indexing       │ │• Ranking        │ │• Consolidation  │ │• Batching │ │  │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘ └───────────┘ │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
                                        ↑↓
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        Storage & Processing Layer                              │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌───────────────┐ │
│  │Vector Database  │ │Document Store   │ │Processing Queue │ │Cache Layer    │ │
│  │                 │ │                 │ │                 │ │               │ │
│  │• OpenSearch     │ │• DynamoDB       │ │• SQS/EventBridge│ │• ElastiCache  │ │
│  │• Embeddings     │ │• S3 (Blobs)     │ │• Batch Processing│ │• In-Memory    │ │
│  │• Similarity     │ │• Metadata       │ │• Async Jobs     │ │• Query Cache  │ │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘ └───────────────┘ │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Memory 전략 시스템 (Strategy System)

#### 4.2.1 전략 타입 및 구현

```python
# memory/constants.py에서 정의된 전략 타입들
class StrategyType(Enum):
    """Memory strategy types with enhanced capabilities"""
    
    SEMANTIC = "semanticMemoryStrategy"           # 의미론적 검색
    SUMMARY = "summaryMemoryStrategy"             # 대화 요약
    USER_PREFERENCE = "userPreferenceMemoryStrategy"  # 사용자 선호도
    CUSTOM = "customMemoryStrategy"               # 사용자 정의

# 각 전략의 기본 네임스페이스 패턴
DEFAULT_NAMESPACES = {
    StrategyType.SEMANTIC: ["/actor/{actorId}/strategy/{strategyId}/{sessionId}"],
    StrategyType.SUMMARY: ["/actor/{actorId}/strategy/{strategyId}/{sessionId}"],
    StrategyType.USER_PREFERENCE: ["/actor/{actorId}/strategy/{strategyId}"],
}
```

#### 4.2.2 의미론적 검색 전략 (Semantic Strategy)

```python
class SemanticMemoryStrategy:
    """
    의미론적 메모리 검색 전략
    
    특징:
    1. 벡터 임베딩 기반 유사도 검색
    2. 다중 모델 임베딩 지원
    3. 하이브리드 검색 (키워드 + 의미론적)
    4. 동적 임계값 조정
    """
    
    def __init__(self, config: Dict[str, Any]):
        self.embedding_model = config.get("embeddingModel", "amazon.titan-embed-text-v1")
        self.similarity_threshold = config.get("similarityThreshold", 0.7)
        self.max_results = config.get("maxResults", 10)
        self.hybrid_search = config.get("hybridSearch", True)
        self.reranking_model = config.get("rerankingModel", None)
    
    async def extract_memories(self, 
                             conversation: List[ConversationalMessage],
                             context: Dict[str, Any]) -> List[MemoryRecord]:
        """
        대화에서 의미있는 정보 추출
        
        프로세스:
        1. 대화 내용 분석
        2. 핵심 개념 추출
        3. 벡터 임베딩 생성
        4. 중복 제거
        5. 메타데이터 생성
        """
        extracted_records = []
        
        for message in conversation:
            # 의미있는 내용만 필터링
            if self._is_meaningful_content(message.text):
                # 개념 추출
                concepts = await self._extract_concepts(message.text)
                
                # 임베딩 생성
                embedding = await self._generate_embedding(message.text)
                
                # 메모리 레코드 생성
                record = MemoryRecord(
                    content={"text": message.text},
                    embedding=embedding,
                    metadata={
                        "concepts": concepts,
                        "role": message.role.value,
                        "timestamp": context.get("timestamp"),
                        "session_id": context.get("session_id"),
                        "confidence": self._calculate_confidence(message.text)
                    }
                )
                extracted_records.append(record)
        
        # 중복 제거 및 병합
        return self._deduplicate_and_merge(extracted_records)
    
    async def search_memories(self,
                            query: str,
                            namespace: str,
                            filters: Optional[Dict] = None) -> List[MemoryRecord]:
        """
        의미론적 메모리 검색
        
        검색 알고리즘:
        1. 쿼리 임베딩 생성
        2. 벡터 유사도 검색
        3. 키워드 검색 (하이브리드 모드)
        4. 결과 재순위화
        5. 필터링 및 스코어링
        """
        # 쿼리 임베딩
        query_embedding = await self._generate_embedding(query)
        
        # 벡터 검색
        vector_results = await self._vector_search(
            embedding=query_embedding,
            namespace=namespace,
            top_k=self.max_results * 2  # 재순위화를 위해 더 많이 검색
        )
        
        # 하이브리드 검색 (선택적)
        if self.hybrid_search:
            keyword_results = await self._keyword_search(query, namespace)
            combined_results = self._merge_search_results(vector_results, keyword_results)
        else:
            combined_results = vector_results
        
        # 재순위화
        if self.reranking_model:
            reranked_results = await self._rerank_results(query, combined_results)
        else:
            reranked_results = combined_results
        
        # 필터링 및 임계값 적용
        filtered_results = [
            result for result in reranked_results
            if result.relevance_score >= self.similarity_threshold
        ]
        
        return filtered_results[:self.max_results]
```

#### 4.2.3 요약 전략 (Summarization Strategy)

```python
class SummarizationStrategy:
    """
    대화 요약 전략
    
    기능:
    1. 계층적 요약 (턴별 → 세션별 → 장기간)
    2. 점진적 요약 업데이트
    3. 핵심 정보 보존
    4. 컨텍스트 압축
    """
    
    def __init__(self, config: Dict[str, Any]):
        self.summarization_model = config.get("model", "anthropic.claude-3-haiku-20240307-v1:0")
        self.trigger_threshold = config.get("triggerEveryNMessages", 5)
        self.context_window = config.get("contextWindow", 10)
        self.compression_ratio = config.get("compressionRatio", 0.3)
        self.preserve_entities = config.get("preserveEntities", True)
    
    async def process_conversation_turn(self,
                                     messages: List[ConversationalMessage],
                                     existing_summary: Optional[str] = None) -> str:
        """
        대화 턴 요약 처리
        
        요약 레벨:
        1. 턴 레벨: 개별 대화 턴 요약
        2. 세션 레벨: 세션 내 다중 턴 요약
        3. 장기 레벨: 여러 세션 간 요약
        """
        
        # 컨텍스트 준비
        context = {
            "conversation": messages,
            "existing_summary": existing_summary,
            "entities": await self._extract_entities(messages) if self.preserve_entities else None
        }
        
        # 요약 프롬프트 생성
        prompt = self._build_summarization_prompt(context)
        
        # LLM 호출
        summary = await self._call_llm(prompt)
        
        # 요약 후처리
        processed_summary = await self._post_process_summary(summary, context)
        
        return processed_summary
    
    def _build_summarization_prompt(self, context: Dict[str, Any]) -> str:
        """요약 프롬프트 구성"""
        
        prompt_parts = [
            "# 대화 요약 지침",
            "다음 대화를 간결하고 정확하게 요약하세요.",
            "",
            "## 요약 원칙:",
            "1. 핵심 정보와 결론 유지",
            "2. 중요한 개체명과 날짜 보존",
            "3. 감정과 톤 요약에 포함",
            "4. 액션 아이템과 결정사항 강조",
            ""
        ]
        
        # 기존 요약이 있다면 포함
        if context["existing_summary"]:
            prompt_parts.extend([
                "## 이전 요약:",
                context["existing_summary"],
                "",
                "## 새로운 대화 (이전 요약에 추가할 내용):"
            ])
        else:
            prompt_parts.append("## 요약할 대화:")
        
        # 대화 내용 추가
        for msg in context["conversation"]:
            prompt_parts.append(f"{msg.role.value}: {msg.text}")
        
        # 개체명 정보 추가 (선택적)
        if context.get("entities"):
            prompt_parts.extend([
                "",
                "## 중요 개체명:",
                ", ".join(context["entities"])
            ])
        
        prompt_parts.extend([
            "",
            "## 요약:"
        ])
        
        return "\n".join(prompt_parts)
```

### 4.3 Memory Client 상세 구현

#### 4.3.1 MemoryClient 클래스 아키텍처

```python
class MemoryClient:
    """
    Bedrock AgentCore Memory의 고수준 클라이언트
    
    주요 책임:
    1. 제어 평면과 데이터 평면 통합
    2. API 호환성 관리
    3. 에러 처리 및 재시도
    4. 메트릭 및 로깅
    """
    
    def __init__(self,
                 region_name: Optional[str] = None,
                 boto3_session: Optional[boto3.Session] = None,
                 endpoint_urls: Optional[Dict[str, str]] = None):
        """
        클라이언트 초기화
        
        구성 요소:
        1. 제어 평면 클라이언트 (GMCP)
        2. 데이터 평면 클라이언트 (GMDP)  
        3. 구성 관리자
        4. 메트릭 컬렉터
        """
        
        # 리전 설정
        self.region_name = self._determine_region(region_name, boto3_session)
        
        # 세션 설정
        self.session = boto3_session or boto3.Session()
        
        # 엔드포인트 URL 구성
        self.endpoints = self._configure_endpoints(endpoint_urls)
        
        # 제어 평면 클라이언트 (Memory 리소스 관리)
        self.gmcp_client = self.session.client(
            'bedrock-agentcore-control',
            region_name=self.region_name,
            endpoint_url=self.endpoints['control_plane']
        )
        
        # 데이터 평면 클라이언트 (Event 및 검색)
        self.gmdp_client = self.session.client(
            'bedrock-agentcore',
            region_name=self.region_name,
            endpoint_url=self.endpoints['data_plane']
        )
        
        # 구성 및 유틸리티
        self.config = MemoryClientConfig()
        self.metrics = MemoryMetricsCollector()
        self.logger = logging.getLogger(f"{__name__}.{self.__class__.__name__}")
```

#### 4.3.2 Memory 생명주기 관리

```python
async def create_memory_and_wait(self,
                               name: str,
                               strategies: List[Dict[str, Any]],
                               event_expiry_days: int = 90,
                               max_wait: int = 300,
                               poll_interval: int = 10) -> Dict[str, Any]:
    """
    메모리 생성 및 활성화 대기
    
    프로세스:
    1. 메모리 리소스 생성
    2. 전략 구성 검증
    3. 백엔드 초기화 대기
    4. 상태 모니터링
    5. 에러 처리 및 롤백
    """
    
    start_time = time.time()
    
    try:
        # 1. 메모리 생성 요청
        self.logger.info(f"Creating memory: {name}")
        
        create_response = self.gmcp_client.create_memory(
            name=name,
            memoryStrategies=self._normalize_strategies(strategies),
            eventExpiryDuration=event_expiry_days,
            clientToken=str(uuid.uuid4())
        )
        
        memory_id = create_response["memory"]["memoryId"]
        self.logger.info(f"Memory created with ID: {memory_id}")
        
        # 2. 활성화 대기
        return await self._wait_for_memory_activation(
            memory_id=memory_id,
            max_wait=max_wait,
            poll_interval=poll_interval
        )
        
    except ClientError as e:
        error_code = e.response['Error']['Code']
        
        if error_code == 'ValidationException':
            raise MemoryValidationError(f"Invalid memory configuration: {e}")
        elif error_code == 'ResourceLimitExceededException':
            raise MemoryQuotaExceededError(f"Memory quota exceeded: {e}")
        else:
            raise MemoryCreationError(f"Failed to create memory: {e}")
    
    except Exception as e:
        self.logger.error(f"Unexpected error creating memory: {e}")
        raise

async def _wait_for_memory_activation(self,
                                    memory_id: str,
                                    max_wait: int,
                                    poll_interval: int) -> Dict[str, Any]:
    """
    메모리 활성화 상태 대기
    
    상태 전이:
    CREATING → ACTIVE (성공)
    CREATING → FAILED (실패)
    CREATING → UPDATING → ACTIVE (구성 업데이트 중)
    """
    
    start_time = time.time()
    
    while time.time() - start_time < max_wait:
        try:
            response = self.gmcp_client.get_memory(memoryId=memory_id)
            memory = response["memory"]
            status = MemoryStatus(memory["status"])
            
            self.logger.debug(f"Memory {memory_id} status: {status.value}")
            
            if status == MemoryStatus.ACTIVE:
                self.logger.info(f"Memory {memory_id} is now ACTIVE")
                return memory
            
            elif status == MemoryStatus.FAILED:
                error_msg = memory.get("failureReason", "Unknown failure")
                raise MemoryActivationError(f"Memory activation failed: {error_msg}")
            
            elif status in [MemoryStatus.CREATING, MemoryStatus.UPDATING]:
                # 계속 대기
                await asyncio.sleep(poll_interval)
                continue
            
            else:
                raise MemoryActivationError(f"Unexpected memory status: {status}")
                
        except ClientError as e:
            if e.response['Error']['Code'] == 'ResourceNotFoundException':
                raise MemoryNotFoundError(f"Memory {memory_id} not found")
            else:
                raise MemoryActivationError(f"Error checking memory status: {e}")
    
    # 타임아웃
    raise MemoryActivationTimeoutError(
        f"Memory {memory_id} did not become ACTIVE within {max_wait} seconds"
    )
```

### 4.4 Identity 서비스 심화 분석

#### 4.4.1 Identity 아키텍처

```python
class IdentityClient:
    """
    Bedrock AgentCore Identity 고수준 클라이언트
    
    기능:
    1. OAuth2 자격증명 공급자 관리
    2. API 키 자격증명 공급자 관리
    3. 워크로드 접근 토큰 관리
    4. 사용자 인증 및 권한 부여
    """
    
    def __init__(self, region: str):
        self.region = region
        
        # 제어 평면 클라이언트
        self.cp_client = boto3.client(
            "bedrock-agentcore-control",
            region_name=region,
            endpoint_url=get_control_plane_endpoint(region)
        )
        
        # 데이터 평면 클라이언트 (토큰 발급용)
        self.dp_client = boto3.client(
            "bedrock-agentcore",
            region_name=region,
            endpoint_url=get_data_plane_endpoint(region)
        )
        
        self.logger = logging.getLogger("bedrock_agentcore.identity_client")

    def create_oauth2_credential_provider(self, 
                                        provider_name: str,
                                        client_id: str,
                                        client_secret: str,
                                        authorization_url: str,
                                        token_url: str,
                                        scopes: List[str]) -> Dict[str, Any]:
        """OAuth2 자격증명 공급자 생성"""
        
        request = {
            "providerName": provider_name,
            "oauth2Configuration": {
                "clientId": client_id,
                "clientSecret": client_secret,
                "authorizationUrl": authorization_url,
                "tokenUrl": token_url,
                "scopes": scopes
            }
        }
        
        self.logger.info(f"Creating OAuth2 provider: {provider_name}")
        return self.cp_client.create_oauth2_credential_provider(**request)
```

---

*Part 3 완료. 다음 Part 4에서는 Tools, Gateway 및 Observability 서비스를 다룹니다.*
