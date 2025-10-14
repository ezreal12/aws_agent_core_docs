# AWS 서비스 개요 및 통합 가이드 - Part 1

## 개요

Amazon Web Services(AWS)는 200개 이상의 클라우드 서비스를 제공하는 종합 클라우드 플랫폼입니다. 이 가이드에서는 핵심 AWS 서비스들의 특징, 사용 사례, 그리고 서비스 간 통합 방법을 상세히 다룹니다.

## AWS 서비스 카테고리

### 1. 컴퓨팅 서비스
- **Amazon EC2**: 가상 서버 인스턴스
- **AWS Lambda**: 서버리스 컴퓨팅
- **Amazon ECS/EKS**: 컨테이너 오케스트레이션
- **AWS Batch**: 배치 처리
- **AWS Fargate**: 서버리스 컨테이너

### 2. 스토리지 서비스
- **Amazon S3**: 객체 스토리지
- **Amazon EBS**: 블록 스토리지
- **Amazon EFS**: 파일 시스템
- **AWS Storage Gateway**: 하이브리드 스토리지

### 3. 데이터베이스 서비스
- **Amazon RDS**: 관계형 데이터베이스
- **Amazon DynamoDB**: NoSQL 데이터베이스
- **Amazon ElastiCache**: 인메모리 캐싱
- **Amazon Redshift**: 데이터 웨어하우스

### 4. 네트워킹 서비스
- **Amazon VPC**: 가상 프라이빗 클라우드
- **Amazon CloudFront**: CDN (콘텐츠 배포 네트워크)
- **AWS Direct Connect**: 전용 네트워크 연결
- **Elastic Load Balancing**: 로드 밸런싱

## 1. Amazon EC2 (Elastic Compute Cloud)

### 1.1 개념 및 특징

EC2는 AWS의 핵심 컴퓨팅 서비스로, 클라우드에서 확장 가능한 가상 서버를 제공합니다.

#### 주요 특징:
- **탄력적 스케일링**: 수요에 따라 자동으로 용량 조정
- **다양한 인스턴스 유형**: 범용, 컴퓨팅 최적화, 메모리 최적화 등
- **다중 운영체제 지원**: Linux, Windows, macOS
- **Pay-as-you-use**: 사용한 만큼만 비용 지불

### 1.2 인스턴스 유형

#### 범용 인스턴스
```
t3.nano    - 2 vCPU,  0.5 GiB RAM  (버스트 가능)
t3.micro   - 2 vCPU,  1   GiB RAM  (프리 티어)
t3.small   - 2 vCPU,  2   GiB RAM
t3.medium  - 2 vCPU,  4   GiB RAM
t3.large   - 2 vCPU,  8   GiB RAM

m5.large   - 2 vCPU,  8   GiB RAM  (안정된 성능)
m5.xlarge  - 4 vCPU,  16  GiB RAM
m5.2xlarge - 8 vCPU,  32  GiB RAM
```

#### 컴퓨팅 최적화
```
c5.large   - 2 vCPU,  4   GiB RAM  (고성능 프로세서)
c5.xlarge  - 4 vCPU,  8   GiB RAM
c5.2xlarge - 8 vCPU,  16  GiB RAM
```

#### 메모리 최적화
```
r5.large   - 2 vCPU,  16  GiB RAM  (메모리 집약적 작업)
r5.xlarge  - 4 vCPU,  32  GiB RAM
r5.2xlarge - 8 vCPU,  64  GiB RAM
```

### 1.3 실용적인 사용 예제

#### CLI를 통한 EC2 관리
```bash
# 인스턴스 목록 조회
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType,PublicIpAddress]' \
  --output table

# 새 인스턴스 생성
aws ec2 run-instances \
  --image-id ami-0abcdef1234567890 \
  --count 1 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-groups my-security-group \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=WebServer}]'

# 인스턴스 시작/중지
aws ec2 start-instances --instance-ids i-1234567890abcdef0
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
```

#### 콘솔을 통한 인스턴스 생성 단계
```
1. EC2 대시보드 → "인스턴스 시작" 클릭
2. AMI 선택:
   - Amazon Linux 2 (프리 티어)
   - Ubuntu Server 22.04
   - Windows Server 2022
   - 사용자 정의 AMI

3. 인스턴스 유형 선택:
   - t3.micro (프리 티어 대상)
   - 요구사항에 맞는 유형 선택

4. 인스턴스 세부 정보:
   - VPC 및 서브넷 선택
   - 퍼블릭 IP 자동 할당 여부
   - IAM 역할 연결

5. 스토리지 추가:
   - 루트 볼륨 크기 (기본 8GB)
   - 추가 EBS 볼륨
   - 볼륨 유형 (gp3, io2 등)

6. 태그 추가:
   - Name: WebServer
   - Environment: Production
   - Owner: TeamAlpha

7. 보안 그룹 구성:
   - SSH (22): 내 IP에서만
   - HTTP (80): 모든 곳에서
   - HTTPS (443): 모든 곳에서

8. 키 페어 선택/생성:
   - 기존 키 페어 사용
   - 새 키 페어 생성 및 다운로드
```

### 1.4 Auto Scaling 설정

#### Launch Template 생성
```bash
# Launch Template 생성
aws ec2 create-launch-template \
  --launch-template-name my-web-template \
  --launch-template-data '{
    "ImageId": "ami-0abcdef1234567890",
    "InstanceType": "t3.micro",
    "KeyName": "my-key-pair",
    "SecurityGroupIds": ["sg-12345678"],
    "UserData": "IyEvYmluL2Jhc2gKeXVtIHVwZGF0ZSAteQp5dW0gaW5zdGFsbCAteSBodHRwZApzeXN0ZW1jdGwgc3RhcnQgaHR0cGQKc3lzdGVtY3RsIGVuYWJsZSBodHRwZA==",
    "TagSpecifications": [{
      "ResourceType": "instance",
      "Tags": [{"Key": "Name", "Value": "AutoScaled-WebServer"}]
    }]
  }'

# Auto Scaling Group 생성
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name my-asg \
  --launch-template "LaunchTemplateName=my-web-template,Version=1" \
  --min-size 1 \
  --max-size 5 \
  --desired-capacity 2 \
  --vpc-zone-identifier "subnet-12345678,subnet-87654321" \
  --target-group-arns "arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-targets/50dc6c495c0c9188"

# 스케일링 정책 생성
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-asg \
  --policy-name scale-up-policy \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    }
  }'
```

## 2. Amazon S3 (Simple Storage Service)

### 2.1 개념 및 특징

S3는 인터넷용 스토리지 서비스로, 99.999999999%(11 9's)의 내구성을 제공합니다.

#### 주요 특징:
- **무제한 스토리지**: 개별 객체 최대 5TB
- **높은 가용성**: 99.99% 가용성 SLA
- **다양한 스토리지 클래스**: Standard, IA, Glacier 등
- **강력한 보안**: 암호화, 액세스 제어, 감사

### 2.2 스토리지 클래스

```
Standard               - 자주 액세스하는 데이터
Standard-IA            - 자주 액세스하지 않는 데이터
One Zone-IA            - 단일 AZ, 자주 액세스하지 않는 데이터
Intelligent-Tiering    - 액세스 패턴에 따라 자동 최적화
Glacier Instant        - 즉시 액세스 가능한 아카이브
Glacier Flexible       - 분~시간 단위 검색
Glacier Deep Archive   - 장기 보관용 (12시간 검색)
```

### 2.3 버킷 관리 및 설정

#### 버킷 생성 및 기본 설정
```bash
# 버킷 생성
aws s3 mb s3://my-company-data-bucket-2024

# 버킷 정책 설정 (퍼블릭 읽기)
cat > bucket-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-company-data-bucket-2024/*"
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket my-company-data-bucket-2024 \
  --policy file://bucket-policy.json

# 버전 관리 활성화
aws s3api put-bucket-versioning \
  --bucket my-company-data-bucket-2024 \
  --versioning-configuration Status=Enabled

# 수명 주기 정책 설정
cat > lifecycle-policy.json << 'EOF'
{
  "Rules": [
    {
      "ID": "TransitionToIA",
      "Status": "Enabled",
      "Filter": {"Prefix": "documents/"},
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 365,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
EOF

aws s3api put-bucket-lifecycle-configuration \
  --bucket my-company-data-bucket-2024 \
  --lifecycle-configuration file://lifecycle-policy.json
```

### 2.4 고급 S3 기능

#### Cross-Region Replication (CRR)
```bash
# 복제 설정을 위한 IAM 역할 ARN
REPLICATION_ROLE_ARN="arn:aws:iam::123456789012:role/replication-role"

# 복제 구성
cat > replication-config.json << 'EOF'
{
  "Role": "arn:aws:iam::123456789012:role/replication-role",
  "Rules": [
    {
      "ID": "ReplicateToWest",
      "Status": "Enabled",
      "Priority": 1,
      "Filter": {"Prefix": "backup/"},
      "Destination": {
        "Bucket": "arn:aws:s3:::backup-bucket-west",
        "StorageClass": "STANDARD_IA"
      }
    }
  ]
}
EOF

aws s3api put-bucket-replication \
  --bucket my-company-data-bucket-2024 \
  --replication-configuration file://replication-config.json
```

#### 이벤트 알림 설정
```bash
# SNS 토픽으로 알림 설정
cat > notification-config.json << 'EOF'
{
  "TopicConfigurations": [
    {
      "Id": "ObjectCreatedEvents",
      "TopicArn": "arn:aws:sns:us-east-1:123456789012:s3-events",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            {"Name": "prefix", "Value": "uploads/"},
            {"Name": "suffix", "Value": ".jpg"}
          ]
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-notification-configuration \
  --bucket my-company-data-bucket-2024 \
  --notification-configuration file://notification-config.json
```

## 3. Amazon RDS (Relational Database Service)

### 3.1 개념 및 특징

RDS는 관리형 관계형 데이터베이스 서비스로, 데이터베이스 운영의 복잡성을 크게 줄여줍니다.

#### 지원 데이터베이스 엔진:
- **MySQL**: 5.7, 8.0
- **PostgreSQL**: 11, 12, 13, 14, 15
- **MariaDB**: 10.4, 10.5, 10.6
- **Oracle**: 12c, 19c, 21c
- **SQL Server**: 2017, 2019, 2022
- **Amazon Aurora**: MySQL/PostgreSQL 호환

### 3.2 RDS 인스턴스 생성

#### CLI를 통한 MySQL RDS 생성
```bash
# DB 서브넷 그룹 생성
aws rds create-db-subnet-group \
  --db-subnet-group-name my-db-subnet-group \
  --db-subnet-group-description "DB subnet group for RDS" \
  --subnet-ids subnet-12345678 subnet-87654321

# DB 파라미터 그룹 생성 (선택사항)
aws rds create-db-parameter-group \
  --db-parameter-group-name my-mysql-params \
  --db-parameter-group-family mysql8.0 \
  --description "Custom MySQL parameters"

# RDS 인스턴스 생성
aws rds create-db-instance \
  --db-instance-identifier mycompany-prod-db \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --engine-version 8.0.35 \
  --master-username admin \
  --master-user-password MySecurePassword123! \
  --allocated-storage 20 \
  --storage-type gp2 \
  --db-subnet-group-name my-db-subnet-group \
  --vpc-security-group-ids sg-12345678 \
  --backup-retention-period 7 \
  --multi-az \
  --storage-encrypted \
  --copy-tags-to-snapshot \
  --enable-performance-insights \
  --tags Key=Environment,Value=Production Key=Application,Value=WebApp

# 읽기 전용 복제본 생성
aws rds create-db-instance-read-replica \
  --db-instance-identifier mycompany-prod-db-replica \
  --source-db-instance-identifier mycompany-prod-db \
  --db-instance-class db.t3.micro
```

### 3.3 데이터베이스 연결 및 관리

#### Python을 통한 RDS 연결
```python
import pymysql
import boto3
from botocore.exceptions import ClientError

class RDSManager:
    def __init__(self, region_name='us-east-1'):
        self.rds_client = boto3.client('rds', region_name=region_name)
        
    def get_db_credentials(self, db_instance_identifier):
        """RDS 인스턴스 엔드포인트 정보 조회"""
        try:
            response = self.rds_client.describe_db_instances(
                DBInstanceIdentifier=db_instance_identifier
            )
            
            db_instance = response['DBInstances'][0]
            return {
                'endpoint': db_instance['Endpoint']['Address'],
                'port': db_instance['Endpoint']['Port'],
                'engine': db_instance['Engine'],
                'status': db_instance['DBInstanceStatus']
            }
        except ClientError as e:
            print(f"DB 정보 조회 실패: {e}")
            return None
    
    def connect_to_database(self, endpoint, username, password, database=None):
        """MySQL 데이터베이스 연결"""
        try:
            connection = pymysql.connect(
                host=endpoint,
                user=username,
                password=password,
                database=database,
                charset='utf8mb4',
                cursorclass=pymysql.cursors.DictCursor
            )
            print(f"데이터베이스 연결 성공: {endpoint}")
            return connection
        except Exception as e:
            print(f"데이터베이스 연결 실패: {e}")
            return None
    
    def create_backup(self, db_instance_identifier):
        """수동 스냅샷 생성"""
        snapshot_id = f"{db_instance_identifier}-manual-{int(time.time())}"
        
        try:
            response = self.rds_client.create_db_snapshot(
                DBSnapshotIdentifier=snapshot_id,
                DBInstanceIdentifier=db_instance_identifier
            )
            print(f"백업 생성 시작: {snapshot_id}")
            return snapshot_id
        except ClientError as e:
            print(f"백업 생성 실패: {e}")
            return None

# 사용 예제
rds_manager = RDSManager()
db_info = rds_manager.get_db_credentials('mycompany-prod-db')

if db_info:
    connection = rds_manager.connect_to_database(
        endpoint=db_info['endpoint'],
        username='admin',
        password='MySecurePassword123!',
        database='myapp'
    )
    
    if connection:
        with connection.cursor() as cursor:
            cursor.execute("SHOW TABLES")
            tables = cursor.fetchall()
            print(f"테이블 목록: {tables}")
        connection.close()
```

## Part 2에서 Lambda, VPC, 그리고 서비스 통합 패턴을 계속 다룹니다.
