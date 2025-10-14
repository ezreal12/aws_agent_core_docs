# Amazon Bedrock AgentCore 아키텍처 명세서 - Part 4: Tools, Gateway 및 Observability

## 목차
- Part 1: 시스템 개요 및 핵심 설계
- Part 2: Runtime 서비스 상세 분석
- Part 3: Memory 및 Identity 서비스
- Part 4: Tools, Gateway 및 Observability (현재 문서)
- Part 5: 보안 아키텍처 및 성능 최적화

---

## 5. Tools 서비스 심화 분석

### 5.1 Code Interpreter 상세 구현

#### 5.1.1 아키텍처 개요
```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                     Code Interpreter Service                                   │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                    Session Management Layer                                │  │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌───────────┐ │  │
│  │  │Session Manager  │ │Resource Manager │ │Security Manager │ │State Mgr  │ │  │
│  │  │                 │ │                 │ │                 │ │           │ │  │
│  │  │• CRUD Sessions  │ │• CPU/Memory Lmt │ │• Sandbox Isolat │ │• Exec Ctx │ │  │
│  │  │• Lifecycle Mgmt │ │• Disk Quota     │ │• Code Validation│ │• Variables│ │  │
│  │  │• Timeout Handle │ │• Network Policy │ │• Output Filter  │ │• Persist  │ │  │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘ └───────────┘ │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
│                                        ↑↓                                        │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                      Execution Engine                                      │  │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌───────────┐ │  │
│  │  │Python Runtime   │ │Code Validator   │ │Output Processor │ │File Mgmt  │ │  │
│  │  │                 │ │                 │ │                 │ │           │ │  │
│  │  │• CPython 3.12   │ │• AST Analysis   │ │• Stream Capture │ │• Upload   │ │  │
│  │  │• Package Mgmt   │ │• Dangerous APIs │ │• Format/Filter  │ │• Download │ │  │
│  │  │• Kernel Restart │ │• Resource Check │ │• Error Handling │ │• Temp Dir │ │  │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────┘ └───────────┘ │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

#### 5.1.2 CodeInterpreter 클래스 구현

```python
class CodeInterpreter:
    """
    AWS Code Interpreter 샌드박스 서비스 클라이언트
    
    주요 기능:
    1. 격리된 Python 실행 환경
    2. 세션 기반 상태 관리
    3. 파일 업로드/다운로드
    4. 실행 시간 및 리소스 제한
    """
    
    def __init__(self, 
                 region: str = "us-west-2",
                 timeout: int = 300,
                 max_output_size: int = 1024*1024):  # 1MB
        """
        Code Interpreter 클라이언트 초기화
        """
        self.region = region
        self.timeout = timeout
        self.max_output_size = max_output_size
        
        # 세션 상태
        self.identifier: Optional[str] = None
        self.session_id: Optional[str] = None
        
        # AWS 클라이언트
        self.client = boto3.client(
            "bedrock-agentcore",
            region_name=region,
            endpoint_url=get_data_plane_endpoint(region)
        )
        
        # 메트릭 및 로깅
        self.metrics = CodeInterpreterMetrics()
        self.logger = logging.getLogger("code_interpreter")
    
    def start(self) -> str:
        """
        새 코드 인터프리터 세션 시작
        
        반환: 세션 ID
        """
        try:
            self.logger.info("Starting code interpreter session")
            
            response = self.client.start_code_interpreter_session()
            
            self.identifier = response["codeInterpreterIdentifier"]
            self.session_id = response["sessionId"]
            
            self.logger.info(f"Session started: {self.session_id}")
            self.metrics.record_session_start(self.session_id)
            
            return self.session_id
            
        except ClientError as e:
            self.logger.error(f"Failed to start session: {e}")
            raise CodeInterpreterError(f"Session start failed: {e}")
    
    def stop(self) -> None:
        """세션 중지 및 정리"""
        if not self.session_id:
            return
        
        try:
            self.logger.info(f"Stopping session: {self.session_id}")
            
            self.client.stop_code_interpreter_session(
                codeInterpreterIdentifier=self.identifier,
                sessionId=self.session_id
            )
            
            self.metrics.record_session_stop(self.session_id)
            
        except ClientError as e:
            self.logger.warning(f"Error stopping session: {e}")
        
        finally:
            self.identifier = None
            self.session_id = None
    
    def invoke(self, 
               method: str, 
               parameters: Dict[str, Any]) -> Dict[str, Any]:
        """
        코드 실행 메서드 호출
        
        지원 메서드:
        - executeCode: Python 코드 실행
        - uploadFile: 파일 업로드
        - downloadFile: 파일 다운로드
        - getWorkingDirectory: 작업 디렉토리 조회
        """
        if not self.session_id:
            raise CodeInterpreterError("No active session")
        
        try:
            self.logger.debug(f"Invoking method: {method}")
            
            start_time = time.time()
            
            response = self.client.invoke_code_interpreter(
                codeInterpreterIdentifier=self.identifier,
                sessionId=self.session_id,
                method=method,
                parameters=parameters
            )
            
            execution_time = time.time() - start_time
            self.metrics.record_invocation(method, execution_time, True)
            
            return response
            
        except ClientError as e:
            execution_time = time.time() - start_time
            self.metrics.record_invocation(method, execution_time, False)
            
            self.logger.error(f"Method {method} failed: {e}")
            raise CodeInterpreterError(f"Invocation failed: {e}")
```

#### 5.1.3 컨텍스트 매니저 구현

```python
@contextmanager
def code_session(region: str = "us-west-2", 
                timeout: int = 300,
                auto_cleanup: bool = True):
    """
    코드 인터프리터 세션 컨텍스트 매니저
    
    사용법:
    with code_session() as interpreter:
        result = interpreter.invoke("executeCode", {"code": "print('Hello')"})
    """
    
    interpreter = CodeInterpreter(region=region, timeout=timeout)
    
    try:
        # 세션 시작
        session_id = interpreter.start()
        yield interpreter
        
    except Exception as e:
        logging.error(f"Code interpreter session error: {e}")
        raise
        
    finally:
        # 자동 정리
        if auto_cleanup:
            interpreter.stop()


class CodeExecutionResult:
    """코드 실행 결과를 캡슐화"""
    
    def __init__(self, response: Dict[str, Any]):
        self.raw_response = response
        self.success = response.get("success", False)
        self.output = response.get("output", "")
        self.error = response.get("error")
        self.execution_time = response.get("executionTime", 0)
        self.files_created = response.get("filesCreated", [])
        
    @property
    def has_output(self) -> bool:
        return bool(self.output and self.output.strip())
    
    @property
    def has_error(self) -> bool:
        return bool(self.error)
    
    def __str__(self) -> str:
        if self.has_error:
            return f"Error: {self.error}"
        return self.output or "(no output)"
```

### 5.2 Browser Tool 상세 구현

#### 5.2.1 BrowserClient 아키텍처

```python
class BrowserClient:
    """
    AWS Browser 샌드박스 서비스 클라이언트
    
    특징:
    1. 완전 관리형 브라우저 환경
    2. WebSocket 기반 실시간 제어
    3. 스크린샷 및 DOM 분석
    4. 보안 샌드박스 격리
    """
    
    def __init__(self, 
                 region: str = "us-west-2",
                 viewport_width: int = 1280,
                 viewport_height: int = 720,
                 timeout: int = 30):
        """Browser 클라이언트 초기화"""
        
        self.region = region
        self.viewport_width = viewport_width
        self.viewport_height = viewport_height  
        self.timeout = timeout
        
        # 세션 상태
        self.session_id: Optional[str] = None
        self.websocket_url: Optional[str] = None
        
        # AWS 클라이언트
        self.client = boto3.client(
            "bedrock-agentcore",
            region_name=region,
            endpoint_url=get_data_plane_endpoint(region)
        )
        
        self.logger = logging.getLogger("browser_client")
    
    def start_browser_session(self) -> str:
        """
        새 브라우저 세션 시작
        
        반환: WebSocket URL
        """
        try:
            self.logger.info("Starting browser session")
            
            response = self.client.start_browser_session(
                viewportWidth=self.viewport_width,
                viewportHeight=self.viewport_height
            )
            
            self.session_id = response["sessionId"]
            self.websocket_url = response["websocketUrl"]
            
            self.logger.info(f"Browser session started: {self.session_id}")
            
            return self.websocket_url
            
        except ClientError as e:
            self.logger.error(f"Failed to start browser session: {e}")
            raise BrowserError(f"Session start failed: {e}")
    
    def stop_browser_session(self) -> None:
        """브라우저 세션 중지"""
        if not self.session_id:
            return
            
        try:
            self.logger.info(f"Stopping browser session: {self.session_id}")
            
            self.client.stop_browser_session(sessionId=self.session_id)
            
        except ClientError as e:
            self.logger.warning(f"Error stopping session: {e}")
        
        finally:
            self.session_id = None
            self.websocket_url = None
    
    def get_websocket_headers(self) -> Dict[str, str]:
        """WebSocket 연결용 인증 헤더 생성"""
        if not self.session_id:
            raise BrowserError("No active session")
        
        try:
            response = self.client.get_browser_websocket_headers(
                sessionId=self.session_id
            )
            
            return response["headers"]
            
        except ClientError as e:
            raise BrowserError(f"Failed to get headers: {e}")
```

## 6. Gateway 서비스 심화 분석

### 6.1 Gateway 아키텍처

```python
class AgentCoreGateway:
    """
    AgentCore Gateway 서비스
    
    기능:
    1. 외부 API를 MCP 호환 도구로 변환
    2. 양방향 인증 (Inbound/Outbound)
    3. 자동 API 스키마 변환
    4. 실시간 모니터링 및 로깅
    """
    
    def __init__(self, gateway_config: GatewayConfig):
        self.config = gateway_config
        self.targets: Dict[str, APITarget] = {}
        self.auth_manager = GatewayAuthManager()
        self.metrics = GatewayMetrics()
    
    def add_target(self, 
                   target_name: str,
                   api_spec: Dict[str, Any],
                   auth_config: Optional[Dict] = None) -> None:
        """API 대상 추가"""
        
        target = APITarget(
            name=target_name,
            specification=api_spec,
            authentication=auth_config
        )
        
        # OpenAPI 스키마 검증
        self._validate_openapi_schema(api_spec)
        
        # MCP 도구로 변환
        mcp_tools = self._convert_to_mcp_tools(api_spec)
        target.mcp_tools = mcp_tools
        
        self.targets[target_name] = target
        
        self.logger.info(f"Added target: {target_name} with {len(mcp_tools)} tools")
    
    def _convert_to_mcp_tools(self, openapi_spec: Dict) -> List[MCPTool]:
        """OpenAPI 사양을 MCP 도구로 변환"""
        
        tools = []
        paths = openapi_spec.get("paths", {})
        
        for path, methods in paths.items():
            for method, operation in methods.items():
                if method.upper() in ["GET", "POST", "PUT", "DELETE"]:
                    
                    tool = MCPTool(
                        name=f"{operation.get('operationId', f'{method}_{path}')}",
                        description=operation.get('summary', ''),
                        input_schema=self._extract_input_schema(operation),
                        handler=self._create_api_handler(path, method, operation)
                    )
                    
                    tools.append(tool)
        
        return tools
```

## 7. Observability 서비스

### 7.1 메트릭 수집 시스템

```python
class ObservabilityCollector:
    """
    AgentCore 관찰 가능성 데이터 수집기
    
    수집 데이터:
    1. 성능 메트릭 (응답시간, 처리량)
    2. 에러 추적 및 분석
    3. 사용자 행동 패턴
    4. 리소스 사용량
    """
    
    def __init__(self):
        self.cloudwatch = boto3.client('cloudwatch')
        self.xray_recorder = xray_recorder
        self.custom_metrics: Dict[str, Any] = {}
    
    def record_agent_invocation(self,
                              agent_id: str,
                              duration: float,
                              success: bool,
                              error_type: Optional[str] = None):
        """에이전트 호출 메트릭 기록"""
        
        # CloudWatch 메트릭
        self.cloudwatch.put_metric_data(
            Namespace='AWS/BedrockAgentCore',
            MetricData=[
                {
                    'MetricName': 'InvocationDuration',
                    'Value': duration,
                    'Unit': 'Seconds',
                    'Dimensions': [
                        {'Name': 'AgentId', 'Value': agent_id},
                        {'Name': 'Success', 'Value': str(success)}
                    ]
                }
            ]
        )
        
        # X-Ray 트레이싱
        with self.xray_recorder.in_subsegment('agent_invocation'):
            self.xray_recorder.current_subsegment().put_annotation('agent_id', agent_id)
            self.xray_recorder.current_subsegment().put_annotation('success', success)
            if error_type:
                self.xray_recorder.current_subsegment().put_annotation('error_type', error_type)
    
    def create_dashboard(self) -> str:
        """CloudWatch 대시보드 생성"""
        
        dashboard_body = {
            "widgets": [
                {
                    "type": "metric",
                    "properties": {
                        "metrics": [
                            ["AWS/BedrockAgentCore", "InvocationCount"],
                            ["AWS/BedrockAgentCore", "InvocationDuration"],
                            ["AWS/BedrockAgentCore", "ErrorRate"]
                        ],
                        "period": 300,
                        "stat": "Average",
                        "region": "us-west-2",
                        "title": "AgentCore Performance"
                    }
                }
            ]
        }
        
        response = self.cloudwatch.put_dashboard(
            DashboardName='AgentCore-Operations',
            DashboardBody=json.dumps(dashboard_body)
        )
        
        return response['DashboardArn']
```

---

*Part 4 완료. 다음 Part 5에서는 보안 아키텍처 및 성능 최적화를 다룹니다.*
