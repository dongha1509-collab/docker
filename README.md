# Docker 실습: Nginx 정적 페이지 이미지 만들기 (웹서비스설계 13주차)

작은 HTML 페이지를 Nginx 이미지에 넣어서 v1으로 실행하고, 문구를 v2로 바꿔 다시 실행하는 실습 저장소입니다.

## 파일 구성

- `Dockerfile`: nginx:1.28-alpine 이미지에 index.html을 복사함
- `.dockerignore`: Dockerfile과 index.html만 빌드에 포함함
- `index.html`: 현재 페이지 (v2 문구)

## 실행 방법

Docker Desktop을 켠 뒤, 이 저장소 폴더에서 아래 명령을 실행함.

### v1 실행

```
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
```

접속: http://127.0.0.1:18381

### v2 실행

v2는 v1과 같은 `index.html`을 쓰되, 문구를 바꾼 뒤 다시 빌드함.

```
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

접속: http://127.0.0.1:18383

### 정리

```
docker stop wsd13ko-a wsd13ko-v2
docker rm wsd13ko-a wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
```

## v1 → v2 변경 내용

- `index.html`의 `<h1>` 문구를 `Release v1 is online.`에서 `Release v2 is online.`으로 바꿈.
- 파일만 고치면 이미 실행 중인 컨테이너는 바뀌지 않음. 이미지를 다시 빌드해야 새 내용이 들어감.
- 기존 v1 컨테이너는 v1 이미지로 만들어졌기 때문에 자동으로 v2가 되지 않음. v2는 새 컨테이너를 18383 포트로 띄워서 확인함.