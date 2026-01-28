<p>본 문서는 CI와 CD 작업의 전체 흐름도, 프론트엔드, 백엔드, 인공지능 각 레포지토리의 파이프라인 다이어그램, 그리고 구현 코드로 구성됩니다.</p>
<h2>1. CI 파이프라인</h2>
<p>사용하는 CI 도구는 Github Actions로, 깃헙 레포지토리에 PR이 생성되는 때를 트리거 시점으로 하여 CI가 구동됩니다. 빌드, 단위/통합 테스트, 정적 분석의 일련의 과정을 거친 후 빌드 산출물/코드 스냅샷이 Github Artifact 혹은 S3에 저장, 아카이빙됩니다.</p>
<p>CI 전체 파이프라인 다이어그램 <strong>(구현 전)</strong></p>
<p><img src="attachment:d343b925-d39d-4c1c-88d8-789f0090c118:ci-cd.drawio_1.png" alt="ci-cd.drawio_1.png"></p>
<p>CI 전체 파이프라인 다이어그램 <strong>(구현 후)</strong></p>
<p><img src="attachment:490ac8d1-505c-458d-9ad4-d69f91819bfc:ci-cd-ci.drawio_1.png" alt="ci-cd-ci.drawio_1.png"></p>
<p>배포방식을 통일화 하기 위한 아티팩트 저장소 변경</p>
<ul>
<li>
<p><strong>아티팩트 저장소 변경</strong></p>
<h3>변경 배경</h3>

구분 | 기존 방식 | 문제점
-- | -- | --
main | S3에서 아티팩트 다운로드 | 브랜치별 배포 방식 불일치
develop | GitHub Artifacts → SCP 전송 | 관리 복잡성 증가


<p>모든 빌드 결과물을 S3에 업로드하는 것으로 통일했습니다. main 브랜치의 빌드 결과물은 <code>/releases/{version}/be-0.0.1.jar</code> 경로에 영구 보관되며, develop 브랜치의 빌드 결과물은 <code>/snapshot/{version}/be-0.0.1-SNAPSHOT.jar</code> 경로에 저장되어 릴리즈와 스냅샷이 명확히 구분됩니다.</p>
<p>S3에 수명 주기 규칙 추가로  <code>snapshots/</code>  하위 디렉토리에 30일이 지나면 삭제되도록 규칙을 추가하였습니다.</p>
</li>
</ul>
<p><strong>리소스 효율성을 위한 path-ignore 추가</strong></p>
<ul>
<li>
<p><code>paths-ignore</code> 추가 → md, .github, .git 파일 변경 시 빌드 스킵</p>
<p><code>paths-ignore</code>를 사용하여 문서(<code>**.md</code>)나 설정 파일 변경 시 불필요한 빌드를 방지하였습니다. 기능적 변경이 없을 때 불필요하게 리소스가 사용되는 것을 고려하였습니다.</p>
</li>
</ul>
<p><strong>브랜치별 테스트 범위 분리</strong></p>
<ul>
<li><code>develop</code>: 단위 테스트 실행.</li>
<li><code>main</code>: 통합 테스트(<code>integrationTest</code>) 실행.</li>
</ul>
<p><strong>분리 배경</strong></p>
<p>통합 테스트는 외부 의존성(DB, 외부 API 등)을 포함하여 단위 테스트보다 실행 시간이 길고 리소스 소모가 큽니다. develop 브랜치에서는 빠른 피드백 루프를 통해 개발 생산성을 확보하고, main 브랜치 병합 시점에 통합 테스트를 수행하여 배포 전 전체 시스템의 안정성을 검증합니다.</p>
<h3>1-1. CI 파이프라인 구현 - Frontend</h3>
<p><img src="attachment:5656a0ea-0b11-472b-8bd8-16bea84895f5:fe-ci.webp" alt="fe-ci.webp"></p>
<p>프론트엔드는 테스트 단계에서 smoke test를 진행하고 정적 분석 단계에서는 eslint와 prettier를 사용합니다.</p>
<ul>
<li>
<p>workflow</p>
<pre><code class="language-yaml">name: Frontend CI

on:
  workflow_dispatch: # 수동 실행
  pull_request:
    branches: [ develop, main ]
    types: [ opened, synchronize, reopened ]
    paths-ignore:
      - &quot;**.md&quot; # 문서 변경 무시
      - &quot;.github/**&quot; # 워크플로우 변경 무시
      - &quot;.git*&quot; # Git 설정 변경 무시

permissions:
  id-token: write
  contents: write
  actions: read

jobs:
  # ----------------------------
  # 1. Build (테스트 제외)
  # ----------------------------
  build:
    name: Build
    runs-on: ubuntu-latest
    outputs:
      artifact_name: ${{ steps.meta.outputs.artifact_name }}
      build_dir: ${{ steps.meta.outputs.build_dir }}
      version: ${{ steps.meta.outputs.version }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: &quot;24&quot;
          cache: &quot;npm&quot;
          cache-dependency-path: package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Set metadata (artifact name / dir / version)
        id: meta
        run: |
          BUILD_DIR=&quot;dist&quot;
          VERSION=$(node -p &quot;require('./package.json').version&quot;)
          ARTIFACT_NAME=&quot;fe-${VERSION}-${GITHUB_SHA::7}&quot;

          echo &quot;build_dir=$BUILD_DIR&quot; &gt;&gt; $GITHUB_OUTPUT
          echo &quot;version=$VERSION&quot; &gt;&gt; $GITHUB_OUTPUT
          echo &quot;artifact_name=$ARTIFACT_NAME&quot; &gt;&gt; $GITHUB_OUTPUT

      - name: Upload build output
        uses: actions/upload-artifact@v4
        with:
          name: ${{ steps.meta.outputs.artifact_name }}
          path: ${{ steps.meta.outputs.build_dir }}/**
          retention-days: 1

  # ----------------------------
  # 2. Test
  # ----------------------------
  test:
    name: Test
    runs-on: ubuntu-latest
    needs: build
    if: ${{ github.base_ref != 'main' }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: &quot;lts/*&quot;
          cache: &quot;npm&quot;
          cache-dependency-path: package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Integration/Smoke tests (develop)
        if: ${{ github.base_ref == 'develop' }}
        run: npm run test:integration

  # ----------------------------
  # 3. Static Analysis (Lint/Format)
  # ----------------------------
  static_analysis:
    name: Static Analysis
    runs-on: ubuntu-latest
    needs: test
    if: ${{ github.base_ref == 'develop' }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: &quot;lts/*&quot;
          cache: &quot;npm&quot;
          cache-dependency-path: package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: ESLint
        run: npm run lint

      - name: Prettier check
        run: npm run format:check

  # ----------------------------
  # 4. develop -&gt; S3 Archive (develop)
  # ----------------------------
  snapshot_archive:
    name: Archive to S3
    runs-on: ubuntu-latest
    needs: [build, test, static_analysis]
    if: github.base_ref == 'develop'

    steps:
      - name: Set meta
        id: meta
        run: |
          echo &quot;timestamp=$(TZ='Asia/Seoul' date +'%Y%m%d-%H%M%S')&quot; &gt;&gt; $GITHUB_OUTPUT

      - name: Download dist
        uses: actions/download-artifact@v4
        with:
          name: ${{ needs.build.outputs.artifact_name }}
          path: artifact

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      - name: List dist
        run: ls -la artifact &amp;&amp; find artifact -maxdepth 2 -type f | head

      - name: Upload dist to S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: snapshots/frontend
        run: |
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }}/${{ steps.meta.outputs.timestamp }} \\
            --recursive

          # latest 폴더에 덮어쓰기 (최신 스냅샷)
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/latest/ \\
            --recursive

  # ----------------------------
  # 5. Main -&gt; S3 Archive (main)
  # ----------------------------
  main_archive:
    name: Archive to S3
    runs-on: ubuntu-latest
    needs: [build, test]
    if: github.base_ref == 'main'

    steps:
      - name: Download dist
        uses: actions/download-artifact@v4
        with:
          name: ${{ needs.build.outputs.artifact_name }}
          path: artifact

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      - name: List dist
        run: ls -la artifact &amp;&amp; find artifact -maxdepth 2 -type f | head

      - name: Upload dist to S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: releases/frontend
        run: |
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }} \\
            --recursive

          # latest 폴더에 덮어쓰기 (최신 스냅샷)
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/latest/ \\
            --recursive
</code></pre>
</li>
</ul>
<h3>1-2. CI 파이프라인 구현 - Backend</h3>
<p><img src="attachment:e2a3297e-52e6-4a43-82f9-7ad93e5b23cf:be-ci.webp" alt="be-ci.webp"></p>
<p>백엔드 레포지토리 코드는 Junit을 사용해 테스트를 진행하고 Sonar Cloud를 사용해 정적 분석을 진행합니다.</p>
<ul>
<li>
<p>workflow</p>
<pre><code class="language-yaml"># Backend

name: Backend CI

on:
  pull_request:
    branches: [develop, main]
    types: [opened, synchronize, reopened]
  workflow_dispatch:

permissions:
  id-token: write # required to get OIDC token
  contents: read # required to check out repository content

jobs:
  # ----------------------------
  # 1. Build (테스트 제외)
  # ----------------------------
  build:
    name: Build
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew

      - name: Setup java
        uses: actions/setup-java@v4
        with:
          distribution: &quot;temurin&quot;
          java-version: &quot;21&quot;
          cache: gradle

      - name: Build (no test)
        run: ./gradlew build -x test

      - name: Upload jar (temporary for downstream job)
        uses: actions/upload-artifact@v4
        with:
          name: be-jar
          path: build/libs/*.jar
          retention-days: 1

  # ----------------------------
  # 2. Test
  # ----------------------------
  test:
    name: Test (unit/integration)
    runs-on: ubuntu-latest
    needs: build

    steps:
      - uses: actions/checkout@v4

      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew

      - name: Setup java
        uses: actions/setup-java@v4
        with:
          distribution: &quot;temurin&quot;
          java-version: &quot;21&quot;
          cache: gradle

      - name: test (develop)
        if: ${{ github.base_ref == 'develop' }}
        env:
          SPRING_PROFILES_ACTIVE: ${{ vars.SPRING_PROFILES_ACTIVE_TEST }}
        run: ./gradlew test

      - name: Integration test + JaCoCo (main)
        if: ${{ github.base_ref == 'main' }}
        env:
          COVERAGE_MIN: ${{ vars.COVERAGE_MIN }}
          SPRING_PROFILES_ACTIVE: ${{ vars.SPRING_PROFILES_ACTIVE_TEST }}
        run: ./gradlew integrationTest jacocoTestReport jacocoTestCoverageVerification -PCOVERAGE_MIN=${{ env.COVERAGE_MIN }}

  # ----------------------------
  # 3. Static Analysis
  # ----------------------------
  static_analysis:
    name: Static Analysis (Sonar Cloud)
    runs-on: ubuntu-latest
    needs: test
    if: ${{ github.base_ref == 'develop' }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup java
        uses: actions/setup-java@v4
        with:
          distribution: &quot;temurin&quot;
          java-version: &quot;21&quot;
          cache: gradle

      - name: Cache SonarQube packages
        uses: actions/cache@v4
        with:
          path: ~/.sonar/cache
          key: ${{ runner.os }}-sonar
          restore-keys: ${{ runner.os }}-sonar

      - name: Sonar Cloud scan
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: ./gradlew build -x test sonar --info

  # ----------------------------
  # 4. Artifacts (develop)
  # ----------------------------
  artifacts:
    name: Upload Verified Artifact (develop)
    runs-on: ubuntu-latest
    needs: [build, test, static_analysis]
    if: ${{ github.base_ref == 'develop' }}

    steps:
      - name: Download built jar
        uses: actions/download-artifact@v4
        with:
          name: be-jar
          path: artifact

      - name: Upload jar
        uses: actions/upload-artifact@v4
        with:
          name: verified-be-jar
          path: artifact/*.jar
          retention-days: 90

  # ----------------------------
  # 5. Main → S3 Archive
  # ----------------------------
  main_archive:
    name: Archive release to S3
    runs-on: ubuntu-latest
    needs: build
    if: ${{ github.base_ref == 'main' }}

    steps:
      - name: Set meta
        id: meta
        run: |
          echo &quot;timestamp=$(date -u +'%Y%m%d-%H%M%S')&quot; &gt;&gt; $GITHUB_OUTPUT

      - name: Download built jar
        uses: actions/download-artifact@v4
        with:
          name: be-jar
          path: artifact

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      - name: List artifact
        run: ls -la artifact &amp;&amp; find artifact -maxdepth 2 -type f

      - name: Upload jar to S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: releases/backend
        run: |
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/${{ steps.meta.outputs.timestamp }} \\
            --recursive \\
            --exclude &quot;*&quot; \\
            --include &quot;*.jar&quot;
</code></pre>
</li>
</ul>
<h3>1-3. CI 파이프라인 구현 - AI</h3>
<p><img src="attachment:620b1a92-055a-469c-9515-2dd31d19a586:ai-ci.webp" alt="ai-ci.webp"></p>
<p>인공지능 레포지토리 코드는 pytest를 통해 테스트를 진행하고 Ruff, Black, Mypy를 사용해 정적 분석을 진행합니다.</p>
<ul>
<li>
<p>workflow</p>
<pre><code class="language-yaml">name: FastAPI CI

on:
  workflow_dispatch: # 수동 실행
  pull_request:
    branches: [develop, main]
    types: [opened, synchronize, reopened]
    paths-ignore:
      - &quot;**.md&quot; # 문서 변경 무시
      - &quot;.github/**&quot; # 워크플로우 변경 무시
      - &quot;.git*&quot; # Git 설정 변경 무시

permissions:
  id-token: write # required to get OIDC token
  contents: read # required to check out repository content

jobs:
  # ----------------------------
  # 1. Build
  # ----------------------------
  build:
    name: Build
    runs-on: ubuntu-latest
    outputs:
      artifact_name: ${{ steps.meta.outputs.artifact_name }}
      version: ${{ steps.meta.outputs.version }}

    steps:
      - uses: actions/checkout@v4

      - name: Install uv and Python
        uses: astral-sh/setup-uv@v5
        with:
          python-version: &quot;3.11&quot;
          enable-cache: true

      - name: Install dependencies
        run: uv sync --frozen

      - name: Import Check
        run: uv run python -c &quot;import api.main&quot;

      - name: Set metadata (artifact name / version)
        id: meta
        run: |
          VERSION=$(python -c &quot;import tomllib; print(tomllib.load(open('pyproject.toml','rb'))['project']['version'])&quot;)
          ARTIFACT_NAME=&quot;ai-${VERSION}-${GITHUB_SHA::7}&quot;

          echo &quot;version=$VERSION&quot; &gt;&gt; $GITHUB_OUTPUT
          echo &quot;artifact_name=$ARTIFACT_NAME&quot; &gt;&gt; $GITHUB_OUTPUT

      - name: Upload source snapshot (temporary for downstream job)
        uses: actions/upload-artifact@v4
        with:
          name: ${{ steps.meta.outputs.artifact_name }}
          path: |
            api/**
            shared/**
            pipelines/**
            **/*.py
            pyproject.toml
            uv.lock
            pytest.ini
            README.md
          retention-days: 1

  # ----------------------------
  # 2. Test
  # ----------------------------
  test:
    name: Test
    runs-on: ubuntu-latest
    needs: build

    steps:
      - uses: actions/checkout@v4

      - name: Install uv and Python
        uses: astral-sh/setup-uv@v5
        with:
          python-version: &quot;3.11&quot;
          enable-cache: true

      - name: Install dependencies
        run: uv sync --frozen

      - name: Smoke tests (develop)
        if: ${{ github.base_ref == 'develop' }}
        run: uv run pytest

  # ----------------------------
  # 3. Static Analysis
  # ----------------------------
  static_analysis:
    name: Static Analysis
    runs-on: ubuntu-latest
    needs: test
    if: ${{ github.base_ref == 'develop' }}

    steps:
      - uses: actions/checkout@v4

      - name: Install uv and Python
        uses: astral-sh/setup-uv@v5
        with:
          python-version: &quot;3.11&quot;
          enable-cache: true

      - name: Install dependencies
        run: uv sync --frozen

      - name: Ruff (lint)
        run: uv run ruff check .

      - name: Black (format check)
        run: uv run black --check .

      - name: MyPy (type check)
        run: uv run mypy .
        continue-on-error: true

  # ----------------------------
  # 4. Main -&gt; S3 Release Archive (develop)
  # ----------------------------
  snapshot_archive:
    name: Archive to S3
    runs-on: ubuntu-latest
    needs: [build, test, static_analysis]
    if: ${{ github.base_ref == 'develop' }}

    steps:
      - name: Set meta
        id: meta
        run: |
          echo &quot;timestamp=$(TZ='Asia/Seoul' date -u +'%Y%m%d-%H%M%S')&quot; &gt;&gt; $GITHUB_OUTPUT

      - name: Download built artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ needs.build.outputs.artifact_name }}
          path: artifact

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      - name: Upload snapshot to S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: snapshots/ai
        run: |
          # 타임스탬프 폴더에 저장 (빌드 히스토리)
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }}/${{ steps.meta.outputs.timestamp }}/ \\
            --recursive

          # latest 폴더에 덮어쓰기 (최신 스냅샷)
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/latest/ \\
            --recursive

  # -----------------------------------
  # 5. Main -&gt; S3 Release Archive (main)
  # -------------------------------------
  release_archive:
    name: Archive release to S3
    runs-on: ubuntu-latest
    needs: [build, test]
    if: ${{ github.base_ref == 'main' }}

    steps:
      - name: Download built artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ needs.build.outputs.artifact_name }}
          path: artifact

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2
      
      - name: Upload release to S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: releases/ai
        run: |
          # 버전 폴더에 저장 (버전당 하나)
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }}/ \\
            --recursive

          # latest 폴더에 덮어쓰기 (최신 릴리즈)
          aws s3 cp artifact/ \\
            s3://$BUCKET/$PREFIX/latest/ \\
            --recursive
</code></pre>
</li>
</ul>
<h2>2. CD 파이프라인</h2>
<p><img src="attachment:6a5168a6-cd08-4361-b0ae-f211841a3adc:ci-cd%E1%84%91%E1%85%A1%E1%84%8B%E1%85%B5%E1%84%91%E1%85%B3%E1%84%85%E1%85%A1%E1%84%8B%E1%85%B5%E1%86%AB-cd.drawio_(1).png" alt="ci-cd파이프라인-cd.drawio (1).png"></p>
<h3>2-1. 인스턴스 추가 세팅 사항</h3>
<p>릴리즈 배포물을 다운로드 하는 단계에서, EC2의 S3 접근 권한이 필요하여 아래 두 단계를 추가로 진행했습니다.</p>
<ul>
<li>EC2에 S3 읽기 권한 IAM role 부여</li>
<li>인스턴스에 aws cli 설치</li>
</ul>
<pre><code class="language-bash">$ sudo apt update
$ sudo apt install unzip -y

$ curl &quot;&lt;https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip&gt;&quot; -o &quot;awscliv2.zip&quot;
$ unzip awscliv2.zip

$ sudo ./aws/install
$ ./aws/install -i /usr/local/aws-cli -b /usr/local/bin

$ aws --version
</code></pre>
<p>위 단계를 포함하도록 전체 세팅 스크립트를 수정한 결과물은 아래와 같습니다.</p>
<ul>
<li>
<p>전체 세팅 파일 수정본</p>
<pre><code class="language-bash">#!/bin/bash

# 변수 설정 (수정 필요)
FRONTEND_REPO=&quot;&lt;https://github.com/100-hours-a-week/11-team-service-fe&gt;&quot;
BACKEND_REPO=&quot;&lt;https://github.com/100-hours-a-week/11-team-service-be&gt;&quot;
FASTAPI_REPO=&quot;&lt;https://github.com/100-hours-a-week/11-team-service-ai&gt;&quot;
DB_SCHEMA=&quot;service_db&quot;
DB_PASSWORD=&quot;Qwerty123456!&quot;

# JDK, Node, Python 버전
JDK_VERSION=&quot;21&quot;
NODE_VERSION=&quot;22&quot;
PYTHON_VERSION=&quot;3.11&quot;

sleep 1 # 잠시 대기
echo &quot;=== 패키지 업데이트 ===&quot;
sudo add-apt-repository ppa:deadsnakes/ppa -y # Python 3.11 버전 설치를 위해 추가.
sudo apt update
sudo apt upgrade -y

sleep 1 # 잠시 대기
echo &quot;=== unzip 설치 ===&quot;
sudo apt install unzip -y

sleep 1 # 잠시 대기
echo &quot;=== aws-cli 설치 ===&quot;
curl &quot;&lt;https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip&gt;&quot; -o &quot;awscliv2.zip&quot;
unzip awscliv2.zip
sudo ./aws/install
./aws/install -i /usr/local/aws-cli -b /usr/local/bin
aws --version

sleep 1 # 잠시 대기
echo &quot;=== Git 설치 ===&quot;
sudo apt install git -y

sleep 3 # 잠시 대기
echo &quot;=== 프로젝트 클론 ===&quot;
cd /home/ubuntu
git clone ${FRONTEND_REPO} frontend
git clone ${BACKEND_REPO} backend
git clone ${FASTAPI_REPO} fastAPI

sleep 1 # 잠시 대기
echo &quot;=== Nginx 설치 ===&quot;
sudo apt install nginx -y

sleep 1 # 잠시 대기
echo &quot;=== Java 설치 ===&quot;
sudo apt install openjdk-${JDK_VERSION}-jdk -y

sleep 1 # 잠시 대기
echo &quot;=== Node.js 설치 ===&quot;
curl -fsSL &lt;https://deb.nodesource.com/setup_${NODE_VERSION}.x&gt; | sudo -E bash -
sudo apt install nodejs -y

sleep 1 # 잠시 대기
echo &quot;=== Python 설치 ===&quot;
sudo apt install python${PYTHON_VERSION} python3-pip python3-venv -y

sleep 1 # 잠시 대기
echo &quot;=== MySQL 설치 및 실행 ===&quot;
sudo apt install mysql-server -y
sudo systemctl enable mysql
sudo systemctl start mysql

echo &quot;=== MySQL 초기 세팅 ===&quot;
sleep 10  # MySQL 서버 완전 시작 대기

sudo mysql &lt;&lt;EOF
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '${DB_PASSWORD}';
FLUSH PRIVILEGES;
CREATE DATABASE ${DB_SCHEMA};
EOF

sleep 1 # 잠시 대기
echo &quot;=== 환경 변수 파일 작성 ===&quot;
cd /home/ubuntu
cat &lt;&lt; EOF &gt; .env
export DB_HOST=localhost
export DB_PORT=3306
export DB_NAME=${DB_SCHEMA}
export DB_PASSWORD=${DB_PASSWORD}
EOF

echo &quot;=== 환경 변수 적용 ===&quot;
set -a
source .env
set +a

echo &quot;=== 환경 세팅 완료 ===&quot;
</code></pre>
</li>
</ul>
<h3>2-2. CD 파이프라인 구현 - Frontend</h3>
<p><img src="attachment:6a669180-0115-4d90-aff9-e22a8bffb30e:fe-cd.webp" alt="fe-cd.webp"></p>
<ul>
<li>
<p>workflow</p>
<pre><code class="language-yaml">name: Frontend CD

on:
  workflow_run:
    workflows: [&quot;Frontend CI&quot;]
    types: [completed]
    branches: [develop]

permissions:
  id-token: write
  contents: read
  actions: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      # ----------------------------
      # 1. AWS 인증
      # ----------------------------
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2

      # ----------------------------
      # 2. S3에서 최신 dist 다운로드
      # ----------------------------
      - name: Download artifact from S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: releases/frontend
        run: |
          rm -rf ./dist
          mkdir -p ./dist

          # latest 폴더에서 dist 동기화
          aws s3 cp &quot;s3://$BUCKET/$PREFIX/latest/&quot; ./dist/ --recursive

          echo &quot;Downloaded from s3://$BUCKET/$PREFIX/latest/&quot;
          ls -la ./dist | head

      - name: Prepare release name
        id: meta
        run: echo &quot;release=$(TZ='Asia/Seoul' date -u +'%Y%m%d-%H%M%S')&quot; &gt;&gt; $GITHUB_OUTPUT
      
      # ----------------------------
      # 3. 서버로 배포
      # ----------------------------
      - name: Deploy dist to server
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            set -e
            echo &quot;=== Frontend Deploy Start ===&quot;

            TARGET_DIR=&quot;/home/ubuntu/frontend&quot;
            BACKUP_DIR=&quot;/home/ubuntu/frontend_backup&quot;

            # 백업 (롤백 대비)
            rm -rf $BACKUP_DIR
            if [ -d &quot;$TARGET_DIR&quot; ]; then
              cp -r $TARGET_DIR $BACKUP_DIR
              echo &quot;Backup completed&quot;
            fi

            # 기존 파일 제거
            rm -rf $TARGET_DIR
            mkdir -p $TARGET_DIR

      # ----------------------------
      # 4. dist 업로드
      # ----------------------------
      - name: Upload dist files
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          source: &quot;dist/**&quot;
          target: &quot;/home/ubuntu/frontend&quot;
          strip_components: 1
      
      # ----------------------------
      # 5. Nginx Reload
      # ----------------------------
      - name: Reload nginx
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            sudo nginx -t
            sudo systemctl reload nginx
            echo &quot;Nginx reloaded&quot;

      # ----------------------------
      # 6. Health Check
      # ----------------------------
      - name: Health check
        id: health_check
        uses: appleboy/ssh-action@master
        continue-on-error: true
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            echo &quot;Waiting for frontend to be available...&quot;
            sleep 10

            if curl -sf &lt;http://localhost&gt; &gt; /dev/null; then
              echo &quot;Health check success&quot;
              exit 0
            fi

            echo &quot;Health check failed&quot;
            exit 1

      # ----------------------------
      # 7. Rollback
      # ----------------------------
      - name: Rollback on failure
        if: steps.health_check.outcome == 'failure'
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            TARGET_DIR=&quot;/home/ubuntu/frontend&quot;
            BACKUP_DIR=&quot;/home/ubuntu/frontend_backup&quot;

            if [ -d &quot;$BACKUP_DIR&quot; ]; then
              rm -rf $TARGET_DIR
              mv $BACKUP_DIR $TARGET_DIR
              sudo systemctl reload nginx
              echo &quot;Rollback completed&quot;
            else
              echo &quot;Rollback failed: no backup&quot;
              exit 1
            fi
      
      # ----------------------------
      # 8. Discord 알림
      # ----------------------------
      - name: Notify Discord - Success
        if: success()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: success
          title: &quot;🚀 프론트엔드 배포 성공&quot;
          description: &quot;Frontend dist 배포 완료&quot;

      - name: Notify Discord - Failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: &quot;🚨 프론트엔드 배포 실패&quot;
          description: &quot;Frontend dist 배포 중 오류 발생&quot;
</code></pre>
</li>
</ul>
<h3>2-3. CD 파이프라인 구현 - Backend</h3>
<p><img src="attachment:e29579c6-49fc-4c4f-accb-1cb01e52aabb:be-cd.webp" alt="be-cd.webp"></p>
<ul>
<li>
<p>workflow</p>
<pre><code class="language-yaml">name: Backend CD

on:
  workflow_run:
    workflows: [&quot;Backend CI&quot;]
    types: [completed]
    branches: [develop]
  workflow_dispatch: # 수동 실행

permissions:
  id-token: write # AWS OIDC 인증에 필요
  contents: read
  actions: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      - name: Get timestamp (UTC)
        id: timestamp
        run: echo &quot;timestamp=$(date -u +'%Y%m%d-%H%M%S')&quot; &gt;&gt; $GITHUB_OUTPUT

      - name: Deploy from S3 and Execute
        uses: appleboy/ssh-action@master
        env:
          RELEASE_BUCKET: ${{ secrets.RELEASE_BUCKET }}
          TIMESTAMP: ${{ steps.timestamp.outputs.timestamp }}
          DB_PORT: ${{ secrets.DB_PORT }}
          DB_SCHEMA: ${{ secrets.DB_SCHEMA }}
          DB_USER: ${{ secrets.DB_USER }}
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          envs: RELEASE_BUCKET,TIMESTAMP,DB_PORT,DB_SCHEMA,DB_USER,DB_PASSWORD
          script: |
            cd /home/ubuntu/backend

            # S3에서 최신 버전 찾기
            LATEST_VERSION=$(aws s3 ls s3://$RELEASE_BUCKET/releases/backend/ | sort | tail -1 | awk '{print $2}' | tr -d '/')
            echo &quot;최신 버전: $LATEST_VERSION&quot;

            # S3에서 jar 다운로드 (plain.jar 제외)
            NEW_JAR=&quot;app-$TIMESTAMP.jar&quot;
            aws s3 cp s3://$RELEASE_BUCKET/releases/backend/$LATEST_VERSION/ ./ --recursive --exclude &quot;*&quot; --include &quot;*.jar&quot; --exclude &quot;*-plain.jar&quot;

            # 다운로드한 jar 파일 이름 변경 (plain 제외)
            DOWNLOADED_JAR=$(ls -t *.jar 2&gt;/dev/null | grep -v &quot;^app-&quot; | grep -v &quot;plain&quot; | head -n 1)
            if [ -n &quot;$DOWNLOADED_JAR&quot; ]; then
              mv &quot;$DOWNLOADED_JAR&quot; &quot;$NEW_JAR&quot;
              echo &quot;Renamed $DOWNLOADED_JAR to $NEW_JAR&quot;
            fi

            # 이전 버전 백업 (롤백용) - 새 jar 제외
            PREVIOUS_JAR=$(ls -t app-*.jar 2&gt;/dev/null | grep -v &quot;^$NEW_JAR$&quot; | head -n 1)
            echo &quot;PREVIOUS_JAR=$PREVIOUS_JAR&quot; &gt; .deploy_info

            # 기존 프로세스 종료 (PID 파일 사용)
            if [ -f backend.pid ]; then
              OLD_PID=$(cat backend.pid)
              if ps -p $OLD_PID &gt; /dev/null 2&gt;&amp;1; then
                kill $OLD_PID || true
                echo &quot;기존 프로세스 종료: PID $OLD_PID&quot;
                sleep 3
              fi
              rm -f backend.pid
            fi

            # 새 버전 실행
            DB_PORT=$DB_PORT DB_SCHEMA=$DB_SCHEMA DB_USER=$DB_USER DB_PASSWORD=$DB_PASSWORD \\
              nohup java -jar &quot;$NEW_JAR&quot; &gt; backend.log 2&gt;&amp;1 &amp;
            echo $! &gt; backend.pid
            echo &quot;새 버전 실행: $NEW_JAR (PID: $(cat backend.pid))&quot;

      - name: Health Check
        id: health_check
        uses: appleboy/ssh-action@master
        continue-on-error: true
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            echo &quot;Health Check 시작 (30초 대기)...&quot;
            sleep 30

            # 3회 재시도 (10초 간격)
            for i in 1 2 3; do
              echo &quot;Health Check 시도 $i/3&quot;
              if curl -sf &lt;http://localhost:8080/api/health&gt; &gt; /dev/null; then
                echo &quot;Health Check 성공&quot;
                exit 0
              fi
              sleep 10
            done

            echo &quot;Health Check 실패&quot;
            exit 1

      - name: Rollback on failure
        if: steps.health_check.outcome == 'failure'
        uses: appleboy/ssh-action@master
        env:
          DB_PORT: ${{ secrets.DB_PORT }}
          DB_SCHEMA: ${{ secrets.DB_SCHEMA }}
          DB_USER: ${{ secrets.DB_USER }}
          DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          envs: DB_PORT,DB_SCHEMA,DB_USER,DB_PASSWORD
          script: |
            cd /home/ubuntu/backend

            # 현재 프로세스 종료 (PID 파일 사용)
            if [ -f backend.pid ]; then
              OLD_PID=$(cat backend.pid)
              if ps -p $OLD_PID &gt; /dev/null 2&gt;&amp;1; then
                kill $OLD_PID || true
                sleep 3
              fi
              rm -f backend.pid
            fi

            # 이전 버전으로 롤백
            source .deploy_info
            if [ -n &quot;$PREVIOUS_JAR&quot; ] &amp;&amp; [ -f &quot;$PREVIOUS_JAR&quot; ]; then
              DB_PORT=$DB_PORT DB_SCHEMA=$DB_SCHEMA DB_USER=$DB_USER DB_PASSWORD=$DB_PASSWORD \\
                nohup java -jar &quot;$PREVIOUS_JAR&quot; &gt; backend.log 2&gt;&amp;1 &amp;
              echo $! &gt; backend.pid
              echo &quot;롤백 완료: $PREVIOUS_JAR (PID: $(cat backend.pid))&quot;
            else
              echo &quot;롤백 실패: 이전 버전 없음&quot;
              exit 1
            fi

      - name: Notify Discord - Success
        if: steps.health_check.outcome == 'success'
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: success
          title: &quot;🚀 백엔드 배포 성공&quot;
          description: &quot;app-${{ steps.timestamp.outputs.timestamp }}.jar&quot;

      - name: Notify Discord - Failure
        if: steps.health_check.outcome == 'failure'
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: &quot;🚨 백엔드 배포 실패&quot;
          description: &quot;app-${{ steps.timestamp.outputs.timestamp }}.jar 배포 실패&quot;

      - name: Fail workflow if health check failed
        if: steps.health_check.outcome == 'failure'
        run: exit 1
</code></pre>
</li>
</ul>
<h3>2-4. CD 파이프라인 구현 - AI</h3>
<p><img src="attachment:1a1f0a0f-6332-49a9-adf9-eaf620b18569:ai-cd.webp" alt="ai-cd.webp"></p>
<ul>
<li>
<p>workflow</p>
<pre><code class="language-yaml">name: FastAPI CD

on:
  workflow_run:
    workflows: [ &quot;FastAPI CI&quot; ]
    types: [ completed ]
    branches: [ develop ]

permissions:
  id-token: write
  contents: read
  actions: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      # ----------------------------
      # 1. AWS 인증
      # ----------------------------
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: ap-northeast-2
          
      # ----------------------------
      # 2. S3에서 최신 artifact 다운로드
      # ----------------------------
      - name: Download artifact from S3
        env:
          BUCKET: ${{ secrets.RELEASE_BUCKET }}
          PREFIX: releases/ai
        run: |
          rm -rf ./artifact
          mkdir -p ./artifact

          # latest 폴더에서 artifact 동기화
          aws s3 cp &quot;s3://$BUCKET/$PREFIX/latest/&quot; ./artifact/ --recursive

          echo &quot;Downloaded from s3://$BUCKET/$PREFIX/latest/&quot;
          ls -la ./artifact | head

      # ----------------------------
      # 3. 서버로 배포 (백업/롤백 대비)
      # ----------------------------
      - name: Prepare server directories (backup)
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            set -e
            echo &quot;=== FastAPI Deploy Start ===&quot;

            TARGET_DIR=&quot;/home/ubuntu/ai&quot;
            BACKUP_DIR=&quot;/home/ubuntu/ai_backup&quot;

            # 백업 (롤백 대비)
            rm -rf &quot;$BACKUP_DIR&quot;
            if [ -d &quot;$TARGET_DIR&quot; ]; then
              cp -r &quot;$TARGET_DIR&quot; &quot;$BACKUP_DIR&quot;
              echo &quot;Backup completed&quot;
            fi

            # 기존 파일 제거
            rm -rf &quot;$TARGET_DIR&quot;
            mkdir -p &quot;$TARGET_DIR&quot;

      - name: List AI files
        run: ls -la artifact &amp;&amp; find artifact -maxdepth 2 -type f | head

      # ----------------------------
      # 4. artifact 업로드
      # ----------------------------
      - name: Upload artifact files
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          source: &quot;artifact/**&quot;
          target: &quot;/home/ubuntu/ai&quot;
          strip_components: 1

      # ----------------------------
      # 5. FastAPI Restart
      # ----------------------------
      - name: Restart FastAPI
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            set -euo pipefail
            cd /home/ubuntu/ai

            # uv 설치 (없으면)
            if ! command -v uv &gt;/dev/null 2&gt;&amp;1; then
              curl -LsSf &lt;https://astral.sh/uv/install.sh&gt; | sh
              export PATH=&quot;$HOME/.local/bin:$PATH&quot;
            fi

            # 의존성 설치/업데이트
            uv sync

            # 기존 프로세스 종료 (PID 파일 사용)
            if [ -f uvicorn.pid ]; then
              OLD_PID=$(cat uvicorn.pid)
              if ps -p &quot;$OLD_PID&quot; &gt;/dev/null 2&gt;&amp;1; then
                kill &quot;$OLD_PID&quot; || true
                sleep 3
              fi
              rm -f uvicorn.pid
            fi

            # 새로 실행하고 PID 저장
            nohup uv run uvicorn api.main:app --host 0.0.0.0 --port 8000 &gt; ai.log 2&gt;&amp;1 &amp;
            echo $! &gt; uvicorn.pid
            echo &quot;FastAPI restarted (PID: $(cat uvicorn.pid))&quot;
			
			# ----------------------------
      # 6. Health Check
      # ----------------------------
      - name: Health check
        id: health_check
        uses: appleboy/ssh-action@master
        continue-on-error: true
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            echo &quot;Health Check 시작 (10초 대기)...&quot;
            sleep 10

            # 3회 재시도 (10초 간격)
            for i in 1 2 3; do
              echo &quot;Health Check 시도 $i/3&quot;
              if curl -sf &lt;http://localhost:8000&gt; &gt; /dev/null; then
                echo &quot;Health Check 성공&quot;
                exit 0
              fi
              sleep 10
            done

            echo &quot;Health Check 실패&quot;
            exit 1

      # ----------------------------
      # 7. Rollback
      # ----------------------------
      - name: Rollback on failure
        if: steps.health_check.outcome == 'failure'
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.DEV_HOST }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            set -e
            TARGET_DIR=&quot;/home/ubuntu/ai&quot;
            BACKUP_DIR=&quot;/home/ubuntu/ai_backup&quot;

            # 현재 프로세스 종료
            if [ -f &quot;$TARGET_DIR/uvicorn.pid&quot; ]; then
              OLD_PID=$(cat &quot;$TARGET_DIR/uvicorn.pid&quot;)
              if ps -p &quot;$OLD_PID&quot; &gt;/dev/null 2&gt;&amp;1; then
                kill &quot;$OLD_PID&quot; || true
                sleep 3
              fi
              rm -f &quot;$TARGET_DIR/uvicorn.pid&quot;
            fi

            # 백업 복구
            if [ -d &quot;$BACKUP_DIR&quot; ]; then
              rm -rf &quot;$TARGET_DIR&quot;
              mv &quot;$BACKUP_DIR&quot; &quot;$TARGET_DIR&quot;
              echo &quot;Rollback completed&quot;
            else
              echo &quot;Rollback failed: no backup&quot;
              exit 1
            fi

            # 롤백 후 재시작
            cd &quot;$TARGET_DIR&quot;

            if ! command -v uv &gt;/dev/null 2&gt;&amp;1; then
              curl -LsSf &lt;https://astral.sh/uv/install.sh&gt; | sh
              export PATH=&quot;$HOME/.local/bin:$PATH&quot;
            fi

            uv sync

            nohup uv run uvicorn api.main:app --host 0.0.0.0 --port 8000 &gt; ai.log 2&gt;&amp;1 &amp;
            echo $! &gt; uvicorn.pid
            echo &quot;FastAPI restarted after rollback (PID: $(cat uvicorn.pid))&quot;

      # ----------------------------
      # 8. Discord 알림
      # ----------------------------
      - name: Notify Discord - Success
        if: success()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: success
          title: &quot;🚀 AI 배포 성공&quot;
          description: &quot;S3 latest 기반 배포 완료&quot;

      - name: Notify Discord - Failure
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: failure
          title: &quot;🚨 AI 배포 실패&quot;
          description: &quot;Health check 실패 또는 배포 중 오류 발생&quot;
</code></pre>
</li>
</ul>
<h3>트러블 슈팅</h3>
<p><a href="https://www.notion.so/2f501fb5bc3480d68389c19405d67111?pvs=21">데이터베이스 스키마 구조 변경으로 인한 배포 실패</a></p>
<!-- notionvc: bf33411b-49bf-47f6-9be3-bc42df07f37c -->본 문서는 CI와 CD 작업의 전체 흐름도, 프론트엔드, 백엔드, 인공지능 각 레포지토리의 파이프라인 다이어그램, 그리고 구현 코드로 구성됩니다. 

## 1. CI 파이프라인

사용하는 CI 도구는 Github Actions로, 깃헙 레포지토리에 PR이 생성되는 때를 트리거 시점으로 하여 CI가 구동됩니다. 빌드, 단위/통합 테스트, 정적 분석의 일련의 과정을 거친 후 빌드 산출물/코드 스냅샷이 Github Artifact 혹은 S3에 저장, 아카이빙됩니다. 

CI 전체 파이프라인 다이어그램 **(구현 전)**

![ci-cd.drawio_1.png](attachment:d343b925-d39d-4c1c-88d8-789f0090c118:ci-cd.drawio_1.png)

CI 전체 파이프라인 다이어그램 **(구현 후)**

![ci-cd-ci.drawio_1.png](attachment:490ac8d1-505c-458d-9ad4-d69f91819bfc:ci-cd-ci.drawio_1.png)

배포방식을 통일화 하기 위한 아티팩트 저장소 변경

- **아티팩트 저장소 변경**
    
    ### 변경 배경
    
    | 구분 | 기존 방식 | 문제점 |
    | --- | --- | --- |
    | main | S3에서 아티팩트 다운로드 | 브랜치별 배포 방식 불일치 |
    | develop | GitHub Artifacts → SCP 전송 | 관리 복잡성 증가 |
    
    기존에는 main 브랜치와 develop 브랜치가 서로 다른 배포 방식을 사용하고 있었습니다. main 브랜치는 S3에서 아티팩트를 다운로드하여 배포하고, develop 브랜치는 GitHub Artifacts에 30일간 저장한 뒤 SCP로 전송하는 방식이었습니다. 이러한 불일치를 해소하고자 저장소를 통일하기로 결정했습니다.
    
    ### 변경 내용
    
    **모든 빌드 결과물을 S3로 통일**
    
    | 브랜치 | 저장 경로 | 보관 정책 |
    | --- | --- | --- |
    | main | `/releases/{version}/be-0.0.1.jar` | 영구 보관 |
    | develop | `/snapshot/{version}/be-0.0.1-SNAPSHOT.jar` | 30일 저장 후 폐기 |
    
    모든 빌드 결과물을 S3에 업로드하는 것으로 통일했습니다. main 브랜치의 빌드 결과물은 `/releases/{version}/be-0.0.1.jar` 경로에 영구 보관되며, develop 브랜치의 빌드 결과물은 `/snapshot/{version}/be-0.0.1-SNAPSHOT.jar` 경로에 저장되어 릴리즈와 스냅샷이 명확히 구분됩니다.
    
    S3에 수명 주기 규칙 추가로  `snapshots/`  하위 디렉토리에 30일이 지나면 삭제되도록 규칙을 추가하였습니다.
    

**리소스 효율성을 위한 path-ignore 추가**

- `paths-ignore` 추가 → md, .github, .git 파일 변경 시 빌드 스킵
    
    `paths-ignore`를 사용하여 문서(`**.md`)나 설정 파일 변경 시 불필요한 빌드를 방지하였습니다. 기능적 변경이 없을 때 불필요하게 리소스가 사용되는 것을 고려하였습니다.
    

**브랜치별 테스트 범위 분리**

- `develop`: 단위 테스트 실행.
- `main`: 통합 테스트(`integrationTest`) 실행.

**분리 배경**

통합 테스트는 외부 의존성(DB, 외부 API 등)을 포함하여 단위 테스트보다 실행 시간이 길고 리소스 소모가 큽니다. develop 브랜치에서는 빠른 피드백 루프를 통해 개발 생산성을 확보하고, main 브랜치 병합 시점에 통합 테스트를 수행하여 배포 전 전체 시스템의 안정성을 검증합니다.

### 1-1. CI 파이프라인 구현 - Frontend

![fe-ci.webp](attachment:5656a0ea-0b11-472b-8bd8-16bea84895f5:fe-ci.webp)

프론트엔드는 테스트 단계에서 smoke test를 진행하고 정적 분석 단계에서는 eslint와 prettier를 사용합니다. 

- workflow
    
    ```yaml
    name: Frontend CI
    
    on:
      workflow_dispatch: # 수동 실행
      pull_request:
        branches: [ develop, main ]
        types: [ opened, synchronize, reopened ]
        paths-ignore:
          - "**.md" # 문서 변경 무시
          - ".github/**" # 워크플로우 변경 무시
          - ".git*" # Git 설정 변경 무시
    
    permissions:
      id-token: write
      contents: write
      actions: read
    
    jobs:
      # ----------------------------
      # 1. Build (테스트 제외)
      # ----------------------------
      build:
        name: Build
        runs-on: ubuntu-latest
        outputs:
          artifact_name: ${{ steps.meta.outputs.artifact_name }}
          build_dir: ${{ steps.meta.outputs.build_dir }}
          version: ${{ steps.meta.outputs.version }}
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Setup Node
            uses: actions/setup-node@v4
            with:
              node-version: "24"
              cache: "npm"
              cache-dependency-path: package-lock.json
    
          - name: Install dependencies
            run: npm ci
    
          - name: Build
            run: npm run build
    
          - name: Set metadata (artifact name / dir / version)
            id: meta
            run: |
              BUILD_DIR="dist"
              VERSION=$(node -p "require('./package.json').version")
              ARTIFACT_NAME="fe-${VERSION}-${GITHUB_SHA::7}"
    
              echo "build_dir=$BUILD_DIR" >> $GITHUB_OUTPUT
              echo "version=$VERSION" >> $GITHUB_OUTPUT
              echo "artifact_name=$ARTIFACT_NAME" >> $GITHUB_OUTPUT
    
          - name: Upload build output
            uses: actions/upload-artifact@v4
            with:
              name: ${{ steps.meta.outputs.artifact_name }}
              path: ${{ steps.meta.outputs.build_dir }}/**
              retention-days: 1
    
      # ----------------------------
      # 2. Test
      # ----------------------------
      test:
        name: Test
        runs-on: ubuntu-latest
        needs: build
        if: ${{ github.base_ref != 'main' }}
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Setup Node
            uses: actions/setup-node@v4
            with:
              node-version: "lts/*"
              cache: "npm"
              cache-dependency-path: package-lock.json
    
          - name: Install dependencies
            run: npm ci
    
          - name: Integration/Smoke tests (develop)
            if: ${{ github.base_ref == 'develop' }}
            run: npm run test:integration
    
      # ----------------------------
      # 3. Static Analysis (Lint/Format)
      # ----------------------------
      static_analysis:
        name: Static Analysis
        runs-on: ubuntu-latest
        needs: test
        if: ${{ github.base_ref == 'develop' }}
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Setup Node
            uses: actions/setup-node@v4
            with:
              node-version: "lts/*"
              cache: "npm"
              cache-dependency-path: package-lock.json
    
          - name: Install dependencies
            run: npm ci
    
          - name: ESLint
            run: npm run lint
    
          - name: Prettier check
            run: npm run format:check
    
      # ----------------------------
      # 4. develop -> S3 Archive (develop)
      # ----------------------------
      snapshot_archive:
        name: Archive to S3
        runs-on: ubuntu-latest
        needs: [build, test, static_analysis]
        if: github.base_ref == 'develop'
    
        steps:
          - name: Set meta
            id: meta
            run: |
              echo "timestamp=$(TZ='Asia/Seoul' date +'%Y%m%d-%H%M%S')" >> $GITHUB_OUTPUT
    
          - name: Download dist
            uses: actions/download-artifact@v4
            with:
              name: ${{ needs.build.outputs.artifact_name }}
              path: artifact
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
    
          - name: List dist
            run: ls -la artifact && find artifact -maxdepth 2 -type f | head
    
          - name: Upload dist to S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: snapshots/frontend
            run: |
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }}/${{ steps.meta.outputs.timestamp }} \
                --recursive
    
              # latest 폴더에 덮어쓰기 (최신 스냅샷)
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/latest/ \
                --recursive
    
      # ----------------------------
      # 5. Main -> S3 Archive (main)
      # ----------------------------
      main_archive:
        name: Archive to S3
        runs-on: ubuntu-latest
        needs: [build, test]
        if: github.base_ref == 'main'
    
        steps:
          - name: Download dist
            uses: actions/download-artifact@v4
            with:
              name: ${{ needs.build.outputs.artifact_name }}
              path: artifact
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
    
          - name: List dist
            run: ls -la artifact && find artifact -maxdepth 2 -type f | head
    
          - name: Upload dist to S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: releases/frontend
            run: |
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }} \
                --recursive
    
              # latest 폴더에 덮어쓰기 (최신 스냅샷)
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/latest/ \
                --recursive
    ```
    

### 1-2. CI 파이프라인 구현 - Backend

![be-ci.webp](attachment:e2a3297e-52e6-4a43-82f9-7ad93e5b23cf:be-ci.webp)

백엔드 레포지토리 코드는 Junit을 사용해 테스트를 진행하고 Sonar Cloud를 사용해 정적 분석을 진행합니다.

- workflow
    
    ```yaml
    # Backend
    
    name: Backend CI
    
    on:
      pull_request:
        branches: [develop, main]
        types: [opened, synchronize, reopened]
      workflow_dispatch:
    
    permissions:
      id-token: write # required to get OIDC token
      contents: read # required to check out repository content
    
    jobs:
      # ----------------------------
      # 1. Build (테스트 제외)
      # ----------------------------
      build:
        name: Build
        runs-on: ubuntu-latest
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Grant execute permission for gradlew
            run: chmod +x ./gradlew
    
          - name: Setup java
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "21"
              cache: gradle
    
          - name: Build (no test)
            run: ./gradlew build -x test
    
          - name: Upload jar (temporary for downstream job)
            uses: actions/upload-artifact@v4
            with:
              name: be-jar
              path: build/libs/*.jar
              retention-days: 1
    
      # ----------------------------
      # 2. Test
      # ----------------------------
      test:
        name: Test (unit/integration)
        runs-on: ubuntu-latest
        needs: build
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Grant execute permission for gradlew
            run: chmod +x ./gradlew
    
          - name: Setup java
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "21"
              cache: gradle
    
          - name: test (develop)
            if: ${{ github.base_ref == 'develop' }}
            env:
              SPRING_PROFILES_ACTIVE: ${{ vars.SPRING_PROFILES_ACTIVE_TEST }}
            run: ./gradlew test
    
          - name: Integration test + JaCoCo (main)
            if: ${{ github.base_ref == 'main' }}
            env:
              COVERAGE_MIN: ${{ vars.COVERAGE_MIN }}
              SPRING_PROFILES_ACTIVE: ${{ vars.SPRING_PROFILES_ACTIVE_TEST }}
            run: ./gradlew integrationTest jacocoTestReport jacocoTestCoverageVerification -PCOVERAGE_MIN=${{ env.COVERAGE_MIN }}
    
      # ----------------------------
      # 3. Static Analysis
      # ----------------------------
      static_analysis:
        name: Static Analysis (Sonar Cloud)
        runs-on: ubuntu-latest
        needs: test
        if: ${{ github.base_ref == 'develop' }}
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Setup java
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "21"
              cache: gradle
    
          - name: Cache SonarQube packages
            uses: actions/cache@v4
            with:
              path: ~/.sonar/cache
              key: ${{ runner.os }}-sonar
              restore-keys: ${{ runner.os }}-sonar
    
          - name: Sonar Cloud scan
            env:
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
            run: ./gradlew build -x test sonar --info
    
      # ----------------------------
      # 4. Artifacts (develop)
      # ----------------------------
      artifacts:
        name: Upload Verified Artifact (develop)
        runs-on: ubuntu-latest
        needs: [build, test, static_analysis]
        if: ${{ github.base_ref == 'develop' }}
    
        steps:
          - name: Download built jar
            uses: actions/download-artifact@v4
            with:
              name: be-jar
              path: artifact
    
          - name: Upload jar
            uses: actions/upload-artifact@v4
            with:
              name: verified-be-jar
              path: artifact/*.jar
              retention-days: 90
    
      # ----------------------------
      # 5. Main → S3 Archive
      # ----------------------------
      main_archive:
        name: Archive release to S3
        runs-on: ubuntu-latest
        needs: build
        if: ${{ github.base_ref == 'main' }}
    
        steps:
          - name: Set meta
            id: meta
            run: |
              echo "timestamp=$(date -u +'%Y%m%d-%H%M%S')" >> $GITHUB_OUTPUT
    
          - name: Download built jar
            uses: actions/download-artifact@v4
            with:
              name: be-jar
              path: artifact
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
    
          - name: List artifact
            run: ls -la artifact && find artifact -maxdepth 2 -type f
    
          - name: Upload jar to S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: releases/backend
            run: |
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/${{ steps.meta.outputs.timestamp }} \
                --recursive \
                --exclude "*" \
                --include "*.jar"
    ```
    

### 1-3. CI 파이프라인 구현 - AI

![ai-ci.webp](attachment:620b1a92-055a-469c-9515-2dd31d19a586:ai-ci.webp)

인공지능 레포지토리 코드는 pytest를 통해 테스트를 진행하고 Ruff, Black, Mypy를 사용해 정적 분석을 진행합니다. 

- workflow
    
    ```yaml
    name: FastAPI CI
    
    on:
      workflow_dispatch: # 수동 실행
      pull_request:
        branches: [develop, main]
        types: [opened, synchronize, reopened]
        paths-ignore:
          - "**.md" # 문서 변경 무시
          - ".github/**" # 워크플로우 변경 무시
          - ".git*" # Git 설정 변경 무시
    
    permissions:
      id-token: write # required to get OIDC token
      contents: read # required to check out repository content
    
    jobs:
      # ----------------------------
      # 1. Build
      # ----------------------------
      build:
        name: Build
        runs-on: ubuntu-latest
        outputs:
          artifact_name: ${{ steps.meta.outputs.artifact_name }}
          version: ${{ steps.meta.outputs.version }}
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Install uv and Python
            uses: astral-sh/setup-uv@v5
            with:
              python-version: "3.11"
              enable-cache: true
    
          - name: Install dependencies
            run: uv sync --frozen
    
          - name: Import Check
            run: uv run python -c "import api.main"
    
          - name: Set metadata (artifact name / version)
            id: meta
            run: |
              VERSION=$(python -c "import tomllib; print(tomllib.load(open('pyproject.toml','rb'))['project']['version'])")
              ARTIFACT_NAME="ai-${VERSION}-${GITHUB_SHA::7}"
    
              echo "version=$VERSION" >> $GITHUB_OUTPUT
              echo "artifact_name=$ARTIFACT_NAME" >> $GITHUB_OUTPUT
    
          - name: Upload source snapshot (temporary for downstream job)
            uses: actions/upload-artifact@v4
            with:
              name: ${{ steps.meta.outputs.artifact_name }}
              path: |
                api/**
                shared/**
                pipelines/**
                **/*.py
                pyproject.toml
                uv.lock
                pytest.ini
                README.md
              retention-days: 1
    
      # ----------------------------
      # 2. Test
      # ----------------------------
      test:
        name: Test
        runs-on: ubuntu-latest
        needs: build
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Install uv and Python
            uses: astral-sh/setup-uv@v5
            with:
              python-version: "3.11"
              enable-cache: true
    
          - name: Install dependencies
            run: uv sync --frozen
    
          - name: Smoke tests (develop)
            if: ${{ github.base_ref == 'develop' }}
            run: uv run pytest
    
      # ----------------------------
      # 3. Static Analysis
      # ----------------------------
      static_analysis:
        name: Static Analysis
        runs-on: ubuntu-latest
        needs: test
        if: ${{ github.base_ref == 'develop' }}
    
        steps:
          - uses: actions/checkout@v4
    
          - name: Install uv and Python
            uses: astral-sh/setup-uv@v5
            with:
              python-version: "3.11"
              enable-cache: true
    
          - name: Install dependencies
            run: uv sync --frozen
    
          - name: Ruff (lint)
            run: uv run ruff check .
    
          - name: Black (format check)
            run: uv run black --check .
    
          - name: MyPy (type check)
            run: uv run mypy .
            continue-on-error: true
    
      # ----------------------------
      # 4. Main -> S3 Release Archive (develop)
      # ----------------------------
      snapshot_archive:
        name: Archive to S3
        runs-on: ubuntu-latest
        needs: [build, test, static_analysis]
        if: ${{ github.base_ref == 'develop' }}
    
        steps:
          - name: Set meta
            id: meta
            run: |
              echo "timestamp=$(TZ='Asia/Seoul' date -u +'%Y%m%d-%H%M%S')" >> $GITHUB_OUTPUT
    
          - name: Download built artifact
            uses: actions/download-artifact@v4
            with:
              name: ${{ needs.build.outputs.artifact_name }}
              path: artifact
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
    
          - name: Upload snapshot to S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: snapshots/ai
            run: |
              # 타임스탬프 폴더에 저장 (빌드 히스토리)
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }}/${{ steps.meta.outputs.timestamp }}/ \
                --recursive
    
              # latest 폴더에 덮어쓰기 (최신 스냅샷)
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/latest/ \
                --recursive
    
      # -----------------------------------
      # 5. Main -> S3 Release Archive (main)
      # -------------------------------------
      release_archive:
        name: Archive release to S3
        runs-on: ubuntu-latest
        needs: [build, test]
        if: ${{ github.base_ref == 'main' }}
    
        steps:
          - name: Download built artifact
            uses: actions/download-artifact@v4
            with:
              name: ${{ needs.build.outputs.artifact_name }}
              path: artifact
    
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
          
          - name: Upload release to S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: releases/ai
            run: |
              # 버전 폴더에 저장 (버전당 하나)
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/${{ needs.build.outputs.version }}/ \
                --recursive
    
              # latest 폴더에 덮어쓰기 (최신 릴리즈)
              aws s3 cp artifact/ \
                s3://$BUCKET/$PREFIX/latest/ \
                --recursive
    ```
    

## 2. CD 파이프라인

![ci-cd파이프라인-cd.drawio (1).png](attachment:6a5168a6-cd08-4361-b0ae-f211841a3adc:ci-cd파이프라인-cd.drawio_(1).png)

### 2-1. 인스턴스 추가 세팅 사항

릴리즈 배포물을 다운로드 하는 단계에서, EC2의 S3 접근 권한이 필요하여 아래 두 단계를 추가로 진행했습니다. 

- EC2에 S3 읽기 권한 IAM role 부여
- 인스턴스에 aws cli 설치

```bash
$ sudo apt update
$ sudo apt install unzip -y

$ curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
$ unzip awscliv2.zip

$ sudo ./aws/install
$ ./aws/install -i /usr/local/aws-cli -b /usr/local/bin

$ aws --version
```

위 단계를 포함하도록 전체 세팅 스크립트를 수정한 결과물은 아래와 같습니다. 

- 전체 세팅 파일 수정본
    
    ```bash
    #!/bin/bash
    
    # 변수 설정 (수정 필요)
    FRONTEND_REPO="https://github.com/100-hours-a-week/11-team-service-fe"
    BACKEND_REPO="https://github.com/100-hours-a-week/11-team-service-be"
    FASTAPI_REPO="https://github.com/100-hours-a-week/11-team-service-ai"
    DB_SCHEMA="service_db"
    DB_PASSWORD="Qwerty123456!"
    
    # JDK, Node, Python 버전
    JDK_VERSION="21"
    NODE_VERSION="22"
    PYTHON_VERSION="3.11"
    
    sleep 1 # 잠시 대기
    echo "=== 패키지 업데이트 ==="
    sudo add-apt-repository ppa:deadsnakes/ppa -y # Python 3.11 버전 설치를 위해 추가.
    sudo apt update
    sudo apt upgrade -y
    
    sleep 1 # 잠시 대기
    echo "=== unzip 설치 ==="
    sudo apt install unzip -y
    
    sleep 1 # 잠시 대기
    echo "=== aws-cli 설치 ==="
    curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    unzip awscliv2.zip
    sudo ./aws/install
    ./aws/install -i /usr/local/aws-cli -b /usr/local/bin
    aws --version
    
    sleep 1 # 잠시 대기
    echo "=== Git 설치 ==="
    sudo apt install git -y
    
    sleep 3 # 잠시 대기
    echo "=== 프로젝트 클론 ==="
    cd /home/ubuntu
    git clone ${FRONTEND_REPO} frontend
    git clone ${BACKEND_REPO} backend
    git clone ${FASTAPI_REPO} fastAPI
    
    sleep 1 # 잠시 대기
    echo "=== Nginx 설치 ==="
    sudo apt install nginx -y
    
    sleep 1 # 잠시 대기
    echo "=== Java 설치 ==="
    sudo apt install openjdk-${JDK_VERSION}-jdk -y
    
    sleep 1 # 잠시 대기
    echo "=== Node.js 설치 ==="
    curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | sudo -E bash -
    sudo apt install nodejs -y
    
    sleep 1 # 잠시 대기
    echo "=== Python 설치 ==="
    sudo apt install python${PYTHON_VERSION} python3-pip python3-venv -y
    
    sleep 1 # 잠시 대기
    echo "=== MySQL 설치 및 실행 ==="
    sudo apt install mysql-server -y
    sudo systemctl enable mysql
    sudo systemctl start mysql
    
    echo "=== MySQL 초기 세팅 ==="
    sleep 10  # MySQL 서버 완전 시작 대기
    
    sudo mysql <<EOF
    ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '${DB_PASSWORD}';
    FLUSH PRIVILEGES;
    CREATE DATABASE ${DB_SCHEMA};
    EOF
    
    sleep 1 # 잠시 대기
    echo "=== 환경 변수 파일 작성 ==="
    cd /home/ubuntu
    cat << EOF > .env
    export DB_HOST=localhost
    export DB_PORT=3306
    export DB_NAME=${DB_SCHEMA}
    export DB_PASSWORD=${DB_PASSWORD}
    EOF
    
    echo "=== 환경 변수 적용 ==="
    set -a
    source .env
    set +a
    
    echo "=== 환경 세팅 완료 ==="
    ```
    

### 2-2. CD 파이프라인 구현 - Frontend

![fe-cd.webp](attachment:6a669180-0115-4d90-aff9-e22a8bffb30e:fe-cd.webp)

- workflow
    
    ```yaml
    name: Frontend CD
    
    on:
      workflow_run:
        workflows: ["Frontend CI"]
        types: [completed]
        branches: [develop]
    
    permissions:
      id-token: write
      contents: read
      actions: read
    
    jobs:
      deploy:
        runs-on: ubuntu-latest
        if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
        steps:
          # ----------------------------
          # 1. AWS 인증
          # ----------------------------
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
    
          # ----------------------------
          # 2. S3에서 최신 dist 다운로드
          # ----------------------------
          - name: Download artifact from S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: releases/frontend
            run: |
              rm -rf ./dist
              mkdir -p ./dist
    
              # latest 폴더에서 dist 동기화
              aws s3 cp "s3://$BUCKET/$PREFIX/latest/" ./dist/ --recursive
    
              echo "Downloaded from s3://$BUCKET/$PREFIX/latest/"
              ls -la ./dist | head
    
          - name: Prepare release name
            id: meta
            run: echo "release=$(TZ='Asia/Seoul' date -u +'%Y%m%d-%H%M%S')" >> $GITHUB_OUTPUT
          
          # ----------------------------
          # 3. 서버로 배포
          # ----------------------------
          - name: Deploy dist to server
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                set -e
                echo "=== Frontend Deploy Start ==="
    
                TARGET_DIR="/home/ubuntu/frontend"
                BACKUP_DIR="/home/ubuntu/frontend_backup"
    
                # 백업 (롤백 대비)
                rm -rf $BACKUP_DIR
                if [ -d "$TARGET_DIR" ]; then
                  cp -r $TARGET_DIR $BACKUP_DIR
                  echo "Backup completed"
                fi
    
                # 기존 파일 제거
                rm -rf $TARGET_DIR
                mkdir -p $TARGET_DIR
    
          # ----------------------------
          # 4. dist 업로드
          # ----------------------------
          - name: Upload dist files
            uses: appleboy/scp-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              source: "dist/**"
              target: "/home/ubuntu/frontend"
              strip_components: 1
          
          # ----------------------------
          # 5. Nginx Reload
          # ----------------------------
          - name: Reload nginx
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                sudo nginx -t
                sudo systemctl reload nginx
                echo "Nginx reloaded"
    
          # ----------------------------
          # 6. Health Check
          # ----------------------------
          - name: Health check
            id: health_check
            uses: appleboy/ssh-action@master
            continue-on-error: true
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                echo "Waiting for frontend to be available..."
                sleep 10
    
                if curl -sf http://localhost > /dev/null; then
                  echo "Health check success"
                  exit 0
                fi
    
                echo "Health check failed"
                exit 1
    
          # ----------------------------
          # 7. Rollback
          # ----------------------------
          - name: Rollback on failure
            if: steps.health_check.outcome == 'failure'
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                TARGET_DIR="/home/ubuntu/frontend"
                BACKUP_DIR="/home/ubuntu/frontend_backup"
    
                if [ -d "$BACKUP_DIR" ]; then
                  rm -rf $TARGET_DIR
                  mv $BACKUP_DIR $TARGET_DIR
                  sudo systemctl reload nginx
                  echo "Rollback completed"
                else
                  echo "Rollback failed: no backup"
                  exit 1
                fi
          
          # ----------------------------
          # 8. Discord 알림
          # ----------------------------
          - name: Notify Discord - Success
            if: success()
            uses: sarisia/actions-status-discord@v1
            with:
              webhook: ${{ secrets.DISCORD_WEBHOOK }}
              status: success
              title: "🚀 프론트엔드 배포 성공"
              description: "Frontend dist 배포 완료"
    
          - name: Notify Discord - Failure
            if: failure()
            uses: sarisia/actions-status-discord@v1
            with:
              webhook: ${{ secrets.DISCORD_WEBHOOK }}
              status: failure
              title: "🚨 프론트엔드 배포 실패"
              description: "Frontend dist 배포 중 오류 발생"
    ```
    

### 2-3. CD 파이프라인 구현 - Backend

![be-cd.webp](attachment:e29579c6-49fc-4c4f-accb-1cb01e52aabb:be-cd.webp)

- workflow
    
    ```yaml
    name: Backend CD
    
    on:
      workflow_run:
        workflows: ["Backend CI"]
        types: [completed]
        branches: [develop]
      workflow_dispatch: # 수동 실행
    
    permissions:
      id-token: write # AWS OIDC 인증에 필요
      contents: read
      actions: read
    
    jobs:
      deploy:
        runs-on: ubuntu-latest
        if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
        steps:
          - name: Get timestamp (UTC)
            id: timestamp
            run: echo "timestamp=$(date -u +'%Y%m%d-%H%M%S')" >> $GITHUB_OUTPUT
    
          - name: Deploy from S3 and Execute
            uses: appleboy/ssh-action@master
            env:
              RELEASE_BUCKET: ${{ secrets.RELEASE_BUCKET }}
              TIMESTAMP: ${{ steps.timestamp.outputs.timestamp }}
              DB_PORT: ${{ secrets.DB_PORT }}
              DB_SCHEMA: ${{ secrets.DB_SCHEMA }}
              DB_USER: ${{ secrets.DB_USER }}
              DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              envs: RELEASE_BUCKET,TIMESTAMP,DB_PORT,DB_SCHEMA,DB_USER,DB_PASSWORD
              script: |
                cd /home/ubuntu/backend
    
                # S3에서 최신 버전 찾기
                LATEST_VERSION=$(aws s3 ls s3://$RELEASE_BUCKET/releases/backend/ | sort | tail -1 | awk '{print $2}' | tr -d '/')
                echo "최신 버전: $LATEST_VERSION"
    
                # S3에서 jar 다운로드 (plain.jar 제외)
                NEW_JAR="app-$TIMESTAMP.jar"
                aws s3 cp s3://$RELEASE_BUCKET/releases/backend/$LATEST_VERSION/ ./ --recursive --exclude "*" --include "*.jar" --exclude "*-plain.jar"
    
                # 다운로드한 jar 파일 이름 변경 (plain 제외)
                DOWNLOADED_JAR=$(ls -t *.jar 2>/dev/null | grep -v "^app-" | grep -v "plain" | head -n 1)
                if [ -n "$DOWNLOADED_JAR" ]; then
                  mv "$DOWNLOADED_JAR" "$NEW_JAR"
                  echo "Renamed $DOWNLOADED_JAR to $NEW_JAR"
                fi
    
                # 이전 버전 백업 (롤백용) - 새 jar 제외
                PREVIOUS_JAR=$(ls -t app-*.jar 2>/dev/null | grep -v "^$NEW_JAR$" | head -n 1)
                echo "PREVIOUS_JAR=$PREVIOUS_JAR" > .deploy_info
    
                # 기존 프로세스 종료 (PID 파일 사용)
                if [ -f backend.pid ]; then
                  OLD_PID=$(cat backend.pid)
                  if ps -p $OLD_PID > /dev/null 2>&1; then
                    kill $OLD_PID || true
                    echo "기존 프로세스 종료: PID $OLD_PID"
                    sleep 3
                  fi
                  rm -f backend.pid
                fi
    
                # 새 버전 실행
                DB_PORT=$DB_PORT DB_SCHEMA=$DB_SCHEMA DB_USER=$DB_USER DB_PASSWORD=$DB_PASSWORD \
                  nohup java -jar "$NEW_JAR" > backend.log 2>&1 &
                echo $! > backend.pid
                echo "새 버전 실행: $NEW_JAR (PID: $(cat backend.pid))"
    
          - name: Health Check
            id: health_check
            uses: appleboy/ssh-action@master
            continue-on-error: true
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                echo "Health Check 시작 (30초 대기)..."
                sleep 30
    
                # 3회 재시도 (10초 간격)
                for i in 1 2 3; do
                  echo "Health Check 시도 $i/3"
                  if curl -sf http://localhost:8080/api/health > /dev/null; then
                    echo "Health Check 성공"
                    exit 0
                  fi
                  sleep 10
                done
    
                echo "Health Check 실패"
                exit 1
    
          - name: Rollback on failure
            if: steps.health_check.outcome == 'failure'
            uses: appleboy/ssh-action@master
            env:
              DB_PORT: ${{ secrets.DB_PORT }}
              DB_SCHEMA: ${{ secrets.DB_SCHEMA }}
              DB_USER: ${{ secrets.DB_USER }}
              DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              envs: DB_PORT,DB_SCHEMA,DB_USER,DB_PASSWORD
              script: |
                cd /home/ubuntu/backend
    
                # 현재 프로세스 종료 (PID 파일 사용)
                if [ -f backend.pid ]; then
                  OLD_PID=$(cat backend.pid)
                  if ps -p $OLD_PID > /dev/null 2>&1; then
                    kill $OLD_PID || true
                    sleep 3
                  fi
                  rm -f backend.pid
                fi
    
                # 이전 버전으로 롤백
                source .deploy_info
                if [ -n "$PREVIOUS_JAR" ] && [ -f "$PREVIOUS_JAR" ]; then
                  DB_PORT=$DB_PORT DB_SCHEMA=$DB_SCHEMA DB_USER=$DB_USER DB_PASSWORD=$DB_PASSWORD \
                    nohup java -jar "$PREVIOUS_JAR" > backend.log 2>&1 &
                  echo $! > backend.pid
                  echo "롤백 완료: $PREVIOUS_JAR (PID: $(cat backend.pid))"
                else
                  echo "롤백 실패: 이전 버전 없음"
                  exit 1
                fi
    
          - name: Notify Discord - Success
            if: steps.health_check.outcome == 'success'
            uses: sarisia/actions-status-discord@v1
            with:
              webhook: ${{ secrets.DISCORD_WEBHOOK }}
              status: success
              title: "🚀 백엔드 배포 성공"
              description: "app-${{ steps.timestamp.outputs.timestamp }}.jar"
    
          - name: Notify Discord - Failure
            if: steps.health_check.outcome == 'failure'
            uses: sarisia/actions-status-discord@v1
            with:
              webhook: ${{ secrets.DISCORD_WEBHOOK }}
              status: failure
              title: "🚨 백엔드 배포 실패"
              description: "app-${{ steps.timestamp.outputs.timestamp }}.jar 배포 실패"
    
          - name: Fail workflow if health check failed
            if: steps.health_check.outcome == 'failure'
            run: exit 1
    ```
    

### 2-4. CD 파이프라인 구현 - AI

![ai-cd.webp](attachment:1a1f0a0f-6332-49a9-adf9-eaf620b18569:ai-cd.webp)

- workflow
    
    ```yaml
    name: FastAPI CD
    
    on:
      workflow_run:
        workflows: [ "FastAPI CI" ]
        types: [ completed ]
        branches: [ develop ]
    
    permissions:
      id-token: write
      contents: read
      actions: read
    
    jobs:
      deploy:
        runs-on: ubuntu-latest
        if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
        steps:
          # ----------------------------
          # 1. AWS 인증
          # ----------------------------
          - name: Configure AWS credentials
            uses: aws-actions/configure-aws-credentials@v4
            with:
              role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
              aws-region: ap-northeast-2
              
          # ----------------------------
          # 2. S3에서 최신 artifact 다운로드
          # ----------------------------
          - name: Download artifact from S3
            env:
              BUCKET: ${{ secrets.RELEASE_BUCKET }}
              PREFIX: releases/ai
            run: |
              rm -rf ./artifact
              mkdir -p ./artifact
    
              # latest 폴더에서 artifact 동기화
              aws s3 cp "s3://$BUCKET/$PREFIX/latest/" ./artifact/ --recursive
    
              echo "Downloaded from s3://$BUCKET/$PREFIX/latest/"
              ls -la ./artifact | head
    
          # ----------------------------
          # 3. 서버로 배포 (백업/롤백 대비)
          # ----------------------------
          - name: Prepare server directories (backup)
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                set -e
                echo "=== FastAPI Deploy Start ==="
    
                TARGET_DIR="/home/ubuntu/ai"
                BACKUP_DIR="/home/ubuntu/ai_backup"
    
                # 백업 (롤백 대비)
                rm -rf "$BACKUP_DIR"
                if [ -d "$TARGET_DIR" ]; then
                  cp -r "$TARGET_DIR" "$BACKUP_DIR"
                  echo "Backup completed"
                fi
    
                # 기존 파일 제거
                rm -rf "$TARGET_DIR"
                mkdir -p "$TARGET_DIR"
    
          - name: List AI files
            run: ls -la artifact && find artifact -maxdepth 2 -type f | head
    
          # ----------------------------
          # 4. artifact 업로드
          # ----------------------------
          - name: Upload artifact files
            uses: appleboy/scp-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              source: "artifact/**"
              target: "/home/ubuntu/ai"
              strip_components: 1
    
          # ----------------------------
          # 5. FastAPI Restart
          # ----------------------------
          - name: Restart FastAPI
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                set -euo pipefail
                cd /home/ubuntu/ai
    
                # uv 설치 (없으면)
                if ! command -v uv >/dev/null 2>&1; then
                  curl -LsSf https://astral.sh/uv/install.sh | sh
                  export PATH="$HOME/.local/bin:$PATH"
                fi
    
                # 의존성 설치/업데이트
                uv sync
    
                # 기존 프로세스 종료 (PID 파일 사용)
                if [ -f uvicorn.pid ]; then
                  OLD_PID=$(cat uvicorn.pid)
                  if ps -p "$OLD_PID" >/dev/null 2>&1; then
                    kill "$OLD_PID" || true
                    sleep 3
                  fi
                  rm -f uvicorn.pid
                fi
    
                # 새로 실행하고 PID 저장
                nohup uv run uvicorn api.main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &
                echo $! > uvicorn.pid
                echo "FastAPI restarted (PID: $(cat uvicorn.pid))"
    			
    			# ----------------------------
          # 6. Health Check
          # ----------------------------
          - name: Health check
            id: health_check
            uses: appleboy/ssh-action@master
            continue-on-error: true
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                echo "Health Check 시작 (10초 대기)..."
                sleep 10
    
                # 3회 재시도 (10초 간격)
                for i in 1 2 3; do
                  echo "Health Check 시도 $i/3"
                  if curl -sf http://localhost:8000 > /dev/null; then
                    echo "Health Check 성공"
                    exit 0
                  fi
                  sleep 10
                done
    
                echo "Health Check 실패"
                exit 1
    
          # ----------------------------
          # 7. Rollback
          # ----------------------------
          - name: Rollback on failure
            if: steps.health_check.outcome == 'failure'
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.DEV_HOST }}
              username: ${{ secrets.DEV_USER }}
              key: ${{ secrets.DEV_SSH_KEY }}
              script: |
                set -e
                TARGET_DIR="/home/ubuntu/ai"
                BACKUP_DIR="/home/ubuntu/ai_backup"
    
                # 현재 프로세스 종료
                if [ -f "$TARGET_DIR/uvicorn.pid" ]; then
                  OLD_PID=$(cat "$TARGET_DIR/uvicorn.pid")
                  if ps -p "$OLD_PID" >/dev/null 2>&1; then
                    kill "$OLD_PID" || true
                    sleep 3
                  fi
                  rm -f "$TARGET_DIR/uvicorn.pid"
                fi
    
                # 백업 복구
                if [ -d "$BACKUP_DIR" ]; then
                  rm -rf "$TARGET_DIR"
                  mv "$BACKUP_DIR" "$TARGET_DIR"
                  echo "Rollback completed"
                else
                  echo "Rollback failed: no backup"
                  exit 1
                fi
    
                # 롤백 후 재시작
                cd "$TARGET_DIR"
    
                if ! command -v uv >/dev/null 2>&1; then
                  curl -LsSf https://astral.sh/uv/install.sh | sh
                  export PATH="$HOME/.local/bin:$PATH"
                fi
    
                uv sync
    
                nohup uv run uvicorn api.main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &
                echo $! > uvicorn.pid
                echo "FastAPI restarted after rollback (PID: $(cat uvicorn.pid))"
    
          # ----------------------------
          # 8. Discord 알림
          # ----------------------------
          - name: Notify Discord - Success
            if: success()
            uses: sarisia/actions-status-discord@v1
            with:
              webhook: ${{ secrets.DISCORD_WEBHOOK }}
              status: success
              title: "🚀 AI 배포 성공"
              description: "S3 latest 기반 배포 완료"
    
          - name: Notify Discord - Failure
            if: failure()
            uses: sarisia/actions-status-discord@v1
            with:
              webhook: ${{ secrets.DISCORD_WEBHOOK }}
              status: failure
              title: "🚨 AI 배포 실패"
              description: "Health check 실패 또는 배포 중 오류 발생"
    ```
    

### 트러블 슈팅

[[데이터베이스 스키마 구조 변경으로 인한 배포 실패](https://www.notion.so/2f501fb5bc3480d68389c19405d67111?pvs=21)](https://www.notion.so/2f501fb5bc3480d68389c19405d67111?pvs=21)