# Amazon Bedrock AgentCore 아키텍처 명세서 - Part 2: Runtime 서비스 상세 분석

## 목차
- Part 1: 시스템 개요 및 핵심 설계
- Part 2: Runtime 서비스 상세 분석 (현재 문서)
- Part 3: Memory 및 Identity 서비스
- Part 4: Tools, Gateway 및 Observability
- Part 5: 보안 아키텍처 및 성능 최적화

---

## 3. Runtime 서비스 심화 분석

### 3.1 Runtime 서비스 아키텍처

#### 3.1.1 전체 Runtime 아키텍처
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        AgentCore Runtime Service                               │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                       Control Plane Layer                                  │  │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐  │  │
│  │  │Runtime Manager│  │Config Manager │  │Deploy Manager │  │Health Check │  │  │
│  │  │               │  │               │  │               │  │             │  │  │
│  │  │• Agent CRUD   │  │• Version Ctrl │  │• Blue/Green   │  │• Heartbeat  │  │  │
│  │  │• Lifecycle    │  │• Rollback     │  │• Canary       │  │• Diagnostics│  │  │
│  │  │• Scaling      │  │• A/B Testing  │  │• Auto Deploy  │  │• SLA Monitor│  │  │
│  │  └───────────────┘  └───────────────┘  └───────────────┘  └─────────────┘  │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
│                                        ↑↓ Service Mesh                            │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                        Data Plane Layer                                    │  │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐  │  │
│  │  │Load Balancer  │  │Agent Pool     │  │Session Mgmt   │  │Context Mgmt │  │  │
│  │  │               │  │               │  │               │  │             │  │  │
│  │  │• ALB/NLB      │  │• Container    │  │• Sticky Sess  │  │• Request ID │  │  │
│  │  │• Health Route │  │• Auto Scale   │  │• State Sync   │  │• Correlation│  │  │
│  │  │• Circuit Brk  │  │• Resource Lmt │  │• Timeout      │  │• Thread Ctx │  │  │
│  │  └───────────────┘  └───────────────┘  └───────────────┘  └─────────────┘  │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
                                        ↑↓ Container Runtime
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        Container Orchestration Layer                           │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                      Amazon ECS with Fargate                               │  │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌─────────────┐  │  │
│  │  │Task Definition│  │Service Config │  │Auto Scaling   │  │Networking   │  │  │
│  │  │               │  │               │  │               │  │             │  │  │
│  │  │• CPU/Memory   │  │• Desired Count│  │• Target Track │  │• ENI Mgmt   │  │  │
│  │  │• Environment  │  │• Update Policy│  │• Step Scaling │  │• Security Grp│  │  │
│  │  │• Secrets      │  │• Placement    │  │• Scheduled    │  │• Subnets    │  │  │
│  │  └───────────────┘  └───────────────┘  └───────────────┘  └─────────────┘  │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 BedrockAgentCoreApp 클래스 심화 분석

**클래스 상속 계층**:
```python
# 완전한 상속 체인
starlette.applications.Starlette
    ↓ (inherits from)
bedrock_agentcore.runtime.app.BedrockAgentCoreApp
    ↓ (extends with)
├── 데코레이터 시스템 (@app.entrypoint, @app.ping, @app.async_task)
├── 컨텍스트 관리 (BedrockAgentCoreContext, RequestContext)
├── 비동기 작업 추적 (AsyncTaskTracker)
├── 상태 관리 (PingStatus, HealthStatus)
├── 미들웨어 체인 (AuthMiddleware, LoggingMiddleware, MetricsMiddleware)
└── 서버 통합 (UvicornServer, HypercornServer)
```

**핵심 메서드 상세 분석**:
```python
class BedrockAgentCoreApp(Starlette):
    """
    BedrockAgentCoreApp 핵심 구현체
    
    주요 책임:
    1. ASGI 애플리케이션 lifecycle 관리
    2. 에이전트 핸들러 등록 및 실행
    3. 컨텍스트 및 세션 관리
    4. 비동기 작업 추적 및 정리
    5. 헬스체크 및 메트릭 수집
    """
    
    def __init__(self, 
                 debug: bool = False,
                 routes: Optional[List[BaseRoute]] = None,
                 middleware: Optional[Sequence[Middleware]] = None,
                 exception_handlers: Optional[Dict[Any, Callable]] = None,
                 on_startup: Optional[Sequence[Callable]] = None,
                 on_shutdown: Optional[Sequence[Callable]] = None,
                 lifespan: Optional[Lifespan] = None):
        """
        애플리케이션 초기화
        
        내부 구현:
        1. Starlette 기본 설정 상속
        2. AgentCore 특화 미들웨어 추가
        3. 기본 라우트 설정 (/ping, /invocations)
        4. 컨텍스트 관리자 초기화
        5. 비동기 작업 추적기 설정
        """
        
        # 기본 라우트 설정
        default_routes = [
            Route("/ping", self._ping_handler, methods=["GET"]),
            Route("/invocations", self._invocations_handler, methods=["POST"]),
            Route("/health", self._health_handler, methods=["GET"]),
            Route("/metrics", self._metrics_handler, methods=["GET"])
        ]
        
        # 사용자 라우트와 병합
        all_routes = default_routes + (routes or [])
        
        # AgentCore 특화 미들웨어 체인
        agentcore_middleware = [
            Middleware(CORSMiddleware, allow_origins=["*"]),
            Middleware(RequestLoggingMiddleware),
            Middleware(MetricsCollectionMiddleware),
            Middleware(ContextManagementMiddleware),
            Middleware(ErrorHandlingMiddleware),
            Middleware(AuthenticationMiddleware)
        ]
        
        # 기본 미들웨어와 병합
        all_middleware = agentcore_middleware + list(middleware or [])
        
        super().__init__(
            debug=debug,
            routes=all_routes,
            middleware=all_middleware,
            exception_handlers=exception_handlers,
            on_startup=on_startup,
            on_shutdown=on_shutdown,
            lifespan=lifespan
        )
        
        # AgentCore 특화 속성
        self.handlers: Dict[str, Callable] = {}
        self._active_tasks: Set[asyncio.Task] = set()
        self._context_manager = BedrockAgentCoreContextManager()
        self._metrics_collector = MetricsCollector()
        self._health_checker = HealthChecker()
```

#### 3.1.3 데코레이터 시스템 상세 구현

**@app.entrypoint 데코레이터**:
```python
def entrypoint(self, handler_name: str = "main"):
    """
    에이전트 엔트리포인트 등록 데코레이터
    
    기능:
    1. 핸들러 함수 등록 및 검증
    2. 시그니처 분석 (context 파라미터 존재 여부)
    3. 래퍼 함수 생성 (에러 처리, 메트릭 수집)
    4. 실행 환경 설정 (serve 메서드 추가)
    """
    
    def decorator(func: Callable) -> Callable:
        # 함수 시그니처 분석
        sig = inspect.signature(func)
        has_context = 'context' in sig.parameters
        
        # 래퍼 함수 생성
        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            start_time = time.time()
            request_id = str(uuid.uuid4())
            
            try:
                # 컨텍스트 설정
                if has_context:
                    context = self._context_manager.get_current_context()
                    if context is None:
                        context = RequestContext(
                            request_id=request_id,
                            session_id=kwargs.get('session_id'),
                            timestamp=datetime.utcnow()
                        )
                    kwargs['context'] = context
                
                # 메트릭 시작
                self._metrics_collector.start_request(request_id, func.__name__)
                
                # 실제 핸들러 실행
                if asyncio.iscoroutinefunction(func):
                    result = await func(*args, **kwargs)
                else:
                    result = func(*args, **kwargs)
                
                # 성공 메트릭 기록
                duration = time.time() - start_time
                self._metrics_collector.record_success(request_id, duration)
                
                return result
                
            except Exception as e:
                # 에러 메트릭 기록
                duration = time.time() - start_time
                self._metrics_collector.record_error(request_id, e, duration)
                
                # 구조화된 에러 응답
                error_response = {
                    "error": {
                        "type": type(e).__name__,
                        "message": str(e),
                        "request_id": request_id,
                        "timestamp": datetime.utcnow().isoformat()
                    }
                }
                
                if self.debug:
                    error_response["error"]["traceback"] = traceback.format_exc()
                
                raise HTTPException(status_code=500, detail=error_response)
        
        # 서비스 실행 메서드 추가
        def serve(host: str = "0.0.0.0", 
                 port: int = 8080, 
                 **uvicorn_kwargs):
            """
            개발용 서버 실행 메서드
            """
            import uvicorn
            
            config = {
                "host": host,
                "port": port,
                "app": self,
                "log_config": self._get_log_config(),
                **uvicorn_kwargs
            }
            
            uvicorn.run(**config)
        
        wrapper.serve = serve
        
        # 핸들러 등록
        self.handlers[handler_name] = wrapper
        
        return wrapper
    
    return decorator
```

**@app.async_task 데코레이터**:
```python
def async_task(self, task_name: Optional[str] = None):
    """
    백그라운드 비동기 작업 등록 데코레이터
    
    기능:
    1. 백그라운드 작업 실행
    2. 작업 생명주기 추적
    3. 자동 정리 (완료/실패 시)
    4. 에러 처리 및 로깅
    """
    
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        async def wrapper(*args, **kwargs):
            task_id = task_name or f"{func.__name__}_{uuid.uuid4().hex[:8]}"
            
            async def task_runner():
                try:
                    logger.info(f"Starting background task: {task_id}")
                    
                    if asyncio.iscoroutinefunction(func):
                        result = await func(*args, **kwargs)
                    else:
                        result = func(*args, **kwargs)
                    
                    logger.info(f"Completed background task: {task_id}")
                    return result
                    
                except Exception as e:
                    logger.error(f"Background task failed: {task_id}, error: {e}")
                    
                    # 에러 알림 (선택적)
                    if hasattr(self, '_error_notifier'):
                        await self._error_notifier.notify(task_id, e)
                    
                    raise
                
                finally:
                    # 작업 목록에서 제거
                    task = asyncio.current_task()
                    if task in self._active_tasks:
                        self._active_tasks.remove(task)
            
            # 작업 생성 및 추적
            task = asyncio.create_task(task_runner())
            self._active_tasks.add(task)
            
            return task
        
        return wrapper
    
    return decorator
```

#### 3.1.4 컨텍스트 관리 시스템

**BedrockAgentCoreContext 구현**:
```python
class BedrockAgentCoreContext:
    """
    글로벌 컨텍스트 관리자
    
    책임:
    1. 요청별 컨텍스트 격리
    2. 스레드 로컬 스토리지 관리
    3. 컨텍스트 상속 및 전파
    4. 리소스 정리
    """
    
    # 스레드 로컬 변수들
    _request_id: ContextVar[Optional[str]] = ContextVar('request_id', default=None)
    _session_id: ContextVar[Optional[str]] = ContextVar('session_id', default=None)
    _user_id: ContextVar[Optional[str]] = ContextVar('user_id', default=None)
    _workload_access_token: ContextVar[Optional[str]] = ContextVar('workload_access_token', default=None)
    _api_key: ContextVar[Optional[str]] = ContextVar('api_key', default=None)
    _correlation_id: ContextVar[Optional[str]] = ContextVar('correlation_id', default=None)
    _parent_span_id: ContextVar[Optional[str]] = ContextVar('parent_span_id', default=None)
    
    @classmethod
    def set_request_context(cls, 
                           request_id: str, 
                           session_id: Optional[str] = None,
                           user_id: Optional[str] = None,
                           correlation_id: Optional[str] = None):
        """
        요청 컨텍스트 설정
        """
        cls._request_id.set(request_id)
        if session_id:
            cls._session_id.set(session_id)
        if user_id:
            cls._user_id.set(user_id)
        if correlation_id:
            cls._correlation_id.set(correlation_id)
    
    @classmethod
    def get_request_id(cls) -> Optional[str]:
        """현재 요청 ID 반환"""
        return cls._request_id.get()
    
    @classmethod
    def get_session_id(cls) -> Optional[str]:
        """현재 세션 ID 반환"""
        return cls._session_id.get()
    
    @classmethod
    def get_correlation_id(cls) -> Optional[str]:
        """현재 상관관계 ID 반환"""
        return cls._correlation_id.get()
    
    @classmethod
    def set_workload_access_token(cls, token: str):
        """워크로드 접근 토큰 설정"""
        cls._workload_access_token.set(token)
    
    @classmethod
    def get_workload_access_token(cls) -> Optional[str]:
        """워크로드 접근 토큰 반환"""
        return cls._workload_access_token.get()
    
    @classmethod
    def set_api_key(cls, api_key: str):
        """API 키 설정"""
        cls._api_key.set(api_key)
    
    @classmethod  
    def get_api_key(cls) -> Optional[str]:
        """API 키 반환"""
        return cls._api_key.get()
    
    @classmethod
    def clear_context(cls):
        """모든 컨텍스트 정리"""
        cls._request_id.set(None)
        cls._session_id.set(None)
        cls._user_id.set(None)
        cls._workload_access_token.set(None)
        cls._api_key.set(None)
        cls._correlation_id.set(None)
        cls._parent_span_id.set(None)
    
    @classmethod
    def copy_context(cls) -> Dict[str, Any]:
        """현재 컨텍스트 복사"""
        return {
            'request_id': cls._request_id.get(),
            'session_id': cls._session_id.get(),
            'user_id': cls._user_id.get(),
            'workload_access_token': cls._workload_access_token.get(),
            'api_key': cls._api_key.get(),
            'correlation_id': cls._correlation_id.get(),
            'parent_span_id': cls._parent_span_id.get()
        }
    
    @classmethod
    def restore_context(cls, context_dict: Dict[str, Any]):
        """컨텍스트 복원"""
        for key, value in context_dict.items():
            if value is not None:
                getattr(cls, f'_{key}').set(value)
```

#### 3.1.5 요청 처리 파이프라인

**전체 요청 처리 흐름**:
```
1. 클라이언트 요청 수신
   ↓
2. ASGI 서버 (Uvicorn) 처리
   ↓
3. 미들웨어 체인 실행
   ├── CORS 미들웨어
   ├── 로깅 미들웨어  
   ├── 메트릭 미들웨어
   ├── 컨텍스트 미들웨어
   ├── 에러 핸들링 미들웨어
   └── 인증 미들웨어
   ↓
4. 라우팅 (Starlette Router)
   ├── /ping → HealthCheck
   ├── /invocations → Agent Handler
   ├── /health → Detailed Health
   └── /metrics → Prometheus Metrics
   ↓
5. 핸들러 실행
   ├── 컨텍스트 설정
   ├── 파라미터 검증
   ├── 비즈니스 로직 실행
   └── 응답 생성
   ↓
6. 미들웨어 체인 역실행
   ├── 응답 로깅
   ├── 메트릭 수집
   ├── 컨텍스트 정리
   └── 에러 변환
   ↓
7. 클라이언트 응답 전송
```

**상세 미들웨어 구현**:
```python
class ContextManagementMiddleware:
    """
    요청별 컨텍스트 관리 미들웨어
    """
    
    def __init__(self, app: ASGIApp):
        self.app = app
    
    async def __call__(self, scope: Scope, receive: Receive, send: Send):
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return
        
        # 요청 정보 추출
        request = Request(scope, receive)
        
        # 컨텍스트 설정
        request_id = str(uuid.uuid4())
        session_id = request.headers.get("X-Amzn-Bedrock-AgentCore-Runtime-Session-Id")
        user_id = request.headers.get("X-Amzn-Bedrock-AgentCore-User-Id")
        correlation_id = request.headers.get("X-Correlation-Id", request_id)
        
        BedrockAgentCoreContext.set_request_context(
            request_id=request_id,
            session_id=session_id,
            user_id=user_id,
            correlation_id=correlation_id
        )
        
        try:
            # 하위 미들웨어 및 애플리케이션 실행
            await self.app(scope, receive, send)
        finally:
            # 컨텍스트 정리
            BedrockAgentCoreContext.clear_context()


class MetricsCollectionMiddleware:
    """
    메트릭 수집 미들웨어
    """
    
    def __init__(self, app: ASGIApp):
        self.app = app
        self.metrics_collector = MetricsCollector()
    
    async def __call__(self, scope: Scope, receive: Receive, send: Send):
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return
        
        start_time = time.time()
        request = Request(scope, receive)
        
        # 요청 메트릭 시작
        self.metrics_collector.increment_counter(
            "http_requests_total",
            labels={"method": request.method, "path": request.url.path}
        )
        
        status_code = 500  # 기본값
        
        async def send_wrapper(message):
            nonlocal status_code
            if message["type"] == "http.response.start":
                status_code = message["status"]
            await send(message)
        
        try:
            await self.app(scope, receive, send_wrapper)
        except Exception as e:
            status_code = 500
            raise
        finally:
            # 응답 메트릭 기록
            duration = time.time() - start_time
            
            self.metrics_collector.record_histogram(
                "http_request_duration_seconds",
                duration,
                labels={
                    "method": request.method, 
                    "path": request.url.path,
                    "status": str(status_code)
                }
            )
            
            if status_code >= 400:
                self.metrics_collector.increment_counter(
                    "http_requests_errors_total",
                    labels={
                        "method": request.method,
                        "path": request.url.path,
                        "status": str(status_code)
                    }
                )
```

---

*Part 2 완료. 계속해서 Part 3에서는 Memory 및 Identity 서비스의 상세 분석을 다룹니다.*
