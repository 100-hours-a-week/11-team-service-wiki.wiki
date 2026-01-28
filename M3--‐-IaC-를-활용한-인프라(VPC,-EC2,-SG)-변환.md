### 1. IaC란

Infrastructure as Code는 코드로 인프라 구성을 정의, 관리하는 방식입니다.

인프라 구성을 코드화함으로써, 프로비저닝 또는 배포 시 일관된 황경을 생성할 수 있고, 자동화, 검증, 변경 추적이 가능합니다.

### 2. IaC 도입 근거

IaC 도입 시 장점은 아래와 같습니다. 

- 인프라 구축의 간편성과 빠른 구축: 스크립트 실행이라는 간단한 과정을 통해 빠르게 인프라를 구축할 수 있다.
- 변경 사항에 대한 추적의 용이성: 버전 관리 시스템을 통해 변경 사항 이력을 쉽게 추적할 수 있다.
- 롤백 가능성에 따른 높은 안정성: 형상 관리를 통해 인프라에 문제가 있을 시 롤백이 가능하다.
- 구축 과정의 오류 감소 및 높은 정확성: 코드 작성을 통한 구축으로 수동 구축 시보다 더 높은 정확성을 갖추고 진행이 가능하다.
- 인프라 구성의 일관성 향상: 코드를 통한 관리와 재사용을 통해 일관성있는 구축이 가능하다.
- 확장성: 코드를 기반으로 해 기존 인프라의 스케일을 쉽게 늘이거나 줄이는 것이 가능하고 새 구성 요소 구축이 용이하다.
- 자동화 가능성: 코드 기반 작업으로 자동화 도입이 가능하다.
- 협업 용이성: 코드 기반으로 공유, 검토가 가능하고 분업 역시 가능해 협업에 용이하다.

위와 같은 이유로 IaC를 도입하면 수동 구축을 할 때보다 더 높은 정확성과 편리성을 갖춰 인프라 구축이 가능합니다.

우리 서비스는 2차 출시 이후 만 명이상의 유저가 유입될 것으로 생각하며, 공고 발생에 따라 스파이크형의 트래픽이 예상되어 이에 맞는 안정적인 인프라 구축을 고려하는 인프라 확장 계획을 갖고 있습니다. 

- 만 명 이상의 유저 유입 예상
- 공고 발생에 따른 스파이크형 트래픽 예상

안정성을 위한 빠르고 정확한 인프라 확장 계획에 있어 IaC의 인프라 구축의 간편성과 빠른 구축, 구축 과정의 오류 감소 및 높은 정확성, 높은 확장성이라는 장점은 큰 역할을 할 것이라 생각합니다. 

또한 변경 사항에 대한 추적의 용이성, 롤백 가능성에 따른 높은 안정성을 갖는 IaC는 인프라 확장 과정에서의 문제 발생 시 빠른 대응이 가능해 높은 안정성 확보라는 팀 목표에 도달할 수 있을 거라 생각합니다. 

이와 같은 이유로 IaC 도입은 우리 서비스의 2차 출시 목적 달성을 위해 필요한 도구로 판단하여 이를 사용하기로 결정했습니다. 

### 3. IaC 툴 비교 및 Terraform 선택 근거

8개의 아티클에서 6번 이상 소개된 6개의 툴을 비교 분석한 결과 아래와 같습니다. 

```markdown
Terraform
- 상태(State) 기반의 선언형 IaC 도구로 인프라를 코드로 정의하고 현재 상태와 목표 상태의 차이를 계산해 변경 사항 적용.
- AWS, Azure, GCP 등 대부분의 주요 클라우드를 지원해 멀티 클라우드 환경에 적합.
- 풍부한 Provider 생태계와 높은 시장 점유율로 사실상 IaC 표준으로 인식됨.
- 상태 파일(tfstate)을 통해 재현성과 변경 이력을 관리할 수 있어 운영 안정성이 높다.
- HCL 언어 사용.

Pulumi
- TypeScript, Python, Go 등 일반 프로그래밍 언어를 사용해 인프라를 정의하는 코드 기반 선언형 IaC 도구.
- 반복문, 조건문, 함수 등 언어의 표현 방식을 그대로 활용해 복잡한 인프라 로직 작성에 유리.
- Terraform과 마찬가지로 멀티 클라우드 지원
- 개발자 친화적인 경험(DX)가 우수.
- Terraform에 비해 레퍼런스와 채용 시장 성숙도는 상대적으로 낮은 편.
- Pulumi State 사용 상태 관리. 

Crossplane
- Kubernetes 기반의 IaC 도구로 인프라 리소스를 Kubernetes CRD(Custom Resource Definition)로 관리.
- 클러스터 내부의 etcd를 상태 저장소로 사용해 Kubernetes-native한 방식의 인프라 관리를 가능하게 한다.
- GitOps 및 플랫폼 엔지니어링 환경과 잘 맞음.
- Kubernetes를 전제로 해 일반적인 IaC 도입 환경에서는 진입 장벽이 존재한다.
- 선언형 도구이며 YAML 파일 사용.

Ansible
- YAML 기반의 Playbook을 통해 작업 절차를 순차적으로 실행하는 명령형 자동화 도구.
- 서버 설정, 패키지 설치, 운영 자동화에 강점을 가짐.
- 에이전트리스 구조로 사용이 간편.
- 상태(State)를 관리하지 않기 때문에 순수 IaC 도구로는 한계가 있음.
- 인프라 정의 단계 보다는 IaC 이후 단계의 운영 자동화 용도로 주로 활용됨.

AWS CloudFormation
- AWS에서 제공하는 네이티브 IaC 도구로, AWS 리소스를 선언적으로 관리 가능.
- AWS 내부 상태 관리와 통합되어 있어 안정성과 일관성이 높은 편이다.
- AWS 전용 도구이기 때문에 멀티 클라우드 환경에는 적합하지 않다.
- 클라우드 종속성을 감수할 수 있는 경우에만 선택지가 된다.
- JSON, YAML 사용. 

Azure Resource Manager (ARM)
- Azure 리소스를 JSON 또는 Bicep 템플릿으로 정의하는 선언형 Azure 네이티브 IaC 도구.
- Azure 플랫폼과의 통합성은 높지만, AWS CloudFormation과 마찬가지로 특정 CSP에 종속됨.
- 멀티 클라우드 전략을 고려하는 환경에서는 확장성이 제한적.
- Azure 중심의 조직에서만 메인 IaC 도구로 의미를 가진다. 
```

조사한 6개의 툴 중 Azure 사에 종속되는 ARM(Azure Resource Manager)를 제외하고 총 5개의 툴의 특징을 비교 분석한 결과는 다음과 같습니다. 

| 구분 | Terraform | Pulumi | Crossplane | Ansible | AWS CloudFormation |
| --- | --- | --- | --- | --- | --- |
| 상태 관리  | O | O | O | X | O |
| 변경 계획 가시성  | 매우 높음 | 높음 | 중간 | 중간 | 높음 |
| Kubernetes 친화성 | 중간 | 중간 | **매우 높음** | 중간 | 낮음 |
| 개발자 경험(DX) | 중간 | **매우 좋음** | 중간 | 보통 | 낮음 |
| 생태계/표준성 | **매우 높음** | 높음 | 중간 | 높음 | 높음 |
| 대표 사용 맥락 | 범용 IaC 표준 | 코드 중심 IaC | K8s 플랫폼 IaC | 운영 자동화 | AWS 한정 IaC |

빠른 도입과 원만한 에러 해결을 위해 생태계의 성숙도를 중점적으로 보았으며 상태 관리 기능이 있어 작성된 파일 내용과 구축한 결과물을 비교하며 작업을 진행하고 변경 계획 가시성이 좋아 구축 전 미리보기로 확인할 수 있기를 기대했습니다. 또한 현재 팀은 k8s 기반 작업 단계가 아니며 AWS 기반으로 인프라를 구축, 변경해야 하는 상황임을 인지했습니다. 이를 종합해 판단한 결과 Terraform이 가장 우리 팀에 도입하기에 적합한 툴로 생각되어 이를 선택해 사용하기로 결정했습니다. 

### 4. IaC 설치 방법 및 사용

1. 테라폼 설치 및 자동 완성 설정

```yaml
$ brew tap hashicorp/tap

$ brew install hashicorp/tap/terraform

$ terraform -help

$ terraform -install-autocomplete
```

1. awscli 설치

```yaml
$ brew install awscli

$ aws --version
```

1. IAM 계정 생성
- AdministratorAccess 권한 (실무에서는 직접 정책 넣어 권한 한정되는 role 만들어 사용하는 게 맞다)
- 액세스 키 발급
1. 자격증명 설정 

```yaml
$ aws configure

AWS Access Key ID [None]:
AWS Secret Access Key [None]:
Default region name [None]: ap-northeast-2
Default output format [None]: json

```

1. provider 설정 tf 파일 생성, 작성(provider.tf)

예)

```yaml
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
  region = "us-east-1"
}

# Create a VPC
resource "aws_vpc" "example" {
  cidr_block = "10.0.0.0/16"
}
```

1. terraform 프로젝트 초기화 설정

```yaml
$ terraform init
```

1. tf 파일들 작성 

예)

```yaml
# Create a new instance of the latest Ubuntu 14.04 on an
# t2.micro node with an AWS Tag naming it "HelloWorld"
provider "aws" {
  region = "us-west-2"
}

data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-trusty-14.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"] # Canonical
}

resource "aws_instance" "web" {
  ami           = "${data.aws_ami.ubuntu.id}"
  instance_type = "t2.micro"

  tags = {
    Name = "HelloWorld"
  }
}
```

```hcl
# terraform.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.28.0"
    }
  }

  required_version = ">= 1.14.3"
}

```

1. 변경사항 검토

```yaml
$ terraform plan
```

1. 인프라 적용 

```yaml
$ terraform apply 
```

[이미 생성된 인스턴스 서브넷을 바꾸는게 가능한가?](https://www.notion.so/2f301fb5bc3480749900e708612d937e?pvs=21)

terraform.tf

[11-team-service-cloud/terraform/provider.tf at feature/terraform · 100-hours-a-week/11-team-service-cloud](https://github.com/100-hours-a-week/11-team-service-cloud/blob/feature/terraform/terraform/provider.tf)

## 5. User Data 작성 관련 사항

### 여러개의 인프라 구성 스크립트 파일을 한줄로 실행하여 서버 환경을 구성하기 위한 고민

빅뱅 배포를 위해 처음에는 서버 환경 구성, 빌드, 배포를 하나의 스크립트 파일에서 실행하도록 구현했습니다. 이후 환경 구성, DB 셋팅, 소스 코드 셋팅으로 분리했지만, 스크립트가 복잡해지고 하드코딩된 값들로 인해 서버에서 직접 파일을 수정해야 하는 불편함이 있었습니다.

**Makefile을 통한 스크립트 진입점 단일화**

- Makefile을 모든 명령의 단일 진입점으로 사용
- 복잡한 스크립트 경로를 외울 필요 없이 make xxx로 통일

**스크립트 구조 분리**

```bash
scripts/                                                                                                                                                                           
  ├── setup/          # 환경 구성 (1회성)                                                                                                                                            
  │   ├── install/    # 패키지 설치                                                                                                                                                  
  │   └── config/     # 설정 적용                                                                                                                                                    
  └── deploy/         # 배포 (반복 실행)                                                                                                                                             
```

하나의 스크립트를 역할별로 분리하여 상황에 맞게 재사용할 수 있도록 개선했습니다. 

**환경변수 중앙 관리** 

.env 파일로 버전, DB 정보, S3 경로 등 모든 설정값을 관리하여 하드코딩 문제를 해결했습니다.