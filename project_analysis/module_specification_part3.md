# Amazon Bedrock AgentCore 모듈/기능 명세서 - Part 3: Identity 및 Tools 모듈

## 목차
- Part 1: Runtime 모듈 상세 분석
- Part 2: Memory 모듈 완전 명세
- Part 3: Identity 및 Tools 모듈 (현재 문서)
- Part 4: 통합 및 확장 기능
- Part 5: API 호환성 및 성능 특성

---

## 5. Identity 모듈 완전 명세

### 5.1 모듈 구조
```
bedrock_agentcore.identity/
├── __init__.py              # 모듈 진입점
├── auth.py                 # 인증 데코레이터 및 유틸리티
└── integrations/           # 서비스 통합
    ├── __init__.py
    └── services/
        └── identity.py     # IdentityClient 클래스
```

### 5.2 IdentityClient 클래스 상세 명세

#### 클래스 정의 및 초기화
```python
class IdentityClient:
    """
    Bedrock AgentCore Identity 서비스 클라이언트
    
    이 클래스는 AgentCore의 신원 관리 기능을 제공합니다:
    1. OAuth2 자격증명 공급자 관리
    2. API 키 자격증명 공급자 관리  
    3. 워크로드 접근 토큰 발급 및 관리
    4. 사용자 인증 및 권한 부여
    5. 제3자 서비스와의 인증 통합
    
    지원하는 인증 플로우:
    - M2M (Machine-to-Machine) 인증
    - USER_FEDERATION 인증
    - API Key 기반 인증
    """
    
    def __init__(self, 
                 region: str,
                 boto3_session: Optional[boto3.Session] = None,
                 endpoint_url: Optional[str] = None):
        """
        IdentityClient 초기화
        
        Args:
            region: AWS 리전명
            boto3_session: 사용자 정의 boto3 세션
            endpoint_url: 사용자 정의 엔드포인트 URL
        
        Raises:
            ValueError: 잘못된 리전명
            NoCredentialsError: AWS 자격 증명 없음
        """
```

#### OAuth2 자격증명 공급자 관리
```python
def create_oauth2_credential_provider(self,
                                    provider_name: str,
                                    client_id: str,
                                    client_secret: str,
                                    authorization_url: str,
                                    token_url: str,
                                    scopes: List[str],
                                    additional_config: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """
    OAuth2 자격증명 공급자 생성
    
    Args:
        provider_name: 공급자 이름 (고유해야 함)
        client_id: OAuth2 클라이언트 ID
        client_secret: OAuth2 클라이언트 시크릿
        authorization_url: 인증 URL
        token_url: 토큰 발급 URL
        scopes: 요청할 OAuth2 스코프 목록
        additional_config: 추가 설정
            {
                "refresh_token_url": str,       # 토큰 갱신 URL
                "revoke_token_url": str,        # 토큰 폐기 URL
                "userinfo_url": str,            # 사용자 정보 URL
                "issuer": str,                  # JWT 발급자
                "audience": str,                # JWT 대상
                "token_endpoint_auth_method": str  # 인증 방식
            }
    
    Returns:
        {
            "credentialProviderId": str,
            "credentialProviderArn": str,
            "providerName": str,
            "authFlow": "USER_FEDERATION",
            "oauth2Configuration": {
                "clientId": str,
                "authorizationUrl": str,
                "tokenUrl": str,
                "scopes": [str]
            },
            "createdAt": datetime,
            "status": "CREATING" | "ACTIVE" | "FAILED"
        }
    
    Example:
        client.create_oauth2_credential_provider(
            provider_name="slack-oauth",
            client_id="your-slack-client-id",
            client_secret="your-slack-client-secret", 
            authorization_url="https://slack.com/oauth/v2/authorize",
            token_url="https://slack.com/api/oauth.v2.access",
            scopes=["chat:write", "channels:read"]
        )
    """

def get_oauth2_credential_provider(self, provider_id: str) -> Dict[str, Any]:
    """OAuth2 자격증명 공급자 정보 조회"""

def update_oauth2_credential_provider(self,
                                    provider_id: str,
                                    client_secret: Optional[str] = None,
                                    scopes: Optional[List[str]] = None,
                                    **kwargs) -> Dict[str, Any]:
    """OAuth2 자격증명 공급자 업데이트"""

def delete_oauth2_credential_provider(self, provider_id: str) -> bool:
    """OAuth2 자격증명 공급자 삭제"""

def list_oauth2_credential_providers(self,
                                   max_results: int = 10,
                                   next_token: Optional[str] = None) -> Dict[str, Any]:
    """OAuth2 자격증명 공급자 목록 조회"""
```

#### API Key 자격증명 공급자 관리
```python
def create_api_key_credential_provider(self,
                                     provider_name: str,
                                     api_key_config: Dict[str, Any],
                                     description: Optional[str] = None) -> Dict[str, Any]:
    """
    API Key 자격증명 공급자 생성
    
    Args:
        provider_name: 공급자 이름
        api_key_config: API Key 설정
            {
                "header_name": str,          # 헤더 이름 (예: "X-API-Key")
                "prefix": str,               # 키 접두사 (예: "Bearer ")
                "encoding": str,             # 인코딩 방식 ("base64", "plain")
                "validation_url": str,       # 키 검증 URL (선택적)
                "scopes": [str]             # 지원 스코프 (선택적)
            }
        description: 공급자 설명
    
    Returns:
        생성된 API Key 자격증명 공급자 정보
    
    Example:
        client.create_api_key_credential_provider(
            provider_name="external-api-keys",
            api_key_config={
                "header_name": "X-API-Key",
                "prefix": "",
                "encoding": "plain",
                "validation_url": "https://api.example.com/validate"
            }
        )
    """

def get_api_key_credential_provider(self, provider_id: str) -> Dict[str, Any]:
    """API Key 자격증명 공급자 조회"""

def delete_api_key_credential_provider(self, provider_id: str) -> bool:
    """API Key 자격증명 공급자 삭제"""

def list_api_key_credential_providers(self,
                                    max_results: int = 10,
                                    next_token: Optional[str] = None) -> Dict[str, Any]:
    """API Key 자격증명 공급자 목록 조회"""
```

#### 워크로드 접근 토큰 관리
```python
def get_workload_access_token(self,
                            workload_name: str,
                            provider_name: str,
                            auth_flow: str = "M2M",
                            additional_context: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """
    워크로드 접근 토큰 발급
    
    Args:
        workload_name: 워크로드 이름
        provider_name: 자격증명 공급자 이름
        auth_flow: 인증 플로우 ("M2M" | "USER_FEDERATION")
        additional_context: 추가 컨텍스트 정보
            {
                "user_id": str,              # 사용자 ID (USER_FEDERATION용)
                "session_id": str,           # 세션 ID
                "requested_scopes": [str],   # 요청 스코프
                "expires_in": int           # 토큰 유효 기간 (초)
            }
    
    Returns:
        {
            "accessToken": str,
            "tokenType": "Bearer",
            "expiresIn": int,           # 만료 시간 (초)
            "scope": str,               # 부여된 스코프
            "issuedAt": datetime,
            "expiresAt": datetime,
            "refreshToken": str,        # (선택적) 갱신 토큰
            "additionalProperties": {}  # 공급자별 추가 속성
        }
    
    토큰 생명주기:
    1. 발급 요청
    2. 자격증명 공급자 검증
    3. 토큰 생성 및 서명
    4. 만료 시간 설정
    5. 토큰 반환
    
    Example:
        # M2M 토큰 발급
        token = client.get_workload_access_token(
            workload_name="my-agent",
            provider_name="slack-oauth",
            auth_flow="M2M"
        )
        
        # 사용자 위임 토큰 발급
        user_token = client.get_workload_access_token(
            workload_name="my-agent",
            provider_name="google-oauth",
            auth_flow="USER_FEDERATION",
            additional_context={
                "user_id": "user123",
                "requested_scopes": ["calendar.readonly"]
            }
        )
    """

def refresh_workload_access_token(self,
                                refresh_token: str,
                                provider_name: str) -> Dict[str, Any]:
    """
    워크로드 접근 토큰 갱신
    
    Args:
        refresh_token: 갱신 토큰
        provider_name: 자격증명 공급자 이름
    
    Returns:
        갱신된 토큰 정보 (get_workload_access_token과 동일 구조)
    """

def revoke_workload_access_token(self,
                               token: str,
                               provider_name: str) -> bool:
    """
    워크로드 접근 토큰 폐기
    
    Args:
        token: 폐기할 토큰 (access_token 또는 refresh_token)
        provider_name: 자격증명 공급자 이름
    
    Returns:
        폐기 성공 여부
    """
```

### 5.3 인증 데코레이터 시스템

#### @requires_access_token 데코레이터
```python
def requires_access_token(workload_name: str,
                         provider_name: str,
                         auth_flow: str = "M2M",
                         scopes: Optional[List[str]] = None,
                         cache_duration: int = 3600,
                         auto_refresh: bool = True) -> Callable:
    """
    접근 토큰 자동 관리 데코레이터
    
    Args:
        workload_name: 워크로드 이름
        provider_name: 자격증명 공급자 이름
        auth_flow: 인증 플로우
        scopes: 필요한 스코프 목록
        cache_duration: 토큰 캐시 유지 시간 (초)
        auto_refresh: 토큰 자동 갱신 여부
    
    기능:
    1. 토큰 자동 발급 및 캐싱
    2. 만료 전 자동 갱신
    3. 컨텍스트에 토큰 주입
    4. 에러 시 재시도 로직
    
    Example:
        @requires_access_token(
            workload_name="slack-bot",
            provider_name="slack-oauth",
            scopes=["chat:write"]
        )
        def send_message(payload, context):
            token = context.workload_access_token
            # Slack API 호출에 토큰 사용
            return call_slack_api(token, payload)
    """

def requires_api_key(workload_name: str,
                    provider_name: str,
                    key_name: Optional[str] = None,
                    cache_duration: int = 3600) -> Callable:
    """
    API 키 자동 관리 데코레이터
    
    Args:
        workload_name: 워크로드 이름
        provider_name: API 키 공급자 이름
        key_name: 특정 키 이름 (선택적)
        cache_duration: 키 캐시 유지 시간
    
    Example:
        @requires_api_key(
            workload_name="weather-agent",
            provider_name="weather-api-keys"
        )
        def get_weather(payload, context):
            api_key = context.api_key
            return call_weather_api(api_key, payload)
    """
```

## 6. Tools 모듈 완전 명세

### 6.1 모듈 구조
```
bedrock_agentcore.tools/
├── __init__.py                    # 모듈 진입점
├── code_interpreter_client.py     # Code Interpreter 클라이언트
├── browser_client.py             # Browser Tool 클라이언트
└── utils/
    ├── __init__.py
    └── session_manager.py        # 세션 관리 유틸리티
```

### 6.2 CodeInterpreter 클래스 상세 명세

#### 클래스 정의 및 초기화
```python
class CodeInterpreter:
    """
    AWS Code Interpreter 샌드박스 서비스 클라이언트
    
    이 클래스는 안전한 코드 실행 환경을 제공합니다:
    1. 격리된 Python 실행 환경
    2. 세션 기반 상태 관리
    3. 파일 업로드/다운로드
    4. 실행 시간 및 리소스 제한
    5. 보안 샌드박스 격리
    
    지원 언어:
    - Python 3.10+ (주요 과학 계산 라이브러리 포함)
    - 향후 확장: R, Julia, Scala 등
    """
    
    def __init__(self,
                 region: str = "us-west-2",
                 timeout: int = 300,
                 max_output_size: int = 1024*1024):  # 1MB
        """
        CodeInterpreter 클라이언트 초기화
        
        Args:
            region: AWS 리전명
            timeout: 기본 실행 타임아웃 (초)
            max_output_size: 최대 출력 크기 (바이트)
        """
```

#### 세션 관리 메서드
```python
def start(self) -> str:
    """
    새 코드 인터프리터 세션 시작
    
    Returns:
        세션 ID
    
    세션 특징:
    - 격리된 파일 시스템 (/tmp/session_{id})
    - 독립적인 Python 인터프리터 인스턴스
    - 메모리 및 CPU 리소스 제한
    - 네트워크 접근 제한 (허용된 도메인만)
    
    Raises:
        ServiceException: 세션 생성 실패
        ResourceLimitExceededException: 세션 할당량 초과
    """

def stop(self) -> None:
    """
    세션 중지 및 리소스 정리
    
    정리 작업:
    1. 실행 중인 프로세스 종료
    2. 임시 파일 삭제
    3. 메모리 정리
    4. 네트워크 연결 해제
    """

def restart(self) -> str:
    """
    세션 재시작 (상태 초기화)
    
    Returns:
        새 세션 ID
    
    사용 사례:
    - 메모리 누수 방지
    - 상태 충돌 해결
    - 긴 실행 후 초기화
    """
```

#### 코드 실행 메서드
```python
def invoke(self, 
          method: str,
          parameters: Dict[str, Any]) -> Dict[str, Any]:
    """
    코드 인터프리터 메서드 호출
    
    Args:
        method: 실행할 메서드명
            - "executeCode": Python 코드 실행
            - "uploadFile": 파일 업로드
            - "downloadFile": 파일 다운로드
            - "getWorkingDirectory": 작업 디렉토리 조회
            - "listFiles": 파일 목록 조회
            - "installPackage": 패키지 설치 (제한적)
        parameters: 메서드별 매개변수
    
    Returns:
        메서드별 실행 결과
    
    Raises:
        ValidationException: 잘못된 메서드 또는 매개변수
        ExecutionException: 코드 실행 오류
        TimeoutException: 실행 시간 초과
        SecurityException: 보안 정책 위반
    """

def execute_code(self,
                code: str,
                timeout: Optional[int] = None,
                capture_output: bool = True) -> Dict[str, Any]:
    """
    Python 코드 실행 (편의 메서드)
    
    Args:
        code: 실행할 Python 코드
        timeout: 실행 타임아웃 (초)
        capture_output: 출력 캡처 여부
    
    Returns:
        {
            "success": bool,
            "output": str,              # 표준 출력
            "error": str,               # 오류 메시지
            "executionTime": float,     # 실행 시간 (초)
            "memoryUsage": int,         # 메모리 사용량 (바이트)
            "filesCreated": [str],      # 생성된 파일 목록
            "packagesImported": [str]   # 가져온 패키지 목록
        }
    
    Example:
        result = interpreter.execute_code('''
        import pandas as pd
        import numpy as np
        
        data = pd.DataFrame({
            'x': np.random.randn(100),
            'y': np.random.randn(100)
        })
        
        correlation = data.corr()
        print(f"Correlation: {correlation.iloc[0,1]:.3f}")
        ''')
        
        if result["success"]:
            print("Output:", result["output"])
        else:
            print("Error:", result["error"])
    """
```

#### 파일 관리 메서드
```python
def upload_file(self,
               file_path: str,
               content: Union[str, bytes],
               content_type: str = "text/plain") -> Dict[str, Any]:
    """
    세션에 파일 업로드
    
    Args:
        file_path: 세션 내 파일 경로
        content: 파일 내용
        content_type: MIME 타입
    
    Returns:
        {
            "filePath": str,
            "fileSize": int,
            "uploaded": bool
        }
    """

def download_file(self, file_path: str) -> Dict[str, Any]:
    """
    세션에서 파일 다운로드
    
    Args:
        file_path: 다운로드할 파일 경로
    
    Returns:
        {
            "content": str or bytes,
            "contentType": str,
            "fileSize": int
        }
    """

def list_files(self, directory: str = "/") -> List[Dict[str, Any]]:
    """
    디렉토리 파일 목록 조회
    
    Returns:
        [
            {
                "name": str,
                "path": str,
                "size": int,
                "type": "file" | "directory",
                "lastModified": datetime
            }
        ]
    """
```

### 6.3 BrowserClient 클래스 상세 명세

#### 클래스 정의 및 초기화
```python
class BrowserClient:
    """
    AWS Browser 샌드박스 서비스 클라이언트
    
    이 클래스는 완전 관리형 브라우저 자동화 환경을 제공합니다:
    1. 격리된 브라우저 환경 (Chromium 기반)
    2. WebSocket 기반 실시간 제어
    3. 스크린샷 및 DOM 분석
    4. 보안 샌드박스 격리
    5. 낮은 지연시간의 브라우저 자동화
    
    주요 용도:
    - 웹 스크래핑 및 데이터 추출
    - 폼 자동 완성 및 제출
    - 웹 애플리케이션 테스팅
    - 스크린샷 및 PDF 생성
    """
    
    def __init__(self,
                 region: str = "us-west-2", 
                 viewport_width: int = 1280,
                 viewport_height: int = 720,
                 timeout: int = 30):
        """
        BrowserClient 초기화
        
        Args:
            region: AWS 리전명
            viewport_width: 브라우저 뷰포트 너비
            viewport_height: 브라우저 뷰포트 높이
            timeout: 기본 작업 타임아웃 (초)
        """
```

#### 세션 관리 메서드
```python
def start_browser_session(self) -> str:
    """
    새 브라우저 세션 시작
    
    Returns:
        WebSocket 연결 URL
    
    세션 특징:
    - 격리된 브라우저 인스턴스
    - 사용자 정의 뷰포트 크기
    - 쿠키 및 로컬 스토리지 격리
    - 네트워크 요청 모니터링
    
    Raises:
        ServiceException: 세션 생성 실패
        ResourceLimitExceededException: 브라우저 할당량 초과
    """

def stop_browser_session(self) -> None:
    """브라우저 세션 중지 및 정리"""

def get_websocket_headers(self) -> Dict[str, str]:
    """
    WebSocket 연결용 인증 헤더 생성
    
    Returns:
        WebSocket 연결 시 사용할 헤더 딕셔너리
        
    Example:
        headers = client.get_websocket_headers()
        async with websockets.connect(websocket_url, extra_headers=headers) as ws:
            # 브라우저 제어 명령 전송
            await ws.send(json.dumps({
                "method": "Page.navigate",
                "params": {"url": "https://example.com"}
            }))
    """
```

#### 브라우저 제어 메서드 (WebSocket 기반)
```python
# 주요 WebSocket 명령어들 (Chrome DevTools Protocol 기반)

# 페이지 탐색
{
    "method": "Page.navigate",
    "params": {"url": "https://example.com"}
}

# 요소 클릭
{
    "method": "DOM.getDocument",
    "params": {}
}
{
    "method": "DOM.querySelector", 
    "params": {"nodeId": 1, "selector": "#submit-button"}
}
{
    "method": "Input.dispatchMouseEvent",
    "params": {
        "type": "click",
        "x": 100,
        "y": 200,
        "button": "left"
    }
}

# 텍스트 입력
{
    "method": "Input.insertText",
    "params": {"text": "Hello World"}
}

# 스크린샷 캡처
{
    "method": "Page.captureScreenshot",
    "params": {
        "format": "png",
        "quality": 90,
        "clip": {
            "x": 0,
            "y": 0, 
            "width": 800,
            "height": 600,
            "scale": 1
        }
    }
}

# JavaScript 실행
{
    "method": "Runtime.evaluate",
    "params": {
        "expression": "document.title",
        "returnByValue": true
    }
}

# 네트워크 모니터링 활성화
{
    "method": "Network.enable",
    "params": {}
}

# 쿠키 설정
{
    "method": "Network.setCookie",
    "params": {
        "name": "session_id",
        "value": "abc123",
        "domain": "example.com"
    }
}
```

### 6.4 통합 유틸리티

#### code_session 컨텍스트 매니저
```python
@contextmanager
async def code_session(region: str = "us-west-2",
                      timeout: int = 300,
                      auto_cleanup: bool = True):
    """
    코드 인터프리터 세션 컨텍스트 매니저
    
    Args:
        region: AWS 리전
        timeout: 세션 타임아웃
        auto_cleanup: 자동 정리 여부
    
    Example:
        async with code_session() as interpreter:
            result = interpreter.execute_code("print('Hello World')")
            print(result["output"])
    """

@contextmanager 
async def browser_session(region: str = "us-west-2",
                         viewport_width: int = 1280,
                         viewport_height: int = 720,
                         auto_cleanup: bool = True):
    """
    브라우저 세션 컨텍스트 매니저
    
    Example:
        async with browser_session() as (client, websocket_url):
            headers = client.get_websocket_headers()
            async with websockets.connect(websocket_url, extra_headers=headers) as ws:
                # 브라우저 자동화 로직
                pass
    """
```

---

*Part 3 완료. 다음 Part 4에서는 통합 및 확장 기능을 다룹니다.*
