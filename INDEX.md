# 문서 인덱스
---

## 개요
이 인덱스는 프로젝트 `docs/` 디렉터리 아래에 있는 모든 문서 파일을 한눈에 파악하고, 각 파일의 목적과 내용을 간략히 설명합니다. 새로 온 사용자가 필요한 문서를 빠르게 찾을 수 있도록 돕습니다.

---

## 디렉터리 구조
```
/docs
├─ aws_guide/
│  ├─ 01_aws_cli_installation_setup_guide.md   # AWS CLI 설치 및 설정 가이드
│  ├─ 02_aws_console_usage_guide.md           # AWS Management Console 사용 방법
│  ├─ 03_aws_sdk_setup_development_guide_part1.md # AWS SDK 개요 및 지원 언어
│  ├─ 03_aws_sdk_setup_development_guide_part2.md # JavaScript/Node.js SDK 설정 가이드
│  └─ 04_aws_services_overview_integration_guide_part1.md # 주요 AWS 서비스 개요 및 통합 패턴
└─ project_analysis/
   ├─ architecture_specification.md            # 전체 아키텍처 명세 요약
   ├─ architecture_specification_part1.md     # 시스템 개요 및 핵심 설계 원칙
   ├─ architecture_specification_part2.md     # Runtime 서비스 상세 분석
   ├─ architecture_specification_part3.md     # Memory 및 Identity 서비스
   ├─ architecture_specification_part4.md     # Tools, Gateway, Observability
   ├─ architecture_specification_part5.md     # 보안 아키텍처 및 성능 최적화
   ├─ business_logic_domain_knowledge.md     # 도메인 비즈니스 로직 지식베이스
   ├─ deployment_operations_guide.md          # 배포 및 운영 가이드
   ├─ development_process_workflow.md         # 개발 프로세스 및 워크플로우
   ├─ module_specification.md                 # 모듈 전체 사양 개요
   ├─ module_specification_part1.md           # Module 1: Core Runtime 사양
   ├─ module_specification_part2.md           # Module 2: Memory 서비스 사양
   ├─ module_specification_part3.md           # Module 3: Identity 서비스 사양
   ├─ module_specification_part4.md           # Module 4: Tooling & Gateway 사양
   ├─ module_specification_part5.md           # Module 5: Security & Observability 사양
   ├─ project_usage_guide.md                  # 프로젝트 사용 가이드 전체
   ├─ project_usage_guide_part1.md            # 시작하기 및 초기 설정
   ├─ project_usage_guide_part2.md            # 고급 사용 패턴
   ├─ project_usage_guide_part3.md            # 외부 서비스 연동
   ├─ project_usage_guide_part4.md            # 모니터링, 로깅, 트러블슈팅
   ├─ project_usage_guide_part5.md            # 베스트 프랙티스 및 비용 최적화
   └─ testing_guide.md                        # 테스트 전략 및 방법론
```
---

## 파일 설명
### `aws_guide/`
- **01_aws_cli_installation_setup_guide.md** – AWS CLI(v2)를 Linux에 설치하고 기본 설정을 하는 단계별 가이드.
- **02_aws_console_usage_guide.md** – AWS Management Console의 주요 기능과 UI 탐색 방법.
- **03_aws_sdk_setup_development_guide_part1.md** – AWS SDK 전반 개요와 지원 언어 목록.
- **03_aws_sdk_setup_development_guide_part2.md** – JavaScript/Node.js 환경에서 SDK를 설치하고 사용하기 위한 상세 절차.
- **04_aws_services_overview_integration_guide_part1.md** – 주요 AWS 서비스(Compute, Storage 등)와 통합 패턴을 소개.

### `project_analysis/`
- **architecture_specification.md** – 전체 아키텍처 명세 요약본.
- **architecture_specification_part1.md** – 시스템 개요와 프레임워크·모델·프로토콜 독립성 등 핵심 설계 원칙.
- **architecture_specification_part2.md** – Runtime 서비스 구조와 동작 방식 상세.
- **architecture_specification_part3.md** – Memory와 Identity 서비스 설계.
- **architecture_specification_part4.md** – Tools, Gateway, Observability 레이어 설명.
- **architecture_specification_part5.md** – 보안 설계와 성능 최적화 방안.
- **business_logic_domain_knowledge.md** – 도메인 별 비즈니스 로직 및 지식 베이스.
- **deployment_operations_guide.md** – 배포 절차와 운영 시 고려사항.
- **development_process_workflow.md** – 개발 흐름, 브랜치 전략, CI/CD 가이드.
- **module_specification.md** – 각 모듈의 전반적인 사양 개요.
- **module_specification_part1.md** – Core Runtime 모듈 상세 사양.
- **module_specification_part2.md** – Memory 서비스 모듈 상세 사양.
- **module_specification_part3.md** – Identity 서비스 모듈 상세 사양.
- **module_specification_part4.md** – Tooling & Gateway 모듈 상세 사양.
- **module_specification_part5.md** – Security & Observability 모듈 상세 사양.
- **project_usage_guide.md** – 프로젝트 전반 사용 방법 요약.
- **project_usage_guide_part1.md** – 초기 설정 및 시작 가이드.
- **project_usage_guide_part2.md** – 고급 기능 및 커스터마이징.
- **project_usage_guide_part3.md** – 외부 API·서비스 연동 방법.
- **project_usage_guide_part4.md** – 모니터링·로깅·문제 해결 팁.
- **project_usage_guide_part5.md** – 베스트 프랙티스, 성능 튜닝, 비용 절감.
- **testing_guide.md** – 테스트 전략(단위, 통합, E2E) 및 실행 방법.

---

## 사용 방법
- 파일 트리에서 파일명을 클릭하면 IDE에서 해당 문서를 바로 열 수 있습니다.
- 각 파일 옆에 있는 한줄 주석을 참고해 목적에 맞는 문서를 선택하세요.
- 상세 내용이 필요하면 아래 “파일 설명” 섹션을 확인하세요.

*새로운 사용자를 위해 자동 생성된 인덱스입니다.*

## Overview
This index provides a quick navigation guide to all documentation files under the `docs/` directory of the project. It lists each sub‑directory, the markdown files it contains, and a short description of the purpose or content of each file.

---

## Directory Structure
```
/docs
├─ aws_guide/
│  ├─ 01_aws_cli_installation_setup_guide.md
│  ├─ 02_aws_console_usage_guide.md
│  ├─ 03_aws_sdk_setup_development_guide_part1.md
│  ├─ 03_aws_sdk_setup_development_guide_part2.md
│  └─ 04_aws_services_overview_integration_guide_part1.md
└─ project_analysis/
   ├─ architecture_specification.md
   ├─ architecture_specification_part1.md
   ├─ architecture_specification_part2.md
   ├─ architecture_specification_part3.md
   ├─ architecture_specification_part4.md
   ├─ architecture_specification_part5.md
   ├─ business_logic_domain_knowledge.md
   ├─ deployment_operations_guide.md
   ├─ development_process_workflow.md
   ├─ module_specification.md
   ├─ module_specification_part1.md
   ├─ module_specification_part2.md
   ├─ module_specification_part3.md
   ├─ module_specification_part4.md
   ├─ module_specification_part5.md
   ├─ project_usage_guide.md
   ├─ project_usage_guide_part1.md
   ├─ project_usage_guide_part2.md
   ├─ project_usage_guide_part3.md
   ├─ project_usage_guide_part4.md
   ├─ project_usage_guide_part5.md
   └─ testing_guide.md
```
---

## File Descriptions

### `aws_guide/`
- **01_aws_cli_installation_setup_guide.md** – Introduction and step‑by‑step instructions for installing and configuring the AWS CLI (v2) on Linux.
- **02_aws_console_usage_guide.md** – Overview of the AWS Management Console, its core features, and how to navigate the web UI.
- **03_aws_sdk_setup_development_guide_part1.md** – General overview of AWS SDKs and supported languages; focuses on Python (Boto3), Java, JavaScript/Node.js, .NET, Go, C++, Ruby.
- **03_aws_sdk_setup_development_guide_part2.md** – Detailed setup guide for JavaScript/Node.js SDK, including system requirements and package manager options.
- **04_aws_services_overview_integration_guide_part1.md** – High‑level catalog of major AWS services (Compute, Storage, Database, Networking, Security, etc.) and integration patterns.

### `project_analysis/`
- **architecture_specification.md** – Consolidated architecture specification for Amazon Bedrock AgentCore, covering system overview and core design principles.
- **architecture_specification_part1.md** – System overview and key design principles (framework independence, model independence, protocol neutrality).
- **architecture_specification_part2.md** – In‑depth analysis of the Runtime service component.
- **architecture_specification_part3.md** – Description of Memory and Identity services (not yet reviewed, but continues the architecture series).
- **architecture_specification_part4.md** – Details on Tools, Gateway, and Observability layers.
- **architecture_specification_part5.md** – Security architecture and performance optimisation considerations.
- **business_logic_domain_knowledge.md** – Domain‑specific business logic explanations and knowledge‑base for the project.
- **deployment_operations_guide.md** – Guidelines for deploying the AgentCore system and operating it in production environments.
- **development_process_workflow.md** – Recommended development workflow, including branching, CI/CD, and code review practices.
- **module_specification.md** – High‑level specification of each software module within the project.
- **module_specification_part1.md** – Specification for Module 1 (core runtime).
- **module_specification_part2.md** – Specification for Module 2 (memory service).
- **module_specification_part3.md** – Specification for Module 3 (identity service).
- **module_specification_part4.md** – Specification for Module 4 (tooling & gateway).
- **module_specification_part5.md** – Specification for Module 5 (security & observability).
- **project_usage_guide.md** – General guide on how to use the AgentCore project, covering setup, configuration, and common tasks.
- **project_usage_guide_part1.md** – Getting‑started instructions and initial configuration.
- **project_usage_guide_part2.md** – Advanced usage patterns and customization.
- **project_usage_guide_part3.md** – Integration with external services and APIs.
- **project_usage_guide_part4.md** – Monitoring, logging, and troubleshooting.
- **project_usage_guide_part5.md** – Best practices, performance tuning, and cost optimisation.
- **testing_guide.md** – Testing strategy for the project, including unit, integration, and end‑to‑end tests.

---

## How to Use This Index
- Click on a file name in the tree above (or in the list) to open it in the IDE.
- The short description helps you decide which document to read for a particular need.
- For deeper details, refer to the corresponding part files (e.g., `architecture_specification_partX.md`).

*Generated automatically to aid navigation for newcomers.*
