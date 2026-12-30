---
layout: post
title: "설치 10단계를 명령 한 줄로: Docker로 Spring·Next.js·MySQL 게시판 한 번에 실행하기"
date: 2026-12-30 09:00:00 +0900
categories: [Deploy]
tags: [docker, dockerfile, docker-compose, nginx, mysql]
mermaid: true
---

## 들어가며 (Situation)

오늘(12/30)은 **Docker**를 배웠다. 실습 프로젝트는 글과 사진을 올리는 게시판이다. 화면은 Next.js, API는 Spring Boot, DB는 MySQL이다.

지금까지 이런 프로젝트 하나를 실행하려면 준비할 것이 많았다.

1. JDK 설치
2. Node.js 설치
3. IntelliJ 설치
4. VS Code 설치
5. Spring Boot 앱 만들기
6. MySQL 설치
7. Next.js / React 앱 만들기
8. Loki 설치
9. Grafana 설치
10. Prometheus 설치

내 컴퓨터에서는 한 번만 하면 된다. 문제는 **다른 사람 컴퓨터에서 내 프로젝트를 보여 주고 싶을 때**다. 이 과정을 그 컴퓨터에서 처음부터 반복해야 한다.

## 문제 상황 (Task)

수업에서 나온 질문은 두 가지였다.

| 질문 | 지금까지의 답 | 해결할 도구 |
|------|---------------|-------------|
| 다른 사람 컴퓨터에서 내 프로젝트를 실행하려면? | 설치 과정을 전부 반복한다 | **Docker (오늘)** |
| 여러 사람이 동시에 접속해서 같은 데이터를 보려면? | 각자 컴퓨터에서 실행하면 DB도 따로라 공유가 안 된다 | **AWS (내일)** |

오늘의 목표는 첫 번째다. 상대방 컴퓨터에 **Docker만 설치하면** 게시판 전체가 뜨게 만든다.

## 해결 과정 (Action)

### 1단계: 핵심 키워드 6개 정리하기

| 키워드 | 한 줄 정의 | 이 프로젝트에서는 |
|--------|------------|-------------------|
| **Dockerfile** | 이미지를 만드는 명령어를 모은 파일 | `backend/Dockerfile`, `frontend/Dockerfile` |
| **image** | 앱과 실행에 필요한 것을 모두 담은 읽기 전용 묶음 | `board-backend`, `board-frontend`, `mysql:8.4`, `nginx:alpine` |
| **container** | 이미지를 실행한 격리된 공간 | 위 이미지 4개를 각각 실행한 것 |
| **volume** | 컨테이너를 지워도 남는 저장 공간 | DB 데이터, 첨부 사진 |
| **network** | 컨테이너 사이의 연결 | `board_default` |
| **compose** | 여러 컨테이너를 한 번에 정의하고 실행하는 도구 | `compose.yaml` |

앞의 세 개는 순서로 이어진다.

```mermaid
flowchart LR
    A[Dockerfile] -->|docker build| B[image]
    B -->|docker run| C[container]
```

Docker는 실행 환경을 앱과 함께 묶어서, 어느 컴퓨터에서나 같은 결과가 나오게 하는 **격리 기술**이다. 가상 머신과 달리 컨테이너마다 운영체제를 새로 띄우지 않고 호스트의 커널을 함께 쓴다.

그래서 예외도 하나 있다. 컨테이너 안의 프로그램은 호스트의 **CPU 종류**와 맞아야 한다. Intel PC에서 만든 이미지를 Apple Silicon Mac이나 ARM 서버로 옮길 때는 플랫폼을 확인해야 한다.

### 2단계: 포트 연결 이해하기

먼저 nginx 이미지로 연습했다. (예시 명령)

```bash
docker run -d --name web -p 8000:80 nginx:alpine
```

`-p 8000:80`은 **내 PC의 포트:컨테이너의 포트**다. 컨테이너는 격리되어 있어서 `-p`로 열어 주지 않으면 브라우저가 들어갈 수 없다.

```mermaid
flowchart LR
    A["브라우저<br/>localhost:8000"] --> B["내 PC<br/>8000 포트"]
    subgraph E[Docker Engine]
        C["web 컨테이너<br/>nginx 80 포트"]
    end
    B --> C
```

Dockerfile의 `EXPOSE`와 헷갈리기 쉽다. `EXPOSE 8080`은 "이 앱은 8080을 쓴다"는 메모일 뿐이고, 실제로 여는 것은 `-p`다.

### 3단계: Spring 앱을 이미지로 만들기

`backend` 폴더에 `Dockerfile`을 만들었다. (수업 코드, 주석은 줄임)

```dockerfile
# ===== 빌드용: 소스 코드 → jar =====
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app

# 잘 바뀌지 않는 빌드 설정을 먼저 복사
COPY gradlew build.gradle settings.gradle ./
COPY gradle ./gradle
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew
RUN ./gradlew dependencies --no-daemon

# 자주 바뀌는 소스는 아래에
COPY src ./src
RUN ./gradlew bootJar --no-daemon

# ===== 실행용: 이 부분만 최종 이미지가 됨 =====
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
RUN mkdir uploads && chown 1000 uploads
USER 1000
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

짧은 파일이지만 줄마다 이유가 있다.

**`FROM`이 두 번 나오는 이유.** 빌드에는 JDK와 Gradle이 필요하지만, 실행에는 JRE와 jar만 있으면 된다. 마지막 `FROM` 아래만 최종 이미지가 되므로 빌드 도구와 소스 코드가 빠진다. 이것을 **멀티 스테이지 빌드**라고 한다.

**`COPY`를 나눈 이유.** Docker는 명령마다 층(layer)을 만들고 캐시한다. 어떤 층이 바뀌면 **그 아래 층은 모두 다시 실행된다.** 소스를 먼저 복사하면 코드 한 줄만 고쳐도 라이브러리 확인부터 다시 한다. 설정 파일을 위에 두면 소스만 고쳤을 때 `COPY src`부터 실행된다.

**`sed`로 줄바꿈을 바꾸는 이유.** Windows에서 저장한 `gradlew`는 줄바꿈이 CRLF일 수 있다. 리눅스 컨테이너에서는 이 파일이 실행되지 않으므로 LF로 바꾼다.

**`USER 1000`의 이유.** 앱을 관리자(root)로 실행하지 않아야 공격당했을 때 피해가 작다. 일반 사용자는 `/app` 안에 폴더를 만들 수 없어서, `uploads`는 `USER`보다 먼저 만들고 주인을 바꿔 둔다.

프런트엔드도 구조가 같다. `node:24-alpine`에서 `npm ci`와 `npm run build`를 하고, 결과물만 새 이미지로 옮긴다. 이때 `next.config.mjs`에 `output: "standalone"`이 있어야 한다. 이 설정이 실행에 필요한 파일만 모은 `.next/standalone` 폴더를 만들고, Dockerfile이 그 폴더를 복사하기 때문이다.

### 4단계: 컨테이너끼리 연결하기 (localhost의 함정)

오늘 가장 중요했던 부분이다. 로컬에서 개발할 때 DB 주소는 `localhost:3306`이었다. 이 주소를 그대로 두고 Spring을 컨테이너로 띄우면 **DB에 연결되지 않는다.**

컨테이너는 격리된 공간이라 자기만의 `localhost`가 있다. `board-backend` 안에서 `localhost:3306`은 내 PC도, MySQL 컨테이너도 아닌 **`board-backend` 자기 자신**이다. 그 안에는 MySQL이 없다.

```mermaid
flowchart LR
    subgraph E[Docker Engine]
        B["board-backend<br/>Spring 8080"]
        M["mysql<br/>MySQL 3306"]
        B -->|"O  mysql:3306"| M
        B -.->|"X  localhost:3306"| B
    end
```

답은 **컨테이너 이름을 주소로 쓰는 것**이다.

```yaml
SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/app   # localhost가 아니라 서비스 이름 mysql
```

이름으로 찾으려면 두 컨테이너가 같은 네트워크에 있어야 한다. 네트워크 종류에 따라 결과가 다르다.

| 네트워크 | 이름으로 접속 |
|----------|---------------|
| 기본 bridge (`docker run`만 했을 때) | 안 됨, IP로만 가능 |
| 직접 만든 네트워크 (`docker network create`) | 됨 |
| Compose가 만든 네트워크 | 됨, 자동으로 만들어 줌 |

포트도 주의할 점이 있다. 컨테이너끼리는 **컨테이너의 포트**로 통신한다. MySQL을 `-p 3307:3306`으로 열었어도 Spring은 `mysql:3306`으로 접속한다. 앞의 3307은 내 PC에서 들어올 때만 쓰는 번호다.

### 5단계: compose로 한 번에 실행하기

컨테이너가 4개면 `docker run`도 네 번이고, 네트워크와 볼륨도 따로 만들어야 한다. 이것을 `compose.yaml` 하나로 옮긴다. (수업 코드에서 핵심만 남김)

```yaml
name: board

services:
  nginx:
    image: nginx:alpine
    ports: ["80:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on:
      frontend: { condition: service_started, restart: true }
      backend: { condition: service_started, restart: true }

  frontend:
    build: ../frontend

  backend:
    build: .
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/app
      SPRING_DATASOURCE_USERNAME: app
      SPRING_DATASOURCE_PASSWORD: "${DB_PASSWORD:?.env 파일에 DB_PASSWORD를 적어 주세요}"
    volumes: ["uploads:/app/uploads"]
    depends_on:
      mysql: { condition: service_healthy }

  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: app
      MYSQL_USER: app
      MYSQL_PASSWORD: "${DB_PASSWORD}"
      MYSQL_ROOT_PASSWORD: "${DB_PASSWORD}"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./db/schema.sql:/docker-entrypoint-initdb.d/1-schema.sql:ro
      - ./db/data.sql:/docker-entrypoint-initdb.d/2-data.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uapp -p$$MYSQL_PASSWORD"]
      interval: 5s
      retries: 20

volumes:
  mysql-data:
  uploads:
```

전체 구조는 이렇다.

```mermaid
flowchart TD
    U["브라우저<br/>http://localhost"] -->|80| N[nginx]
    subgraph D["board_default 네트워크"]
        N -->|"/api/ 주소"| B["backend<br/>Spring 8080"]
        N -->|"나머지 주소"| F["frontend<br/>Next.js 3000"]
        B -->|"mysql:3306"| M[mysql]
    end
    B --- V1[("uploads 볼륨")]
    M --- V2[("mysql-data 볼륨")]
```

**밖으로 여는 문은 nginx 하나다.** `ports`가 있는 서비스는 nginx뿐이다. nginx가 주소를 보고 `/api/`는 Spring으로, 나머지는 Next.js로 보낸다. 이런 역할을 **리버스 프록시**라고 한다. DB는 `backend`만 접속하면 되니 밖으로 열지 않는다.

여기서 4단계의 함정이 한 번 더 나온다. `next.config.mjs`에는 `/api` 요청을 `http://localhost:8080`으로 넘기는 개발용 설정이 있다. 컨테이너 안에서는 이 주소도 Next.js 컨테이너 자신이라 쓸 수 없다. 하지만 nginx가 `/api/`를 먼저 Spring으로 보내므로 이 설정까지 오지 않는다.

**"켜짐"과 "준비됨"은 다르다.** Compose는 기본적으로 컨테이너가 켜지기만 하면 다음 것을 켠다. MySQL은 켜진 뒤에도 초기화할 시간이 필요해서, Spring이 먼저 접속하면 실패할 수 있다. 그래서 `healthcheck`로 5초마다 상태를 확인하고, `service_healthy`가 된 다음 `backend`를 켠다.

| condition | 기다리는 시점 | 여기서 쓴 곳 |
|-----------|---------------|--------------|
| `service_started` | 컨테이너가 켜질 때까지 | nginx → frontend, backend |
| `service_healthy` | healthcheck를 통과할 때까지 | backend → mysql |

**비밀번호는 `.env`에 둔다.** `compose.yaml`은 저장소에 올라가므로 값을 적지 않는다. `.env`는 `.gitignore`와 `.dockerignore`에 모두 넣어서 저장소에도, 이미지에도 들어가지 않게 했다. `:?` 문법은 값이 없으면 실행을 멈춘다. `DB_PASSWORD` 없이 `docker compose config`로 검사하니 실제로 이렇게 나왔다.

```text
error while interpolating services.backend.environment.SPRING_DATASOURCE_PASSWORD:
required variable DB_PASSWORD is missing a value: .env 파일에 DB_PASSWORD를 적어 주세요
```

### 6단계: 데이터는 언제 남고 언제 사라질까

컨테이너 안에 쓴 파일은 컨테이너를 지우면 함께 사라진다. 남아야 하는 데이터는 볼륨에 둔다.

| 명령 | 컨테이너 | 네트워크 | DB·사진 볼륨 |
|------|----------|----------|--------------|
| `docker compose stop` | 멈춤 (남아 있음) | 유지 | 유지 |
| `docker compose down` | 삭제 | 삭제 | **유지** |
| `docker compose down -v` | 삭제 | 삭제 | **삭제** |

볼륨이 남기 때문에 생기는 함정도 있다. `MYSQL_PASSWORD` 같은 환경 변수와 초기 SQL 파일은 **DB를 처음 만들 때만** 쓰인다. 나중에 `.env`의 비밀번호를 바꾸면 Spring은 새 비밀번호로 접속하는데 MySQL에는 옛 비밀번호가 남아 있어 접속이 거부된다. `schema.sql`을 고쳐도 반영되지 않는다. 실습이라면 `down -v`로 지우고 다시 만들면 되지만, 데이터도 모두 사라진다.

## 결과 (Result)

이제 실행 명령은 하나다.

```bash
docker compose up -d --build   # http://localhost 로 접속
```

| 항목 | Before | After |
|------|--------|-------|
| 상대방이 설치할 것 | JDK, Node.js, MySQL 등 하나씩 | Docker 하나 |
| 실행 방법 | DB, 백엔드, 프런트를 따로 실행 | 명령 한 줄로 컨테이너 4개 |
| DB 준비 | 직접 설치하고 테이블 생성 | 처음 켤 때 SQL 파일 자동 실행 |
| 밖으로 여는 포트 | 3000, 8080, 3306 | 80 하나 |

위 방식은 `--build`로 이미지를 직접 만들기 때문에 소스 코드가 필요하다. 만든 이미지를 Docker Hub 같은 저장소에 올려 두면, 상대방은 소스 없이 **pull 받아 실행**할 수 있다.

이미지 크기도 확인했다. (`docker images`의 DISK USAGE)

| 이미지 | 크기 |
|--------|------|
| `eclipse-temurin:21-jdk` (빌드용) | 729MB |
| `eclipse-temurin:21-jre` (실행용) | 462MB |
| `board-backend` (최종) | 591MB |
| `node:24-alpine` | 244MB |
| `board-frontend` (최종) | 293MB |

실행용 바탕을 JDK에서 JRE로 바꾼 것만으로 **267MB**(약 37%)가 줄었다. 앱까지 담은 최종 이미지가 JDK 이미지 하나보다도 작다.

### 배운 점

- **컨테이너의 `localhost`는 컨테이너 자신이다.** 다른 컨테이너는 이름으로 부른다.
- **Dockerfile은 순서가 성능이다.** 잘 안 바뀌는 것을 위에, 자주 바뀌는 것을 아래에 둔다.
- **켜진 것과 준비된 것은 다르다.** DB처럼 초기화가 필요한 서비스는 healthcheck로 기다린다.
- **컨테이너는 버려도 되게, 데이터는 볼륨에.** `down`과 `down -v`는 글자 하나 차이지만 결과가 전혀 다르다.

### 다음 단계: AWS

두 번째 질문인 "여러 사람이 같은 데이터를 보려면?"은 아직 남아 있다. 내일은 AWS에서 리눅스 컴퓨터를 빌려 Docker를 설치하고, 오늘 만든 이미지를 그 위에서 실행한다. 오늘의 구성은 AWS에 이렇게 이어진다. (수업 코드의 주석 기준)

| 오늘 (내 PC) | 내일 (AWS) |
|--------------|------------|
| nginx 컨테이너 | ALB |
| frontend, backend 컨테이너 | EC2 |
| mysql 컨테이너 | RDS |
| uploads 볼륨 | S3 |
| `.env` | Secrets Manager |

## 더 학습하면 좋은 개념

- **이미지 레지스트리 (Docker Hub, Amazon ECR)** — 만든 이미지를 올리고 받는 저장소다. 내 PC의 이미지를 AWS 서버로 옮기려면 꼭 거치게 된다.
- **멀티 플랫폼 빌드 (`docker buildx`)** — 이미지는 CPU 종류를 탄다. Mac에서 만들어 Intel 서버에 올릴 때 생기는 오류를 이해할 수 있다.
- **네임스페이스와 cgroup** — 컨테이너 격리를 실제로 만드는 리눅스 기능이다. 컨테이너가 가상 머신보다 가벼운 이유를 알 수 있다.
- **CI/CD (GitHub Actions)** — 코드를 push하면 이미지 빌드와 배포까지 자동으로 이어지게 한다. 오늘 만든 Dockerfile이 그 출발점이다.
- **컨테이너 오케스트레이션 (Kubernetes, ECS)** — Compose는 주로 서버 한 대에서 쓴다. 서버 여러 대에 컨테이너를 나누고 자동으로 되살리려면 이 도구가 필요하다.

## 참고 자료

- [Docker 공식 문서 - What is Docker?](https://docs.docker.com/get-started/docker-overview/)
- [Docker 공식 문서 - Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker 공식 문서 - Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker 공식 문서 - Build cache](https://docs.docker.com/build/cache/)
- [Docker 공식 문서 - Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Docker 공식 문서 - Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Docker 공식 문서 - Control startup order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Docker 공식 문서 - Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker 공식 문서 - docker compose down](https://docs.docker.com/reference/cli/docker/compose/down/)
- [Docker 공식 문서 - Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
- [Docker Hub - MySQL 공식 이미지](https://hub.docker.com/_/mysql)
