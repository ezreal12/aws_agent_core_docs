# Amazon Bedrock AgentCore 프로젝트 사용 방법 가이드 - Part 4: 프레임워크 통합 및 프로덕션 배포

## 목차
- Part 1: 설치 및 초기 설정
- Part 2: 기본 에이전트 구현 및 배포
- Part 3: 고급 기능 활용 (Memory, Tools, Gateway)
- Part 4: 프레임워크 통합 및 프로덕션 배포 (현재 문서)
- Part 5: 모니터링, 디버깅 및 최적화

---

## 8. 프레임워크 통합

### 8.1 Strands Agents 통합

#### Strands 기반 에이전트 구현
```python
# src/my_agent/strands_integration.py
from bedrock_agentcore import BedrockAgentCoreApp
from strands import Agent, Task
from strands.agents import BedrockAgent

app = BedrockAgentCoreApp()

class StrandsIntegratedAgent:
    """Strands Agents 프레임워크 통합 에이전트"""
    
    def __init__(self):
        # Strands Agent 초기화
        self.strands_agent = BedrockAgent(
            model="anthropic.claude-3-5-sonnet-20241022-v2:0",
            region_name="us-west-2",
            role="You are a helpful AI assistant integrated with AgentCore"
        )
        
        # 작업 정의
        self.tasks = {
            "analysis": Task(
                description="Analyze and summarize user input",
                agent=self.strands_agent
            ),
            "research": Task(
                description="Research topics and provide detailed information",
                agent=self.strands_agent
            )
        }
    
    async def process_with_strands(self, message: str, task_type: str = "analysis"):
        """Strands를 통한 메시지 처리"""
        
        if task_type not in self.tasks:
            task_type = "analysis"
        
        task = self.tasks[task_type]
        
        # Strands 작업 실행
        result = await task.execute(input_data={"message": message})
        
        return {
            "strands_result": result,
            "task_type": task_type,
            "agent_used": "BedrockAgent"
        }

strands_agent = StrandsIntegratedAgent()

@app.entrypoint
async def strands_integrated_agent(payload):
    """
    Strands Agents 통합 에이전트
    
    특징:
    - Strands 프레임워크 활용
    - 작업 기반 처리
    - Bedrock 모델 통합
    """
    
    user_message = payload.get("message", "")
    task_type = payload.get("task_type", "analysis")
    
    # Strands를 통한 처리
    strands_result = await strands_agent.process_with_strands(user_message, task_type)
    
    return {
        "response": strands_result["strands_result"],
        "framework": "strands_agents",
        "processing_details": {
            "task_type": strands_result["task_type"],
            "agent_used": strands_result["agent_used"]
        }
    }

if __name__ == "__main__":
    strands_integrated_agent.serve(host="0.0.0.0", port=8080)
```

### 8.2 LangChain 통합

#### LangChain 기반 에이전트
```python
# src/my_agent/langchain_integration.py
from bedrock_agentcore import BedrockAgentCoreApp
from langchain.agents import create_react_agent, AgentExecutor
from langchain.tools import Tool
from langchain_aws import ChatBedrock
from langchain.memory import ConversationBufferWindowMemory
from langchain.prompts import PromptTemplate

app = BedrockAgentCoreApp()

class LangChainAgent:
    """LangChain 프레임워크 통합 에이전트"""
    
    def __init__(self):
        # Bedrock LLM 초기화
        self.llm = ChatBedrock(
            model_id="anthropic.claude-3-5-sonnet-20241022-v2:0",
            region_name="us-west-2",
            model_kwargs={
                "temperature": 0.7,
                "max_tokens": 1000
            }
        )
        
        # 메모리 설정
        self.memory = ConversationBufferWindowMemory(
            k=10,  # 최근 10개 대화 유지
            memory_key="chat_history",
            return_messages=True
        )
        
        # 도구 정의
        self.tools = [
            Tool(
                name="Calculator",
                description="Useful for mathematical calculations",
                func=self._calculate
            ),
            Tool(
                name="TextAnalyzer", 
                description="Analyze text content and extract insights",
                func=self._analyze_text
            )
        ]
        
        # Agent 생성
        self.agent = create_react_agent(
            llm=self.llm,
            tools=self.tools,
            prompt=self._get_agent_prompt()
        )
        
        # AgentExecutor 설정
        self.agent_executor = AgentExecutor(
            agent=self.agent,
            tools=self.tools,
            memory=self.memory,
            verbose=True,
            handle_parsing_errors=True
        )
    
    def _calculate(self, expression: str) -> str:
        """간단한 계산기 도구"""
        try:
            # 안전한 수식 계산
            import ast
            import operator
            
            operators = {
                ast.Add: operator.add,
                ast.Sub: operator.sub, 
                ast.Mult: operator.mul,
                ast.Div: operator.truediv,
                ast.Pow: operator.pow
            }
            
            def eval_expr(expr):
                return eval_node(ast.parse(expr, mode='eval').body)
            
            def eval_node(node):
                if isinstance(node, ast.Num):
                    return node.n
                elif isinstance(node, ast.BinOp):
                    return operators[type(node.op)](eval_node(node.left), eval_node(node.right))
                else:
                    raise TypeError(f"Unsupported operation: {type(node)}")
            
            result = eval_expr(expression)
            return f"Result: {result}"
            
        except Exception as e:
            return f"Calculation error: {str(e)}"
    
    def _analyze_text(self, text: str) -> str:
        """텍스트 분석 도구"""
        word_count = len(text.split())
        char_count = len(text)
        
        return f"Text Analysis: {word_count} words, {char_count} characters"
    
    def _get_agent_prompt(self) -> PromptTemplate:
        """Agent 프롬프트 템플릿"""
        template = """
        You are a helpful AI assistant powered by LangChain and AgentCore.
        
        You have access to the following tools:
        {tools}
        
        Use the following format:
        
        Question: the input question you must answer
        Thought: you should always think about what to do
        Action: the action to take, should be one of [{tool_names}]
        Action Input: the input to the action
        Observation: the result of the action
        ... (this Thought/Action/Action Input/Observation can repeat N times)
        Thought: I now know the final answer
        Final Answer: the final answer to the original input question
        
        Previous conversation:
        {chat_history}
        
        Question: {input}
        Thought: {agent_scratchpad}
        """
        
        return PromptTemplate(
            template=template,
            input_variables=["input", "chat_history", "agent_scratchpad"],
            partial_variables={
                "tools": "\n".join([f"{tool.name}: {tool.description}" for tool in self.tools]),
                "tool_names": ", ".join([tool.name for tool in self.tools])
            }
        )
    
    async def process_message(self, message: str) -> dict:
        """LangChain을 통한 메시지 처리"""
        try:
            result = await self.agent_executor.ainvoke({"input": message})
            
            return {
                "success": True,
                "response": result["output"],
                "steps": result.get("intermediate_steps", [])
            }
            
        except Exception as e:
            return {
                "success": False,
                "response": f"Error processing message: {str(e)}",
                "steps": []
            }

langchain_agent = LangChainAgent()

@app.entrypoint
async def langchain_integrated_agent(payload):
    """
    LangChain 통합 에이전트
    
    특징:
    - ReAct 에이전트 패턴
    - 도구 체인 활용
    - 대화 메모리 관리
    """
    
    user_message = payload.get("message", "")
    
    # LangChain을 통한 처리
    result = await langchain_agent.process_message(user_message)
    
    return {
        "response": result["response"],
        "framework": "langchain",
        "processing_success": result["success"],
        "agent_steps": len(result["steps"]),
        "tools_used": [step[0].tool for step in result["steps"] if hasattr(step[0], 'tool')]
    }

if __name__ == "__main__":
    langchain_integrated_agent.serve(host="0.0.0.0", port=8080)
```

### 8.3 CrewAI 멀티 에이전트

#### CrewAI 기반 멀티 에이전트 시스템
```python
# src/my_agent/crewai_integration.py
from bedrock_agentcore import BedrockAgentCoreApp
from crewai import Agent, Task, Crew
from crewai.tools import tool

app = BedrockAgentCoreApp()

class CrewAIMultiAgent:
    """CrewAI 멀티 에이전트 시스템"""
    
    def __init__(self):
        # 전문가 에이전트들 정의
        self.researcher = Agent(
            role="Research Specialist",
            goal="Gather and analyze information on given topics",
            backstory="You are an expert researcher with deep knowledge across various domains",
            tools=[self.research_tool]
        )
        
        self.analyst = Agent(
            role="Data Analyst", 
            goal="Analyze data and provide insights",
            backstory="You are a skilled analyst who can interpret complex information",
            tools=[self.analysis_tool]
        )
        
        self.writer = Agent(
            role="Content Writer",
            goal="Create clear, engaging content based on research and analysis",
            backstory="You are a professional writer who excels at communicating complex ideas"
        )
        
    @tool
    def research_tool(self, query: str) -> str:
        """연구 도구"""
        return f"Research findings for '{query}': [Simulated research data and insights]"
    
    @tool 
    def analysis_tool(self, data: str) -> str:
        """분석 도구"""
        return f"Analysis of '{data}': [Simulated analytical insights and patterns]"
    
    async def execute_crew_tasks(self, topic: str) -> dict:
        """Crew 작업 실행"""
        
        # 작업 정의
        research_task = Task(
            description=f"Research comprehensive information about {topic}",
            agent=self.researcher,
            expected_output="Detailed research report"
        )
        
        analysis_task = Task(
            description=f"Analyze the research findings about {topic}",
            agent=self.analyst,
            expected_output="Analytical insights and recommendations"
        )
        
        writing_task = Task(
            description=f"Create a comprehensive report about {topic}",
            agent=self.writer,
            expected_output="Well-structured final report"
        )
        
        # Crew 생성 및 실행
        crew = Crew(
            agents=[self.researcher, self.analyst, self.writer],
            tasks=[research_task, analysis_task, writing_task],
            verbose=True
        )
        
        try:
            result = crew.kickoff()
            
            return {
                "success": True,
                "final_output": result,
                "agents_involved": ["researcher", "analyst", "writer"],
                "tasks_completed": 3
            }
            
        except Exception as e:
            return {
                "success": False,
                "error": str(e),
                "agents_involved": [],
                "tasks_completed": 0
            }

crewai_system = CrewAIMultiAgent()

@app.entrypoint
async def crewai_integrated_agent(payload):
    """
    CrewAI 멀티 에이전트 시스템
    
    특징:
    - 전문가 에이전트 협업
    - 순차적 작업 처리
    - 역할 기반 분업
    """
    
    user_message = payload.get("message", "")
    topic = payload.get("topic", user_message)
    
    # CrewAI를 통한 처리
    crew_result = await crewai_system.execute_crew_tasks(topic)
    
    if crew_result["success"]:
        response = f"Our expert team has analyzed '{topic}':\n\n{crew_result['final_output']}"
    else:
        response = f"Sorry, our team encountered an issue while analyzing '{topic}': {crew_result['error']}"
    
    return {
        "response": response,
        "framework": "crewai",
        "team_collaboration": {
            "success": crew_result["success"],
            "agents_involved": crew_result["agents_involved"],
            "tasks_completed": crew_result["tasks_completed"]
        }
    }

if __name__ == "__main__":
    crewai_integrated_agent.serve(host="0.0.0.0", port=8080)
```

## 9. 프로덕션 배포

### 9.1 AgentCore Runtime 배포

#### Runtime 배포 스크립트
```python
# scripts/deploy_to_runtime.py
#!/usr/bin/env python3
import boto3
import json
import time
from datetime import datetime

class AgentCoreRuntimeDeployer:
    """AgentCore Runtime 배포 관리자"""
    
    def __init__(self, region: str = "us-west-2"):
        self.region = region
        self.client = boto3.client('bedrock-agentcore-control', region_name=region)
        self.ecr_client = boto3.client('ecr', region_name=region)
    
    def deploy_agent_runtime(self, 
                           runtime_name: str,
                           container_image_uri: str,
                           execution_role_arn: str,
                           environment_variables: dict = None):
        """Agent Runtime 배포"""
        
        try:
            print(f"Deploying Agent Runtime: {runtime_name}")
            
            response = self.client.create_agent_runtime(
                agentRuntimeName=runtime_name,
                containerImageUri=container_image_uri,
                executionRoleArn=execution_role_arn,
                environmentVariables=environment_variables or {}
            )
            
            runtime_arn = response["agentRuntimeArn"]
            runtime_id = response["agentRuntimeId"]
            
            print(f"Runtime deployed successfully!")
            print(f"Runtime ARN: {runtime_arn}")
            print(f"Runtime ID: {runtime_id}")
            
            # 활성 상태 대기
            self._wait_for_runtime_active(runtime_id)
            
            return {
                "success": True,
                "runtime_arn": runtime_arn,
                "runtime_id": runtime_id
            }
            
        except Exception as e:
            print(f"Deployment failed: {e}")
            return {
                "success": False,
                "error": str(e)
            }
    
    def _wait_for_runtime_active(self, runtime_id: str, max_wait: int = 600):
        """Runtime 활성화 대기"""
        
        start_time = time.time()
        
        while time.time() - start_time < max_wait:
            try:
                response = self.client.get_agent_runtime(agentRuntimeId=runtime_id)
                status = response["agentRuntime"]["status"]
                
                print(f"Runtime status: {status}")
                
                if status == "ACTIVE":
                    print("Runtime is now ACTIVE!")
                    return True
                elif status == "FAILED":
                    raise Exception("Runtime deployment failed")
                
                time.sleep(10)
                
            except Exception as e:
                print(f"Error checking runtime status: {e}")
                break
        
        raise Exception(f"Runtime did not become active within {max_wait} seconds")

def main():
    import argparse
    
    parser = argparse.ArgumentParser(description="Deploy to AgentCore Runtime")
    parser.add_argument("--name", required=True, help="Runtime name")
    parser.add_argument("--image", required=True, help="Container image URI")
    parser.add_argument("--role", required=True, help="Execution role ARN")
    parser.add_argument("--env", help="Environment variables (JSON)")
    
    args = parser.parse_args()
    
    # 환경 변수 파싱
    env_vars = {}
    if args.env:
        env_vars = json.loads(args.env)
    
    # 배포 실행
    deployer = AgentCoreRuntimeDeployer()
    result = deployer.deploy_agent_runtime(
        runtime_name=args.name,
        container_image_uri=args.image,
        execution_role_arn=args.role,
        environment_variables=env_vars
    )
    
    if result["success"]:
        print("\n✅ Deployment completed successfully!")
        print(f"Runtime ARN: {result['runtime_arn']}")
    else:
        print(f"\n❌ Deployment failed: {result['error']}")
        exit(1)

if __name__ == "__main__":
    main()
```

### 9.2 배포 자동화 스크립트

#### 통합 배포 스크립트
```bash
#!/bin/bash
# scripts/full_deployment.sh

set -e

# 환경 변수 설정
PROJECT_NAME="my-agentcore-project"
AWS_REGION="us-west-2"
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_REPOSITORY="${PROJECT_NAME}"
IMAGE_TAG="latest"

echo "🚀 Starting full AgentCore deployment..."
echo "Project: $PROJECT_NAME"
echo "Region: $AWS_REGION" 
echo "Account: $AWS_ACCOUNT_ID"

# 1. ECR 레지스트리 생성 (존재하지 않는 경우)
echo "📦 Setting up ECR repository..."
aws ecr describe-repositories --repository-names $ECR_REPOSITORY --region $AWS_REGION > /dev/null 2>&1 || \
aws ecr create-repository --repository-name $ECR_REPOSITORY --region $AWS_REGION

# 2. Docker 이미지 빌드
echo "🏗️  Building Docker image..."
docker build -t $PROJECT_NAME:$IMAGE_TAG .

# 3. ECR 로그인 및 이미지 푸시
echo "🔐 Logging into ECR..."
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

echo "📤 Pushing image to ECR..."
docker tag $PROJECT_NAME:$IMAGE_TAG $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG

# 4. IAM 역할 생성 (존재하지 않는 경우)
echo "🔑 Setting up IAM role..."
ROLE_NAME="${PROJECT_NAME}-execution-role"
ROLE_ARN="arn:aws:iam::$AWS_ACCOUNT_ID:role/$ROLE_NAME"

aws iam get-role --role-name $ROLE_NAME > /dev/null 2>&1 || {
    echo "Creating IAM role..."
    
    # 신뢰 관계 정책
    cat > trust-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "bedrock-agentcore.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
EOF
    
    aws iam create-role --role-name $ROLE_NAME --assume-role-policy-document file://trust-policy.json
    aws iam attach-role-policy --role-name $ROLE_NAME --policy-arn arn:aws:iam::aws:policy/service-role/AmazonBedrockAgentCoreExecutionRolePolicy
    
    rm trust-policy.json
    
    # 역할 생성 후 전파 대기
    echo "Waiting for role propagation..."
    sleep 30
}

# 5. AgentCore Runtime 배포
echo "🎯 Deploying to AgentCore Runtime..."
IMAGE_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPOSITORY:$IMAGE_TAG"
RUNTIME_NAME="${PROJECT_NAME}-runtime-$(date +%Y%m%d-%H%M%S)"

python scripts/deploy_to_runtime.py \
    --name "$RUNTIME_NAME" \
    --image "$IMAGE_URI" \
    --role "$ROLE_ARN" \
    --env '{"AWS_REGION":"'$AWS_REGION'","ENVIRONMENT":"production"}'

echo "✅ Deployment completed successfully!"
echo "Runtime Name: $RUNTIME_NAME"
echo "Image URI: $IMAGE_URI"
echo "Role ARN: $ROLE_ARN"
```

### 9.3 프로덕션 환경 설정

#### 환경별 구성 파일
```yaml
# config/production.yml
environment: production
service_name: my-agentcore-agent

runtime:
  memory_mb: 2048
  timeout_seconds: 300
  concurrent_executions: 100

logging:
  level: INFO
  structured: true
  destination: cloudwatch

monitoring:
  enable_xray: true
  enable_metrics: true
  metrics_namespace: "AgentCore/Production"

security:
  enable_vpc: true
  vpc_config:
    subnet_ids:
      - subnet-1a2b3c4d
      - subnet-5e6f7g8h
    security_group_ids:
      - sg-abcd1234

auto_scaling:
  min_capacity: 2
  max_capacity: 50
  target_utilization: 70
  scale_out_cooldown: 300
  scale_in_cooldown: 900
```

---

*Part 4 완료. 다음 Part 5에서는 모니터링, 디버깅 및 최적화를 다룹니다.*
