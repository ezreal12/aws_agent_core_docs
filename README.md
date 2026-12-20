# aws_agent_core_docs

Amazon Bedrock AgentCore 관련 AWS 가이드와 프로젝트 분석 문서를 모아 둔 문서 전용 저장소입니다.

Last updated: 2026-12-20

## 주요 내용

이 저장소는 코드가 아닌 Markdown 문서와 참고 PDF로 구성되어 있습니다.

- **AWS 기초 가이드 (`aws_guide/`)**
  - AWS CLI v2 설치 및 설정
  - AWS Management Console 사용법
  - AWS SDK 개요와 JavaScript/Node.js SDK 설정
  - 주요 AWS 서비스 개요 및 통합 패턴
- **프로젝트 분석 (`project_analysis/`)**
  - Amazon Bedrock AgentCore 아키텍처 명세 (시스템 개요, Runtime, Memory, Identity, Tools/Gateway/Observability, 보안·성능)
  - 모듈별 상세 사양
  - 프로젝트 사용 가이드 (초기 설정, 고급 사용 패턴, 외부 서비스 연동, 모니터링·트러블슈팅, 베스트 프랙티스·비용 최적화)
  - 배포·운영 가이드, 개발 프로세스·워크플로우, 도메인 지식, 테스트 가이드
- **참고 자료 (루트)**
  - `Amazon Bedrock AgentCore.pdf`, `agentcore_architecture.pdf`
  - 전체 문서 목록과 설명을 정리한 `INDEX.md`

## 사용 방법

이 저장소에는 실행 스크립트나 빌드 설정 파일이 없습니다. 문서는 `INDEX.md`에서 전체 목록과 각 파일의 설명을 확인한 뒤 원하는 Markdown 파일을 읽으면 됩니다.

문서 안에는 AgentCore 프로젝트 설정·배포·테스트를 위한 예시 명령이 포함되어 있으나, 이 저장소 자체에서 실행하는 명령이 아닙니다. 사용 전 해당 문서와 실제 AWS 환경을 확인하세요.

## 저장소 구조

```text
.
├── INDEX.md
├── Amazon Bedrock AgentCore.pdf
├── agentcore_architecture.pdf
├── aws_guide/
│   ├── 01_aws_cli_installation_setup_guide.md
│   ├── 02_aws_console_usage_guide.md
│   ├── 03_aws_sdk_setup_development_guide_part1.md
│   ├── 03_aws_sdk_setup_development_guide_part2.md
│   └── 04_aws_services_overview_integration_guide_part1.md
└── project_analysis/
    ├── architecture_specification.md
    ├── architecture_specification_part1.md ~ part5.md
    ├── business_logic_domain_knowledge.md
    ├── deployment_operations_guide.md
    ├── development_process_workflow.md
    ├── module_specification.md
    ├── module_specification_part1.md ~ part5.md
    ├── project_usage_guide.md
    ├── project_usage_guide_part1.md ~ part5.md
    └── testing_guide.md
```

## 요구사항 및 주의사항

- 문서를 읽기 위한 별도 도구나 의존성은 없습니다. Markdown 및 PDF 뷰어가 있으면 됩니다.
- `Amazon Bedrock AgentCore.pdf`는 약 29MB로 저장소 용량의 대부분을 차지합니다.
- 문서에 언급된 AWS 서비스, IAM 권한, SDK 패키지, 배포 절차는 작성 시점 기준의 설명이므로 적용 전에 최신 AWS 문서를 확인하세요.
- 이 저장소에는 별도의 LICENSE 파일이 포함되어 있지 않습니다.
