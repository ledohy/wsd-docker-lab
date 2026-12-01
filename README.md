# 웹서비스설계 13주차 Docker 실습 (wsd13ko)

nginx 기본 이미지에 정적 페이지(`index.html`) 하나를 넣어 Docker 이미지로 만들고, 컨테이너로 실행하는 실습입니다.

- 학번 / 이름: 202219423 / 이동현
- 실습 환경: macOS 27.2.1 beta (Apple Silicon), Docker Desktop 4.100.1 (Engine 29.9.3)

## 파일 구성

| 파일 | 역할 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine` 위에 `index.html`을 `/usr/share/nginx/html/index.html`로 `COPY` |
| `.dockerignore` | `Dockerfile`, `index.html` 외의 파일을 빌드 컨텍스트에서 제외 |
| `index.html` | 제공할 웹페이지 (현재 v2) |

## 실행 방법

이 폴더에서 Docker Desktop(또는 Docker Engine)을 실행한 상태로 진행합니다.

```bash
# 1. 이미지 빌드
docker build -t wsd13ko:v2 .

# 2. 컨테이너 실행 (호스트 18383 → 컨테이너 80)
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2

# 3. 확인
docker ps --filter name=wsd13ko-
```

브라우저에서 http://127.0.0.1:18383 에 접속하면 `Release v2 is online.`이 표시됩니다.

실습에서 사용한 포트는 다음과 같습니다. 컨테이너 포트는 모두 80입니다.

| 컨테이너 | 이미지 | 호스트 포트 |
|---|---|---|
| wsd13ko-a | wsd13ko:v1 | 18381 |
| wsd13ko-b | wsd13ko:v1 | 18382 |
| wsd13ko-v2 | wsd13ko:v2 | 18383 |

## 정리

```bash
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## v1 → v2 변경 내용

`index.html`의 제목 한 줄만 바꿨습니다.

```diff
- <h1>Release v1 is online.</h1>
+ <h1>Release v2 is online.</h1>
```

| 커밋 | 내용 |
|---|---|
| `49ee8f2` | v1: 시작 코드 (Release v1 is online.) |
| `5e0aed6` | v2: Release v2 is online. |

로컬 파일만 수정해서는 실행 중인 v1 컨테이너가 바뀌지 않습니다. 수정 후 `docker build`로 새 이미지(`wsd13ko:v2`)를 만들고, 그 이미지로 새 컨테이너를 실행해야 v2가 반영됩니다.
