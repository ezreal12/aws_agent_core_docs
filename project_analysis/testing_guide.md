# Amazon Bedrock AgentCore 테스트 가이드

## 1. 테스트 개요

Amazon Bedrock AgentCore SDK는 종합적인 테스트 프레임워크를 제공하여 안정적이고 신뢰할 수 있는 에이전트 개발을 지원합니다. 이 가이드는 단위 테스트부터 통합 테스트까지 모든 테스트 계층을 다룹니다.

## 2. 테스트 환경 설정

### 2.1 개발 의존성 설치

```bash
# 기본 테스트 도구 설치
pip install -e ".[dev]"

# 또는 개별 설치
pip install pytest pytest-asyncio pytest-cov moto httpx mypy ruff
```

### 2.2 테스트 구조

```
tests/
├── unit/                    # 단위 테스트
│   ├── runtime/            # 런타임 모듈 테스트
│   ├── memory/             # 메모리 모듈 테스트
│   ├── identity/           # 신원 관리 테스트
│   └── tools/              # 도구 모듈 테스트
├── integration/            # 통합 테스트
│   ├── e2e/               # 엔드투엔드 테스트
│   └── aws/               # AWS 서비스 통합 테스트
└── fixtures/              # 테스트 픽스처
    ├── data/              # 테스트 데이터
    └── mocks/             # 목 객체
```

### 2.3 환경 변수 설정

```bash
# 테스트용 환경 변수
export AWS_PROFILE=test
export AWS_REGION=us-west-2
export PYTHONPATH="${PYTHONPATH}:$(pwd)/src"

# 테스트 격리를 위한 설정
export BEDROCK_AGENTCORE_TEST_MODE=true
export DISABLE_AWS_REQUESTS=true  # 단위 테스트용
```

## 3. 단위 테스트

### 3.1 Runtime 모듈 테스트

#### BedrockAgentCoreApp 테스트
```python
import pytest
from starlette.testclient import TestClient
from bedrock_agentcore.runtime import BedrockAgentCoreApp

class TestBedrockAgentCoreApp:
    def test_app_initialization(self):
        """앱 초기화 테스트"""
        app = BedrockAgentCoreApp()
        routes = app.routes
        route_paths = [route.path for route in routes]
        
        assert "/invocations" in route_paths
        assert "/ping" in route_paths

    def test_entrypoint_decorator(self):
        """@app.entrypoint 데코레이터 테스트"""
        app = BedrockAgentCoreApp()
        
        @app.entrypoint
        def test_handler(payload):
            return {"result": "success"}
        
        assert "main" in app.handlers
        assert app.handlers["main"] == test_handler
        assert hasattr(test_handler, "run")

    def test_ping_endpoint(self):
        """핑 엔드포인트 테스트"""
        app = BedrockAgentCoreApp()
        client = TestClient(app)
        
        response = client.get("/ping")
        
        assert response.status_code == 200
        response_json = response.json()
        assert response_json["status"] in ["Healthy", "HEALTHY"]

    def test_invocation_without_context(self):
        """컨텍스트 없는 호출 테스트"""
        app = BedrockAgentCoreApp()
        
        @app.entrypoint
        def handler(payload):
            return {"data": payload["input"], "processed": True}
        
        client = TestClient(app)
        response = client.post("/invocations", json={"input": "test_data"})
        
        assert response.status_code == 200
        assert response.json() == {"data": "test_data", "processed": True}

    def test_invocation_with_context(self):
        """컨텍스트 포함 호출 테스트"""
        app = BedrockAgentCoreApp()
        
        @app.entrypoint
        def handler(payload, context):
            return {
                "data": payload["input"], 
                "session_id": context.session_id
            }
        
        client = TestClient(app)
        headers = {"X-Amzn-Bedrock-AgentCore-Runtime-Session-Id": "test-session-123"}
        response = client.post("/invocations", json={"input": "test_data"}, headers=headers)
        
        assert response.status_code == 200
        result = response.json()
        assert result["session_id"] == "test-session-123"

    @pytest.mark.asyncio
    async def test_async_task_tracking(self):
        """비동기 작업 추적 테스트"""
        app = BedrockAgentCoreApp()
        
        @app.async_task
        async def test_async_function():
            await asyncio.sleep(0.1)
            return "completed"
        
        # 작업 시작 전 상태 확인
        assert len(app._active_tasks) == 0
        
        # 비동기 작업 실행
        result = await test_async_function()
        
        assert result == "completed"
        assert len(app._active_tasks) == 0  # 완료 후 정리됨
```

#### 컨텍스트 관리 테스트
```python
from bedrock_agentcore.runtime import BedrockAgentCoreContext

def test_context_management():
    """컨텍스트 관리 테스트"""
    # 컨텍스트 설정
    BedrockAgentCoreContext.set_request_context("req-123", "session-456")
    
    # 컨텍스트 검색
    assert BedrockAgentCoreContext.get_request_id() == "req-123"
    assert BedrockAgentCoreContext.get_session_id() == "session-456"
    
    # 워크로드 토큰 설정
    BedrockAgentCoreContext.set_workload_access_token("token-789")
    assert BedrockAgentCoreContext.get_workload_access_token() == "token-789"
```

### 3.2 Memory 모듈 테스트

```python
from unittest.mock import MagicMock, patch
from bedrock_agentcore.memory import MemoryClient

class TestMemoryClient:
    def test_client_initialization(self):
        """클라이언트 초기화 테스트"""
        with patch("boto3.client") as mock_boto_client:
            mock_client_instance = MagicMock()
            mock_client_instance.meta.region_name = "us-west-2"
            mock_boto_client.return_value = mock_client_instance
            
            client = MemoryClient(region_name="us-west-2")
            
            assert client.region_name == "us-west-2"
            assert mock_boto_client.call_count == 2  # control + data plane

    def test_create_memory(self):
        """메모리 생성 테스트"""
        with patch("boto3.client"):
            client = MemoryClient()
            
            # Mock 클라이언트 설정
            mock_gmcp = MagicMock()
            client.gmcp_client = mock_gmcp
            mock_gmcp.create_memory.return_value = {
                "memory": {"memoryId": "test-memory-123", "status": "CREATING"}
            }
            
            # 메모리 생성
            result = client.create_memory(
                name="TestMemory",
                strategies=[{"semantic": {"name": "TestStrategy"}}]
            )
            
            assert result["memoryId"] == "test-memory-123"
            assert mock_gmcp.create_memory.called

    def test_retrieve_memories(self):
        """메모리 검색 테스트"""
        with patch("boto3.client"):
            client = MemoryClient()
            
            # Mock 데이터 플레인 클라이언트
            mock_gmdp = MagicMock()
            client.gmdp_client = mock_gmdp
            mock_gmdp.retrieve_memory_records.return_value = {
                "memoryRecordSummaries": [
                    {"content": {"text": "Test memory"}, "relevanceScore": 0.9}
                ]
            }
            
            # 메모리 검색
            memories = client.retrieve_memories(
                memory_id="mem-123",
                namespace="test/facts",
                query="test query"
            )
            
            assert len(memories) == 1
            assert memories[0]["content"]["text"] == "Test memory"

    def test_create_event(self):
        """이벤트 생성 테스트"""
        with patch("boto3.client"):
            client = MemoryClient()
            
            mock_gmdp = MagicMock()
            client.gmdp_client = mock_gmdp
            mock_gmdp.create_event.return_value = {
                "event": {"eventId": "event-123"}
            }
            
            # 이벤트 생성
            event = client.create_event(
                memory_id="mem-123",
                actor_id="user-456",
                session_id="session-789",
                messages=[("Hello", "USER"), ("Hi there!", "ASSISTANT")]
            )
            
            assert event["eventId"] == "event-123"
            
            # 호출 인수 검증
            call_args = mock_gmdp.create_event.call_args[1]
            assert call_args["memoryId"] == "mem-123"
            assert call_args["actorId"] == "user-456"
            assert call_args["sessionId"] == "session-789"
            assert len(call_args["payload"]) == 2
```

### 3.3 Tools 모듈 테스트

#### Code Interpreter 테스트
```python
from bedrock_agentcore.tools import CodeInterpreter

class TestCodeInterpreter:
    def test_client_initialization(self):
        """클라이언트 초기화 테스트"""
        with patch("boto3.Session"):
            client = CodeInterpreter(region="us-west-2")
            assert client.data_plane_service_name == "bedrock-agentcore"

    def test_session_lifecycle(self):
        """세션 라이프사이클 테스트"""
        with patch("boto3.Session"):
            client = CodeInterpreter(region="us-west-2")
            
            # Mock 클라이언트 설정
            mock_client = MagicMock()
            client.client = mock_client
            mock_client.start_code_interpreter_session.return_value = {
                "codeInterpreterIdentifier": "test-id",
                "sessionId": "session-123"
            }
            
            # 세션 시작
            session_id = client.start()
            assert session_id == "session-123"
            assert client.identifier == "test-id"
            assert client.session_id == "session-123"
            
            # 세션 종료
            client.stop()
            assert client.identifier is None
            assert client.session_id is None

    def test_method_invocation(self):
        """메서드 호출 테스트"""
        with patch("boto3.Session"):
            client = CodeInterpreter(region="us-west-2")
            client.identifier = "test-id"
            client.session_id = "session-123"
            
            mock_client = MagicMock()
            client.client = mock_client
            mock_client.invoke_code_interpreter.return_value = {
                "result": "success"
            }
            
            # 메서드 호출
            result = client.invoke("executeCode", {"code": "print('hello')"})
            
            assert result["result"] == "success"
            mock_client.invoke_code_interpreter.assert_called_once()
```

## 4. 통합 테스트

### 4.1 AWS 서비스 통합 테스트

```python
import pytest
import boto3
from moto import mock_ssm, mock_secretsmanager

@mock_ssm
@mock_secretsmanager  
class TestAWSIntegration:
    def test_real_aws_memory_integration(self):
        """실제 AWS Memory 서비스 통합 테스트"""
        # 실제 AWS 서비스와 통신하는 테스트
        # CI/CD에서만 실행되도록 마킹
        pytest.skip("Requires real AWS credentials")
        
        client = MemoryClient(region_name="us-west-2")
        
        # 테스트용 메모리 생성
        memory = client.create_memory(
            name=f"test-memory-{int(time.time())}",
            strategies=[{
                "semantic": {
                    "name": "TestStrategy",
                    "description": "Test semantic strategy"
                }
            }],
            event_expiry_days=1  # 빠른 정리
        )
        
        assert "memoryId" in memory
        
        # 정리
        try:
            client.delete_memory(memoryId=memory["memoryId"])
        except Exception:
            pass  # 정리 실패는 무시

    def test_mocked_aws_services(self):
        """Moto를 사용한 AWS 서비스 테스트"""
        # SSM Parameter Store 테스트
        ssm = boto3.client("ssm", region_name="us-west-2")
        ssm.put_parameter(
            Name="/agentcore/test/config",
            Value="test-value",
            Type="String"
        )
        
        response = ssm.get_parameter(Name="/agentcore/test/config")
        assert response["Parameter"]["Value"] == "test-value"
```

### 4.2 엔드투엔드 테스트

```python
import requests
import threading
import time

class TestE2E:
    def test_full_agent_workflow(self):
        """전체 에이전트 워크플로 테스트"""
        app = BedrockAgentCoreApp()
        
        @app.entrypoint
        def echo_agent(payload, context):
            return {
                "echo": payload.get("message", ""),
                "session": context.session_id,
                "timestamp": time.time()
            }
        
        # 백그라운드에서 서버 시작
        server_thread = threading.Thread(
            target=lambda: app.run(port=8888, host="127.0.0.1"),
            daemon=True
        )
        server_thread.start()
        time.sleep(2)  # 서버 시작 대기
        
        # HTTP 클라이언트로 테스트
        response = requests.post(
            "http://127.0.0.1:8888/invocations",
            json={"message": "Hello, World!"},
            headers={"X-Amzn-Bedrock-AgentCore-Runtime-Session-Id": "test-session"}
        )
        
        assert response.status_code == 200
        data = response.json()
        assert data["echo"] == "Hello, World!"
        assert data["session"] == "test-session"

    def test_memory_persistence_e2e(self):
        """메모리 지속성 E2E 테스트"""
        # 실제 메모리 서비스를 사용한 지속성 테스트
        # 긴 실행 시간으로 인해 특별히 마킹
        pytest.mark.slow
        
        memory_client = MemoryClient()
        
        # 메모리 생성 및 대기
        memory = memory_client.create_memory_and_wait(
            name="e2e-test-memory",
            strategies=[{"semantic": {"name": "E2EStrategy"}}],
            max_wait=300
        )
        
        # 이벤트 생성
        event = memory_client.create_event(
            memory_id=memory["memoryId"],
            actor_id="e2e-user",
            session_id="e2e-session",
            messages=[("Test message", "USER"), ("Test response", "ASSISTANT")]
        )
        
        # 메모리 검색 (처리 대기 시간 필요)
        time.sleep(30)  # 메모리 전략 처리 대기
        
        memories = memory_client.retrieve_memories(
            memory_id=memory["memoryId"],
            namespace="default",
            query="Test message"
        )
        
        assert len(memories) > 0
        
        # 정리
        memory_client.delete_memory(memoryId=memory["memoryId"])
```

## 5. 성능 테스트

### 5.1 로드 테스트

```python
import concurrent.futures
import time
from statistics import mean, stdev

class TestPerformance:
    def test_concurrent_requests(self):
        """동시 요청 처리 성능 테스트"""
        app = BedrockAgentCoreApp()
        
        @app.entrypoint
        def performance_handler(payload):
            # 시뮬레이션된 처리 시간
            time.sleep(0.1)
            return {"processed": payload.get("id")}
        
        client = TestClient(app)
        
        def make_request(request_id):
            start_time = time.time()
            response = client.post("/invocations", json={"id": request_id})
            end_time = time.time()
            return {
                "status_code": response.status_code,
                "duration": end_time - start_time,
                "request_id": request_id
            }
        
        # 동시성 테스트
        num_requests = 50
        with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
            futures = [
                executor.submit(make_request, i) 
                for i in range(num_requests)
            ]
            results = [future.result() for future in futures]
        
        # 성능 분석
        durations = [r["duration"] for r in results]
        success_count = sum(1 for r in results if r["status_code"] == 200)
        
        assert success_count == num_requests
        assert mean(durations) < 0.5  # 평균 응답시간 500ms 미만
        assert max(durations) < 2.0   # 최대 응답시간 2초 미만

    def test_memory_operation_performance(self):
        """메모리 연산 성능 테스트"""
        with patch("boto3.client"):
            client = MemoryClient()
            
            # Mock 설정으로 지연시간 시뮬레이션
            mock_client = MagicMock()
            client.gmdp_client = mock_client
            
            def mock_retrieve(*args, **kwargs):
                time.sleep(0.05)  # 50ms 지연 시뮬레이션
                return {"memoryRecordSummaries": [{"content": {"text": "test"}}]}
            
            mock_client.retrieve_memory_records.side_effect = mock_retrieve
            
            # 성능 측정
            start_time = time.time()
            for i in range(10):
                client.retrieve_memories(
                    memory_id="test-memory",
                    namespace=f"test/{i}",
                    query=f"query {i}"
                )
            end_time = time.time()
            
            total_duration = end_time - start_time
            avg_duration = total_duration / 10
            
            assert avg_duration < 0.1  # 평균 100ms 미만
```

### 5.2 메모리 사용량 테스트

```python
import psutil
import gc

class TestMemoryUsage:
    def test_memory_leak_detection(self):
        """메모리 누수 감지 테스트"""
        process = psutil.Process()
        initial_memory = process.memory_info().rss
        
        app = BedrockAgentCoreApp()
        
        @app.entrypoint
        def memory_test_handler(payload):
            # 임시 데이터 생성
            data = [i for i in range(1000)]
            return {"count": len(data)}
        
        client = TestClient(app)
        
        # 반복 요청
        for i in range(100):
            response = client.post("/invocations", json={"test": i})
            assert response.status_code == 200
            
            if i % 10 == 0:
                gc.collect()  # 강제 가비지 컬렉션
        
        # 메모리 사용량 확인
        final_memory = process.memory_info().rss
        memory_increase = final_memory - initial_memory
        
        # 10MB 이상 증가하지 않아야 함
        assert memory_increase < 10 * 1024 * 1024
```

## 6. 테스트 자동화

### 6.1 pytest 구성

```ini
# pytest.ini
[tool:pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = 
    --verbose
    --tb=short
    --strict-markers
    --disable-warnings
    --cov=bedrock_agentcore
    --cov-report=html
    --cov-report=term-missing
    --cov-fail-under=90

markers =
    unit: Unit tests
    integration: Integration tests
    e2e: End-to-end tests
    slow: Slow running tests
    aws: Tests requiring AWS credentials
```

### 6.2 테스트 실행 스크립트

```bash
#!/bin/bash
# scripts/run_tests.sh

set -e

echo "Running Amazon Bedrock AgentCore Tests..."

# 단위 테스트
echo "1. Running unit tests..."
pytest tests/unit -m "unit" --cov=bedrock_agentcore --cov-report=html

# 통합 테스트 (선택적)
if [ "$RUN_INTEGRATION_TESTS" = "true" ]; then
    echo "2. Running integration tests..."
    pytest tests/integration -m "integration"
fi

# E2E 테스트 (CI/CD에서만)
if [ "$CI" = "true" ]; then
    echo "3. Running E2E tests..."
    pytest tests/e2e -m "e2e"
fi

# 코드 품질 검사
echo "4. Running code quality checks..."
ruff check src/
mypy src/bedrock_agentcore/

echo "All tests completed successfully!"
```

### 6.3 GitHub Actions 워크플로

```yaml
# .github/workflows/test.yml
name: Test Suite

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Python ${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: ${{ matrix.python-version }}
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -e ".[dev]"
    
    - name: Run unit tests
      run: |
        pytest tests/unit -v --cov=bedrock_agentcore --cov-report=xml
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml
    
    - name: Run integration tests
      if: github.event_name == 'push'
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        RUN_INTEGRATION_TESTS: true
      run: |
        pytest tests/integration -v
```

## 7. 테스트 모범 사례

### 7.1 테스트 구조화
- **AAA 패턴**: Arrange(준비), Act(실행), Assert(검증)
- **명확한 테스트 이름**: 테스트 목적과 예상 결과 명시
- **단일 책임**: 하나의 테스트는 하나의 기능만 검증

### 7.2 Mock 사용 가이드라인
```python
# 좋은 예: 외부 의존성 격리
@patch("boto3.client")
def test_memory_client_creation(mock_boto):
    mock_client = MagicMock()
    mock_boto.return_value = mock_client
    
    client = MemoryClient()
    # 테스트 로직...

# 나쁜 예: 과도한 mocking
@patch("bedrock_agentcore.memory.client.uuid.uuid4")
@patch("bedrock_agentcore.memory.client.time.time")
@patch("boto3.client")
def test_overmocked_function(mock_boto, mock_time, mock_uuid):
    # 너무 많은 내부 구현 세부사항을 mocking
```

### 7.3 테스트 데이터 관리
```python
# fixtures/data.py
TEST_MEMORY_STRATEGIES = [
    {
        "semantic": {
            "name": "TestSemanticStrategy",
            "description": "Test semantic search strategy"
        }
    }
]

TEST_CONVERSATION_MESSAGES = [
    ("What is the weather today?", "USER"),
    ("Today is sunny with 25°C", "ASSISTANT")
]

# 테스트에서 사용
from fixtures.data import TEST_MEMORY_STRATEGIES

def test_create_memory_with_strategies():
    client = MemoryClient()
    result = client.create_memory(
        name="TestMemory",
        strategies=TEST_MEMORY_STRATEGIES
    )
    # 검증 로직...
```

### 7.4 테스트 격리
```python
import pytest

@pytest.fixture(autouse=True)
def reset_context():
    """각 테스트 전후로 컨텍스트 초기화"""
    yield
    # 테스트 후 정리
    BedrockAgentCoreContext._request_id.set(None)
    BedrockAgentCoreContext._session_id.set(None)
    BedrockAgentCoreContext._workload_access_token.set(None)
```

## 8. 디버깅 및 트러블슈팅

### 8.1 테스트 실패 디버깅
```python
# 자세한 로깅 활성화
import logging
logging.basicConfig(level=logging.DEBUG)

# 테스트에서 중단점 사용
import pdb; pdb.set_trace()

# 또는 pytest 디버깅 옵션
pytest --pdb --pdbcls=IPython.terminal.debugger:Pdb
```

### 8.2 일반적인 테스트 문제

#### 비동기 테스트 문제
```python
# 문제: 비동기 함수를 동기적으로 호출
def test_async_function():
    result = async_function()  # 잘못됨
    assert result == "expected"

# 해결: pytest-asyncio 사용
@pytest.mark.asyncio
async def test_async_function():
    result = await async_function()  # 올바름
    assert result == "expected"
```

#### Mock 설정 문제
```python
# 문제: Mock이 예상대로 작동하지 않음
@patch("bedrock_agentcore.memory.MemoryClient")
def test_memory_function(mock_client):
    # Mock이 클래스가 아닌 인스턴스를 대체함
    client = MemoryClient()  # 여전히 실제 클래스 호출

# 해결: 올바른 패치 경로 사용
@patch("my_module.MemoryClient")  # 사용하는 모듈에서 패치
def test_memory_function(mock_client):
    client = MemoryClient()  # 이제 Mock 객체
```

## 9. 성능 및 품질 메트릭

### 9.1 코드 커버리지 목표
- **단위 테스트**: 최소 90% 커버리지
- **통합 테스트**: 주요 워크플로 100% 커버리지
- **E2E 테스트**: 핵심 사용 사례 100% 커버리지

### 9.2 품질 게이트
```bash
# 품질 검사 스크립트
#!/bin/bash

# 코드 커버리지 검사
coverage run -m pytest tests/unit
coverage report --fail-under=90

# 정적 분석
mypy src/bedrock_agentcore/
ruff check src/

# 보안 검사
bandit -r src/

echo "All quality gates passed!"
```

---

*이 테스트 가이드는 Amazon Bedrock AgentCore SDK의 안정적이고 신뢰할 수 있는 개발을 위한 종합적인 테스트 전략을 제공합니다. 프로젝트 요구사항에 맞게 조정하여 사용하세요.*
