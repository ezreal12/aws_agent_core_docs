# AWS SDK 설정 및 개발 가이드 - Part 2

## 3. JavaScript/Node.js SDK 설정 및 개발

### 3.1 시스템 요구사항

```bash
# Node.js 버전 확인
node --version
npm --version

# Node.js 14 이상 필요 (권장: Node.js 18, 20)
# Package Manager: npm, yarn, pnpm 지원
```

### 3.2 프로젝트 초기화 및 설치

#### npm 프로젝트 초기화
```bash
# 새 프로젝트 생성
mkdir aws-js-app
cd aws-js-app
npm init -y

# AWS SDK v3 설치
npm install @aws-sdk/client-s3 @aws-sdk/client-ec2 @aws-sdk/client-dynamodb

# 또는 전체 SDK 설치 (권장하지 않음 - 번들 크기 증가)
# npm install aws-sdk

# 개발 도구
npm install --save-dev nodemon dotenv
```

#### TypeScript 프로젝트 설정
```bash
# TypeScript 프로젝트 초기화
npm install --save-dev typescript @types/node ts-node
npx tsc --init

# tsconfig.json 수정
```

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### 3.3 자격 증명 설정 (JavaScript)

#### 환경변수 설정
```bash
# .env 파일 생성
cat > .env << EOF
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_DEFAULT_REGION=us-east-1
AWS_PROFILE=default
EOF

# .gitignore에 .env 추가
echo ".env" >> .gitignore
```

#### 자격 증명 설정 예제
```javascript
// config/aws-config.js
const { fromEnv, fromIni } = require('@aws-sdk/credential-providers');

// 환경변수에서 자격 증명 로드
const envCredentials = fromEnv();

// 프로필에서 자격 증명 로드
const profileCredentials = fromIni({ profile: 'default' });

// 설정 내보내기
module.exports = {
  region: process.env.AWS_DEFAULT_REGION || 'us-east-1',
  credentials: envCredentials
};
```

### 3.4 JavaScript SDK 기본 사용법

#### S3 서비스 사용 예제
```javascript
// services/s3-service.js
const { S3Client, CreateBucketCommand, ListBucketsCommand, PutObjectCommand, GetObjectCommand } = require('@aws-sdk/client-s3');
const { Upload } = require('@aws-sdk/lib-storage');
const fs = require('fs');
const path = require('path');

class S3Service {
    constructor(region = 'us-east-1') {
        this.s3Client = new S3Client({ region });
    }

    // 버킷 생성
    async createBucket(bucketName) {
        try {
            const command = new CreateBucketCommand({
                Bucket: bucketName
            });
            
            const response = await this.s3Client.send(command);
            console.log(`버킷 생성 완료: ${bucketName}`);
            return response;
        } catch (error) {
            console.error(`버킷 생성 실패: ${error.message}`);
            throw error;
        }
    }

    // 버킷 목록 조회
    async listBuckets() {
        try {
            const command = new ListBucketsCommand({});
            const response = await this.s3Client.send(command);
            
            console.log('버킷 목록:');
            response.Buckets.forEach(bucket => {
                console.log(`- ${bucket.Name} (생성일: ${bucket.CreationDate})`);
            });
            
            return response.Buckets;
        } catch (error) {
            console.error(`버킷 목록 조회 실패: ${error.message}`);
            throw error;
        }
    }

    // 파일 업로드 (작은 파일)
    async uploadFile(bucketName, key, filePath) {
        try {
            const fileContent = fs.readFileSync(filePath);
            
            const command = new PutObjectCommand({
                Bucket: bucketName,
                Key: key,
                Body: fileContent
            });
            
            const response = await this.s3Client.send(command);
            console.log(`파일 업로드 완료: ${filePath} -> s3://${bucketName}/${key}`);
            return response;
        } catch (error) {
            console.error(`파일 업로드 실패: ${error.message}`);
            throw error;
        }
    }

    // 대용량 파일 업로드 (멀티파트)
    async uploadLargeFile(bucketName, key, filePath) {
        try {
            const fileStream = fs.createReadStream(filePath);
            
            const upload = new Upload({
                client: this.s3Client,
                params: {
                    Bucket: bucketName,
                    Key: key,
                    Body: fileStream
                }
            });

            // 진행률 모니터링
            upload.on('httpUploadProgress', (progress) => {
                console.log(`업로드 진행률: ${Math.round(progress.loaded / progress.total * 100)}%`);
            });

            const response = await upload.done();
            console.log(`대용량 파일 업로드 완료: ${filePath} -> s3://${bucketName}/${key}`);
            return response;
        } catch (error) {
            console.error(`대용량 파일 업로드 실패: ${error.message}`);
            throw error;
        }
    }

    // 파일 다운로드
    async downloadFile(bucketName, key, downloadPath) {
        try {
            const command = new GetObjectCommand({
                Bucket: bucketName,
                Key: key
            });
            
            const response = await this.s3Client.send(command);
            const writeStream = fs.createWriteStream(downloadPath);
            
            response.Body.pipe(writeStream);
            
            return new Promise((resolve, reject) => {
                writeStream.on('finish', () => {
                    console.log(`파일 다운로드 완료: s3://${bucketName}/${key} -> ${downloadPath}`);
                    resolve();
                });
                writeStream.on('error', reject);
            });
        } catch (error) {
            console.error(`파일 다운로드 실패: ${error.message}`);
            throw error;
        }
    }
}

module.exports = S3Service;
```

#### EC2 서비스 사용 예제
```javascript
// services/ec2-service.js
const { EC2Client, DescribeInstancesCommand, StartInstancesCommand, StopInstancesCommand, RunInstancesCommand } = require('@aws-sdk/client-ec2');

class EC2Service {
    constructor(region = 'us-east-1') {
        this.ec2Client = new EC2Client({ region });
    }

    // 인스턴스 목록 조회
    async listInstances() {
        try {
            const command = new DescribeInstancesCommand({});
            const response = await this.ec2Client.send(command);
            
            const instances = [];
            response.Reservations.forEach(reservation => {
                reservation.Instances.forEach(instance => {
                    const instanceInfo = {
                        InstanceId: instance.InstanceId,
                        InstanceType: instance.InstanceType,
                        State: instance.State.Name,
                        LaunchTime: instance.LaunchTime,
                        PublicIpAddress: instance.PublicIpAddress || 'N/A',
                        PrivateIpAddress: instance.PrivateIpAddress || 'N/A',
                        Tags: {}
                    };
                    
                    if (instance.Tags) {
                        instance.Tags.forEach(tag => {
                            instanceInfo.Tags[tag.Key] = tag.Value;
                        });
                    }
                    
                    instances.push(instanceInfo);
                });
            });
            
            console.log(`총 ${instances.length}개의 인스턴스를 찾았습니다.`);
            return instances;
        } catch (error) {
            console.error(`인스턴스 목록 조회 실패: ${error.message}`);
            throw error;
        }
    }

    // 인스턴스 시작
    async startInstance(instanceId) {
        try {
            const command = new StartInstancesCommand({
                InstanceIds: [instanceId]
            });
            
            const response = await this.ec2Client.send(command);
            console.log(`인스턴스 시작: ${instanceId}`);
            return response;
        } catch (error) {
            console.error(`인스턴스 시작 실패: ${error.message}`);
            throw error;
        }
    }

    // 인스턴스 중지
    async stopInstance(instanceId) {
        try {
            const command = new StopInstancesCommand({
                InstanceIds: [instanceId]
            });
            
            const response = await this.ec2Client.send(command);
            console.log(`인스턴스 중지: ${instanceId}`);
            return response;
        } catch (error) {
            console.error(`인스턴스 중지 실패: ${error.message}`);
            throw error;
        }
    }

    // 인스턴스 생성
    async createInstance(amiId, instanceType = 't2.micro', keyName = null, securityGroups = null) {
        try {
            const params = {
                ImageId: amiId,
                MinCount: 1,
                MaxCount: 1,
                InstanceType: instanceType
            };

            if (keyName) {
                params.KeyName = keyName;
            }

            if (securityGroups) {
                params.SecurityGroups = securityGroups;
            }

            const command = new RunInstancesCommand(params);
            const response = await this.ec2Client.send(command);
            
            const instanceId = response.Instances[0].InstanceId;
            console.log(`인스턴스 생성 완료: ${instanceId}`);
            return instanceId;
        } catch (error) {
            console.error(`인스턴스 생성 실패: ${error.message}`);
            throw error;
        }
    }
}

module.exports = EC2Service;
```

### 3.5 TypeScript 예제

```typescript
// services/dynamodb-service.ts
import { DynamoDBClient, CreateTableCommand, PutItemCommand, GetItemCommand, ScanCommand } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, PutCommand, GetCommand, ScanCommand as DocScanCommand } from '@aws-sdk/lib-dynamodb';

interface TableSchema {
    TableName: string;
    KeySchema: Array<{
        AttributeName: string;
        KeyType: 'HASH' | 'RANGE';
    }>;
    AttributeDefinitions: Array<{
        AttributeName: string;
        AttributeType: 'S' | 'N' | 'B';
    }>;
    BillingMode: 'PAY_PER_REQUEST' | 'PROVISIONED';
}

class DynamoDBService {
    private client: DynamoDBClient;
    private docClient: DynamoDBDocumentClient;

    constructor(region: string = 'us-east-1') {
        this.client = new DynamoDBClient({ region });
        this.docClient = DynamoDBDocumentClient.from(this.client);
    }

    // 테이블 생성
    async createTable(schema: TableSchema): Promise<void> {
        try {
            const command = new CreateTableCommand(schema);
            await this.client.send(command);
            console.log(`테이블 생성 완료: ${schema.TableName}`);
        } catch (error) {
            console.error(`테이블 생성 실패: ${error}`);
            throw error;
        }
    }

    // 아이템 추가
    async putItem(tableName: string, item: Record<string, any>): Promise<void> {
        try {
            const command = new PutCommand({
                TableName: tableName,
                Item: item
            });
            
            await this.docClient.send(command);
            console.log(`아이템 추가 완료: ${JSON.stringify(item)}`);
        } catch (error) {
            console.error(`아이템 추가 실패: ${error}`);
            throw error;
        }
    }

    // 아이템 조회
    async getItem(tableName: string, key: Record<string, any>): Promise<Record<string, any> | null> {
        try {
            const command = new GetCommand({
                TableName: tableName,
                Key: key
            });
            
            const response = await this.docClient.send(command);
            return response.Item || null;
        } catch (error) {
            console.error(`아이템 조회 실패: ${error}`);
            throw error;
        }
    }

    // 전체 테이블 스캔
    async scanTable(tableName: string): Promise<Record<string, any>[]> {
        try {
            const command = new DocScanCommand({
                TableName: tableName
            });
            
            const response = await this.docClient.send(command);
            return response.Items || [];
        } catch (error) {
            console.error(`테이블 스캔 실패: ${error}`);
            throw error;
        }
    }
}

export default DynamoDBService;
```

## 4. 고급 개발 패턴

### 4.1 에러 처리 및 재시도

#### Python (Boto3) 고급 에러 처리
```python
import boto3
from botocore.exceptions import ClientError, NoCredentialsError, BotoCoreError
from botocore.config import Config
import time
import logging

# 로깅 설정
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class AWSServiceManager:
    def __init__(self, service_name, region_name='us-east-1'):
        # 재시도 설정
        config = Config(
            retries={
                'max_attempts': 10,
                'mode': 'adaptive'
            },
            max_pool_connections=50
        )
        
        try:
            self.client = boto3.client(
                service_name,
                region_name=region_name,
                config=config
            )
            logger.info(f"{service_name} 클라이언트 생성 완료")
        except NoCredentialsError:
            logger.error("AWS 자격 증명을 찾을 수 없습니다")
            raise
        except Exception as e:
            logger.error(f"클라이언트 생성 실패: {e}")
            raise
    
    def execute_with_retry(self, operation, *args, **kwargs):
        """재시도 로직이 포함된 작업 실행"""
        max_retries = 5
        base_delay = 1
        
        for attempt in range(max_retries):
            try:
                return operation(*args, **kwargs)
            except ClientError as e:
                error_code = e.response['Error']['Code']
                
                # 재시도 가능한 오류
                if error_code in ['Throttling', 'ThrottlingException', 'ServiceUnavailable']:
                    if attempt < max_retries - 1:
                        delay = base_delay * (2 ** attempt)  # 지수 백오프
                        logger.warning(f"재시도 대기 중... ({delay}초) - 시도 {attempt + 1}/{max_retries}")
                        time.sleep(delay)
                        continue
                
                # 재시도 불가능한 오류
                logger.error(f"AWS API 오류: {error_code} - {e.response['Error']['Message']}")
                raise
            except BotoCoreError as e:
                logger.error(f"Boto3 오류: {e}")
                raise
            except Exception as e:
                logger.error(f"예상치 못한 오류: {e}")
                raise
        
        raise Exception(f"최대 재시도 횟수 ({max_retries}) 초과")
```

### 4.2 비동기 처리

#### Python 비동기 처리 (aioboto3)
```python
# pip install aioboto3
import aioboto3
import asyncio
from typing import List, Dict, Any

class AsyncS3Manager:
    def __init__(self, region_name='us-east-1'):
        self.region_name = region_name
        
    async def upload_files_concurrently(self, bucket_name: str, file_info_list: List[Dict[str, str]]):
        """여러 파일을 동시에 업로드"""
        session = aioboto3.Session()
        
        async with session.client('s3', region_name=self.region_name) as s3:
            tasks = []
            for file_info in file_info_list:
                task = self._upload_single_file(s3, bucket_name, file_info)
                tasks.append(task)
            
            results = await asyncio.gather(*tasks, return_exceptions=True)
            
            success_count = sum(1 for result in results if not isinstance(result, Exception))
            error_count = len(results) - success_count
            
            print(f"업로드 완료: 성공 {success_count}, 실패 {error_count}")
            return results
    
    async def _upload_single_file(self, s3_client, bucket_name: str, file_info: Dict[str, str]):
        """단일 파일 업로드"""
        try:
            with open(file_info['local_path'], 'rb') as file:
                await s3_client.put_object(
                    Bucket=bucket_name,
                    Key=file_info['s3_key'],
                    Body=file
                )
            print(f"업로드 성공: {file_info['local_path']} -> s3://{bucket_name}/{file_info['s3_key']}")
            return True
        except Exception as e:
            print(f"업로드 실패: {file_info['local_path']} - {e}")
            raise

# 사용 예제
async def main():
    s3_manager = AsyncS3Manager()
    
    files_to_upload = [
        {'local_path': '/path/to/file1.txt', 's3_key': 'uploads/file1.txt'},
        {'local_path': '/path/to/file2.txt', 's3_key': 'uploads/file2.txt'},
        {'local_path': '/path/to/file3.txt', 's3_key': 'uploads/file3.txt'}
    ]
    
    await s3_manager.upload_files_concurrently('my-bucket', files_to_upload)

# asyncio.run(main())
```

### 4.3 설정 관리 및 환경 분리

#### 환경별 설정 관리
```python
# config.py
import os
from enum import Enum
from dataclasses import dataclass
from typing import Optional

class Environment(Enum):
    DEVELOPMENT = "development"
    STAGING = "staging"
    PRODUCTION = "production"

@dataclass
class AWSConfig:
    region: str
    profile: Optional[str] = None
    endpoint_url: Optional[str] = None  # LocalStack용
    
@dataclass
class AppConfig:
    environment: Environment
    aws_config: AWSConfig
    log_level: str
    debug: bool

def get_config() -> AppConfig:
    env = Environment(os.getenv('APP_ENV', 'development'))
    
    if env == Environment.DEVELOPMENT:
        return AppConfig(
            environment=env,
            aws_config=AWSConfig(
                region='us-east-1',
                endpoint_url='http://localhost:4566'  # LocalStack
            ),
            log_level='DEBUG',
            debug=True
        )
    elif env == Environment.STAGING:
        return AppConfig(
            environment=env,
            aws_config=AWSConfig(
                region='us-east-1',
                profile='staging'
            ),
            log_level='INFO',
            debug=False
        )
    else:  # PRODUCTION
        return AppConfig(
            environment=env,
            aws_config=AWSConfig(
                region='us-east-1'
            ),
            log_level='WARNING',
            debug=False
        )

# 사용 예제
config = get_config()
s3_client = boto3.client(
    's3',
    region_name=config.aws_config.region,
    endpoint_url=config.aws_config.endpoint_url
)
```

### 4.4 테스트 전략

#### 단위 테스트 (Python + moto)
```python
# pip install moto pytest
import pytest
import boto3
from moto import mock_s3
from your_app.s3_manager import S3Manager

@mock_s3
class TestS3Manager:
    def setup_method(self):
        """각 테스트 전에 실행"""
        self.s3_manager = S3Manager()
        self.bucket_name = 'test-bucket'
        
        # Mock S3 버킷 생성
        s3_client = boto3.client('s3', region_name='us-east-1')
        s3_client.create_bucket(Bucket=self.bucket_name)
    
    def test_upload_file(self):
        """파일 업로드 테스트"""
        # Given
        test_content = b"Test file content"
        key = "test/file.txt"
        
        # When
        result = self.s3_manager.upload_file_from_bytes(
            self.bucket_name, key, test_content
        )
        
        # Then
        assert result is True
        
        # 업로드된 파일 확인
        s3_client = boto3.client('s3', region_name='us-east-1')
        response = s3_client.get_object(Bucket=self.bucket_name, Key=key)
        assert response['Body'].read() == test_content
    
    def test_list_buckets(self):
        """버킷 목록 조회 테스트"""
        # When
        buckets = self.s3_manager.list_buckets()
        
        # Then
        assert len(buckets) >= 1
        assert any(bucket['Name'] == self.bucket_name for bucket in buckets)

# pytest 실행
# python -m pytest test_s3_manager.py -v
```

### 4.5 모니터링 및 로깅

#### 구조화된 로깅
```python
import json
import logging
from datetime import datetime
from typing import Dict, Any

class StructuredLogger:
    def __init__(self, name: str):
        self.logger = logging.getLogger(name)
        self.logger.setLevel(logging.INFO)
        
        # JSON 포맷 핸들러
        handler = logging.StreamHandler()
        handler.setFormatter(JsonFormatter())
        self.logger.addHandler(handler)
    
    def log_aws_operation(self, operation: str, service: str, 
                         resource: str, status: str, **kwargs):
        """AWS 작업 로깅"""
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'operation': operation,
            'service': service,
            'resource': resource,
            'status': status,
            **kwargs
        }
        
        if status == 'success':
            self.logger.info(json.dumps(log_data))
        else:
            self.logger.error(json.dumps(log_data))

class JsonFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            'timestamp': datetime.utcnow().isoformat(),
            'level': record.levelname,
            'message': record.getMessage(),
            'module': record.module,
            'function': record.funcName
        }
        
        if hasattr(record, 'extra_data'):
            log_data.update(record.extra_data)
        
        return json.dumps(log_data)

# 사용 예제
logger = StructuredLogger('aws_operations')

try:
    s3_client.create_bucket(Bucket='my-bucket')
    logger.log_aws_operation(
        operation='create_bucket',
        service='s3',
        resource='my-bucket',
        status='success',
        region='us-east-1'
    )
except Exception as e:
    logger.log_aws_operation(
        operation='create_bucket',
        service='s3',
        resource='my-bucket',
        status='error',
        error_message=str(e)
    )
```

## 5. 보안 모범 사례

### 5.1 자격 증명 보안

#### 임시 자격 증명 사용
```python
import boto3
from botocore.exceptions import ClientError

class STSManager:
    def __init__(self):
        self.sts_client = boto3.client('sts')
    
    def assume_role(self, role_arn: str, session_name: str, duration_seconds: int = 3600):
        """역할 가정을 통한 임시 자격 증명 획득"""
        try:
            response = self.sts_client.assume_role(
                RoleArn=role_arn,
                RoleSessionName=session_name,
                DurationSeconds=duration_seconds
            )
            
            credentials = response['Credentials']
            
            # 임시 자격 증명으로 새 세션 생성
            session = boto3.Session(
                aws_access_key_id=credentials['AccessKeyId'],
                aws_secret_access_key=credentials['SecretAccessKey'],
                aws_session_token=credentials['SessionToken']
            )
            
            return session
        except ClientError as e:
            print(f"역할 가정 실패: {e}")
            raise

# 사용 예제
sts_manager = STSManager()
temp_session = sts_manager.assume_role(
    role_arn='arn:aws:iam::123456789012:role/MyRole',
    session_name='MyApplication'
)

# 임시 자격 증명으로 S3 클라이언트 생성
s3_client = temp_session.client('s3')
```

### 5.2 VPC 엔드포인트 사용

```python
# VPC 엔드포인트를 통한 프라이빗 연결 설정
import boto3

# VPC 엔드포인트 URL 설정
vpc_endpoint_url = 'https://vpce-12345-abcde.s3.us-east-1.vpce.amazonaws.com'

s3_client = boto3.client(
    's3',
    endpoint_url=vpc_endpoint_url,
    region_name='us-east-1'
)

# 이제 모든 S3 요청이 VPC 엔드포인트를 통해 전송됨
```

## Part 3에서 AWS 서비스 개요 및 통합 가이드를 계속 다룹니다.
