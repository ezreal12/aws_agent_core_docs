# AWS SDK 설정 및 개발 가이드 - Part 1

## 개요

AWS SDK(Software Development Kit)는 다양한 프로그래밍 언어로 AWS 서비스와 통합할 수 있게 해주는 라이브러리 및 도구 모음입니다. 이 가이드에서는 Python (Boto3), Java, JavaScript/Node.js 환경에서 AWS SDK를 설정하고 개발하는 방법을 다룹니다.

## AWS SDK 지원 언어

- **Python** - Boto3
- **Java** - AWS SDK for Java 2.x
- **JavaScript/Node.js** - AWS SDK for JavaScript v3
- **.NET** - AWS SDK for .NET
- **Go** - AWS SDK for Go
- **C++** - AWS SDK for C++
- **Ruby** - AWS SDK for Ruby
- **PHP** - AWS SDK for PHP

## 1. Python (Boto3) 설정 및 개발

### 1.1 시스템 요구사항

```bash
# Python 버전 확인
python --version

# Python 3.9 이상 필요 (3.8 이하는 deprecated)
# 권장: Python 3.9, 3.10, 3.11, 3.12
```

### 1.2 가상 환경 설정

```bash
# 가상 환경 생성
python -m venv aws-env

# 가상 환경 활성화 (Linux/macOS)
source aws-env/bin/activate

# 가상 환경 활성화 (Windows)
aws-env\Scripts\activate

# 가상 환경 비활성화
deactivate
```

### 1.3 Boto3 설치

#### 기본 설치
```bash
# 최신 버전 설치
pip install boto3

# 특정 버전 설치
pip install boto3==1.28.57

# 버전 범위 지정
pip install "boto3>=1.26.0,<1.30.0"

# AWS CRT 지원 포함 설치 (성능 향상)
pip install boto3[crt]
```

#### requirements.txt를 사용한 설치
```txt
# requirements.txt
boto3>=1.28.0
botocore>=1.31.0
```

```bash
pip install -r requirements.txt
```

### 1.4 자격 증명 설정

#### 방법 1: AWS CLI를 통한 설정
```bash
aws configure
```

#### 방법 2: 환경변수 설정
```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="us-east-1"
export AWS_DEFAULT_OUTPUT="json"
```

#### 방법 3: 자격 증명 파일 직접 생성
```ini
# ~/.aws/credentials
[default]
aws_access_key_id = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY

[production]
aws_access_key_id = PROD_ACCESS_KEY
aws_secret_access_key = PROD_SECRET_KEY

# ~/.aws/config
[default]
region = us-east-1
output = json

[profile production]
region = us-west-2
output = table
```

### 1.5 기본 사용법

#### 클라이언트 생성
```python
import boto3

# 기본 프로필 사용
s3_client = boto3.client('s3')
ec2_client = boto3.client('ec2')

# 특정 프로필 사용
s3_client = boto3.client('s3', profile_name='production')

# 직접 자격 증명 지정
s3_client = boto3.client(
    's3',
    aws_access_key_id='YOUR_ACCESS_KEY',
    aws_secret_access_key='YOUR_SECRET_KEY',
    region_name='us-east-1'
)
```

#### 리소스 사용
```python
# 리소스 레벨 인터페이스
s3_resource = boto3.resource('s3')
ec2_resource = boto3.resource('ec2')

# 버킷 목록 출력
for bucket in s3_resource.buckets.all():
    print(f"Bucket name: {bucket.name}")
    print(f"Creation date: {bucket.creation_date}")
```

### 1.6 실용적인 예제

#### S3 작업
```python
import boto3
from botocore.exceptions import ClientError

class S3Manager:
    def __init__(self, profile_name=None):
        self.s3_client = boto3.client('s3', profile_name=profile_name)
        self.s3_resource = boto3.resource('s3', profile_name=profile_name)
    
    def create_bucket(self, bucket_name, region='us-east-1'):
        """버킷 생성"""
        try:
            if region == 'us-east-1':
                self.s3_client.create_bucket(Bucket=bucket_name)
            else:
                self.s3_client.create_bucket(
                    Bucket=bucket_name,
                    CreateBucketConfiguration={'LocationConstraint': region}
                )
            print(f"버킷 '{bucket_name}' 생성 완료")
            return True
        except ClientError as e:
            print(f"버킷 생성 실패: {e}")
            return False
    
    def upload_file(self, local_file, bucket_name, s3_key):
        """파일 업로드"""
        try:
            self.s3_client.upload_file(local_file, bucket_name, s3_key)
            print(f"파일 업로드 완료: {local_file} -> s3://{bucket_name}/{s3_key}")
            return True
        except ClientError as e:
            print(f"파일 업로드 실패: {e}")
            return False
    
    def download_file(self, bucket_name, s3_key, local_file):
        """파일 다운로드"""
        try:
            self.s3_client.download_file(bucket_name, s3_key, local_file)
            print(f"파일 다운로드 완료: s3://{bucket_name}/{s3_key} -> {local_file}")
            return True
        except ClientError as e:
            print(f"파일 다운로드 실패: {e}")
            return False

# 사용 예제
s3_manager = S3Manager()
s3_manager.create_bucket('my-test-bucket-12345')
s3_manager.upload_file('/path/to/local/file.txt', 'my-test-bucket-12345', 'uploads/file.txt')
```

#### EC2 작업
```python
import boto3
from botocore.exceptions import ClientError

class EC2Manager:
    def __init__(self, region_name='us-east-1'):
        self.ec2_client = boto3.client('ec2', region_name=region_name)
        self.ec2_resource = boto3.resource('ec2', region_name=region_name)
    
    def list_instances(self):
        """EC2 인스턴스 목록 조회"""
        try:
            response = self.ec2_client.describe_instances()
            instances = []
            
            for reservation in response['Reservations']:
                for instance in reservation['Instances']:
                    instance_info = {
                        'InstanceId': instance['InstanceId'],
                        'InstanceType': instance['InstanceType'],
                        'State': instance['State']['Name'],
                        'LaunchTime': instance['LaunchTime'],
                        'PublicIpAddress': instance.get('PublicIpAddress', 'N/A'),
                        'PrivateIpAddress': instance.get('PrivateIpAddress', 'N/A')
                    }
                    
                    # 태그 정보 추가
                    if 'Tags' in instance:
                        tags = {tag['Key']: tag['Value'] for tag in instance['Tags']}
                        instance_info['Tags'] = tags
                    
                    instances.append(instance_info)
            
            return instances
        except ClientError as e:
            print(f"인스턴스 목록 조회 실패: {e}")
            return []
    
    def create_instance(self, image_id, instance_type='t2.micro', key_name=None, security_groups=None):
        """EC2 인스턴스 생성"""
        try:
            params = {
                'ImageId': image_id,
                'MinCount': 1,
                'MaxCount': 1,
                'InstanceType': instance_type
            }
            
            if key_name:
                params['KeyName'] = key_name
            
            if security_groups:
                params['SecurityGroups'] = security_groups
            
            response = self.ec2_client.run_instances(**params)
            instance_id = response['Instances'][0]['InstanceId']
            print(f"인스턴스 생성 완료: {instance_id}")
            return instance_id
        except ClientError as e:
            print(f"인스턴스 생성 실패: {e}")
            return None
    
    def start_instance(self, instance_id):
        """인스턴스 시작"""
        try:
            self.ec2_client.start_instances(InstanceIds=[instance_id])
            print(f"인스턴스 시작: {instance_id}")
            return True
        except ClientError as e:
            print(f"인스턴스 시작 실패: {e}")
            return False
    
    def stop_instance(self, instance_id):
        """인스턴스 중지"""
        try:
            self.ec2_client.stop_instances(InstanceIds=[instance_id])
            print(f"인스턴스 중지: {instance_id}")
            return True
        except ClientError as e:
            print(f"인스턴스 중지 실패: {e}")
            return False

# 사용 예제
ec2_manager = EC2Manager()
instances = ec2_manager.list_instances()
for instance in instances:
    print(f"Instance: {instance['InstanceId']}, State: {instance['State']}")
```

### 1.7 고급 설정

#### 세션 관리
```python
import boto3

# 세션 생성
session = boto3.Session(
    aws_access_key_id='YOUR_ACCESS_KEY',
    aws_secret_access_key='YOUR_SECRET_KEY',
    region_name='us-east-1'
)

# 세션을 통한 서비스 클라이언트 생성
s3_client = session.client('s3')
ec2_client = session.client('ec2')

# 여러 리전 작업
regions = ['us-east-1', 'us-west-2', 'eu-west-1']
for region in regions:
    regional_session = boto3.Session(region_name=region)
    s3_client = regional_session.client('s3')
    # 리전별 작업 수행
```

#### 페이지네이션 처리
```python
import boto3

s3_client = boto3.client('s3')

# 페이지네이터 사용
paginator = s3_client.get_paginator('list_objects_v2')
page_iterator = paginator.paginate(Bucket='my-bucket')

for page in page_iterator:
    if 'Contents' in page:
        for obj in page['Contents']:
            print(f"Object: {obj['Key']}, Size: {obj['Size']}")
```

## 2. Java SDK 설정 및 개발

### 2.1 시스템 요구사항

```bash
# Java 버전 확인
java -version

# Java 8 이상 필요 (권장: Java 11, 17, 21)
# Build Tools: Maven 3.2+ 또는 Gradle 7.0+
```

### 2.2 Maven 프로젝트 설정

#### pom.xml 설정
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>aws-java-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <aws.sdk.version>2.21.29</aws.sdk.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>software.amazon.awssdk</groupId>
                <artifactId>bom</artifactId>
                <version>${aws.sdk.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <!-- AWS SDK Core -->
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>aws-sdk-java</artifactId>
        </dependency>
        
        <!-- 개별 서비스 의존성 -->
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>s3</artifactId>
        </dependency>
        
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>ec2</artifactId>
        </dependency>
        
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>dynamodb</artifactId>
        </dependency>
        
        <!-- 로깅 -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
            <version>1.7.36</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>11</source>
                    <target>11</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

### 2.3 Gradle 프로젝트 설정

#### build.gradle 설정
```gradle
plugins {
    id 'java'
    id 'application'
}

group = 'com.example'
version = '1.0-SNAPSHOT'

java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}

repositories {
    mavenCentral()
}

dependencies {
    // AWS SDK BOM
    implementation platform('software.amazon.awssdk:bom:2.21.29')
    
    // AWS SDK 서비스
    implementation 'software.amazon.awssdk:s3'
    implementation 'software.amazon.awssdk:ec2'
    implementation 'software.amazon.awssdk:dynamodb'
    implementation 'software.amazon.awssdk:sts'
    
    // 로깅
    implementation 'org.slf4j:slf4j-simple:1.7.36'
    
    // 테스트
    testImplementation 'junit:junit:4.13.2'
    testImplementation 'org.mockito:mockito-core:4.11.0'
}

application {
    mainClass = 'com.example.AwsApplication'
}

tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}
```

### 2.4 자격 증명 설정 (Java)

#### 기본 자격 증명 체인
```java
// AWS SDK는 다음 순서로 자격 증명을 찾습니다:
// 1. 환경 변수 (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY)
// 2. Java 시스템 속성 (aws.accessKeyId, aws.secretKey)
// 3. 자격 증명 파일 (~/.aws/credentials)
// 4. IAM 역할 (EC2 인스턴스에서 실행 시)

import software.amazon.awssdk.services.s3.S3Client;

// 기본 자격 증명 체인 사용
S3Client s3Client = S3Client.builder()
    .region(Region.US_EAST_1)
    .build();
```

#### 프로그래밍 방식 자격 증명
```java
import software.amazon.awssdk.auth.credentials.StaticCredentialsProvider;
import software.amazon.awssdk.auth.credentials.AwsBasicCredentials;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;

// 직접 자격 증명 지정
AwsBasicCredentials awsCreds = AwsBasicCredentials.create(
    "your-access-key",
    "your-secret-key"
);

S3Client s3Client = S3Client.builder()
    .region(Region.US_EAST_1)
    .credentialsProvider(StaticCredentialsProvider.create(awsCreds))
    .build();
```

### 2.5 Java SDK 기본 사용법

#### S3 서비스 사용 예제
```java
package com.example.aws;

import software.amazon.awssdk.core.sync.RequestBody;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.*;
import java.nio.file.Paths;
import java.util.List;

public class S3Manager {
    private final S3Client s3Client;
    
    public S3Manager() {
        this.s3Client = S3Client.builder()
            .region(Region.US_EAST_1)
            .build();
    }
    
    public S3Manager(Region region) {
        this.s3Client = S3Client.builder()
            .region(region)
            .build();
    }
    
    // 버킷 생성
    public void createBucket(String bucketName) {
        try {
            CreateBucketRequest createBucketRequest = CreateBucketRequest.builder()
                .bucket(bucketName)
                .build();
            
            s3Client.createBucket(createBucketRequest);
            System.out.println("버킷 생성 완료: " + bucketName);
            
        } catch (S3Exception e) {
            System.err.println("버킷 생성 실패: " + e.awsErrorDetails().errorMessage());
        }
    }
    
    // 버킷 목록 조회
    public void listBuckets() {
        try {
            ListBucketsResponse listBucketsResponse = s3Client.listBuckets();
            List<Bucket> buckets = listBucketsResponse.buckets();
            
            System.out.println("버킷 목록:");
            for (Bucket bucket : buckets) {
                System.out.println("- " + bucket.name() + " (생성일: " + bucket.creationDate() + ")");
            }
            
        } catch (S3Exception e) {
            System.err.println("버킷 목록 조회 실패: " + e.awsErrorDetails().errorMessage());
        }
    }
    
    // 파일 업로드
    public void uploadFile(String bucketName, String key, String filePath) {
        try {
            PutObjectRequest putObjectRequest = PutObjectRequest.builder()
                .bucket(bucketName)
                .key(key)
                .build();
            
            s3Client.putObject(putObjectRequest, RequestBody.fromFile(Paths.get(filePath)));
            System.out.println("파일 업로드 완료: " + filePath + " -> s3://" + bucketName + "/" + key);
            
        } catch (S3Exception e) {
            System.err.println("파일 업로드 실패: " + e.awsErrorDetails().errorMessage());
        }
    }
    
    // 파일 다운로드
    public void downloadFile(String bucketName, String key, String filePath) {
        try {
            GetObjectRequest getObjectRequest = GetObjectRequest.builder()
                .bucket(bucketName)
                .key(key)
                .build();
            
            s3Client.getObject(getObjectRequest, Paths.get(filePath));
            System.out.println("파일 다운로드 완료: s3://" + bucketName + "/" + key + " -> " + filePath);
            
        } catch (S3Exception e) {
            System.err.println("파일 다운로드 실패: " + e.awsErrorDetails().errorMessage());
        }
    }
    
    // 객체 목록 조회
    public void listObjects(String bucketName) {
        try {
            ListObjectsV2Request listReq = ListObjectsV2Request.builder()
                .bucket(bucketName)
                .maxKeys(1000)
                .build();
            
            ListObjectsV2Response listRes = s3Client.listObjectsV2(listReq);
            List<S3Object> objects = listRes.contents();
            
            System.out.println("객체 목록 (" + bucketName + "):");
            for (S3Object object : objects) {
                System.out.println("- " + object.key() + " (크기: " + object.size() + " bytes)");
            }
            
        } catch (S3Exception e) {
            System.err.println("객체 목록 조회 실패: " + e.awsErrorDetails().errorMessage());
        }
    }
    
    // 리소스 정리
    public void close() {
        s3Client.close();
    }
}
```

## 계속: Part 2에서 JavaScript SDK 및 고급 개발 패턴을 다룹니다.
