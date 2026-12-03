# 웹서비스설계 13주차 Docker 실습

곽우현 (202446609)

작은 HTML 페이지를 Nginx 기반 Docker 이미지로 만들고, 컨테이너 실행, 포트 연결, 컨테이너 사이 파일 격리, 재시작과 재생성 차이, v1에서 v2로 바꾸는 과정을 직접 확인한 실습입니다. 결과와 캡처는 LMS 에 낸 보고서 PDF 에 정리했습니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine` 기본 이미지 위에 `COPY index.html /usr/share/nginx/html/index.html` |
| `.dockerignore` | `Dockerfile`, `index.html` 만 빌드에 보내고 나머지는 제외 |
| `index.html` | 실습 페이지. 실습 6 에서 제목을 v2 로 바꾼 상태 |
| `README.txt` | 제공된 시작 안내 (수정하지 않음) |

## 실행 방법

Docker Desktop(또는 Docker Engine)을 켜고 Linux 컨테이너 환경에서 이 폴더로 이동한 뒤 실행합니다. 첫 실행 때는 `nginx:1.28-alpine` 이미지를 받아야 해서 인터넷이 필요합니다.

```powershell
git clone https://github.com/zoe6rain/webservice-week13-docker.git
cd webservice-week13-docker
docker version
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 을 열면 `Release v2 is online.` 이 보입니다. 호스트의 18383번 포트가 컨테이너 안 Nginx 의 80번 포트로 연결됩니다.

v1 을 보고 싶으면 첫 커밋으로 돌아가서 빌드합니다.

```powershell
git checkout HEAD~2 -- index.html     # 또는 아래 커밋 기록의 v1 커밋
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
git checkout main -- index.html       # 다시 v2 로
```

정리할 때는 만든 컨테이너와 이미지 태그만 지웁니다.

```powershell
docker stop wsd13ko-a wsd13ko-v2
docker rm wsd13ko-a wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
```

## 실습에서 쓴 이름과 포트

| 구분 | 이름 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| 이미지 | `wsd13ko:v1`, `wsd13ko:v2` | - |
| 컨테이너 A (v1) | `wsd13ko-a` | 18381 → 80 |
| 컨테이너 B (v1) | `wsd13ko-b` | 18382 → 80 |
| v2 컨테이너 | `wsd13ko-v2` | 18383 → 80 |

포트 충돌은 없어서 안내된 포트를 그대로 썼습니다.

## v1 → v2 변경 내용

`index.html` 의 제목 한 줄만 바꿨습니다.

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

| 커밋 | 내용 |
|---|---|
| `제공 시작 코드 (v1)` | 받은 시작 코드 그대로 (v1) |
| `실습 6: 제목 문구 v1 -> v2` | 위 한 줄 수정 |
| `README 추가` | 이 문서 |

파일만 고쳐서는 실행 중인 v1 컨테이너가 바뀌지 않았고, `docker build -t wsd13ko:v2 .` 로 새 이미지를 만든 뒤 새 컨테이너를 실행해야 v2 가 보였습니다. `COPY` 는 빌드할 때 파일을 이미지 안에 복사할 뿐이라 내 폴더 파일과 계속 연결되어 있지 않기 때문입니다.

## 실행 환경

Windows 11 Home, Intel Core Ultra 5 125H, Docker Desktop 4.100.1 (Client·Engine 29.9.3, linux/amd64)

## AI 사용

Claude 를 사용했습니다. 처음 보는 출력(304, 172.17.0.1, 빌드의 CACHED 등)의 의미와 이미지·컨테이너 개념을 정리할 때, 각 단계의 실행 전 예상을 적을 때 설명을 참고했고, README·보고서 초안과 캡처 강조 표시에 사용했습니다. 실습 명령은 모두 제 PC 에서 직접 실행하고 결과를 확인했습니다.
