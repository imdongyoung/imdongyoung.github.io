---
title: Docker 명령어
date: 2026-12-23
category: Docker
description: Docker 명령어 모음
tags: [docker]
---

# 상황별 Docker Compose 명령어 정리

Spring Boot 앱, PostgreSQL, Redis를 Docker Compose로 운영할 때 자주 쓰는 명령어를 상황별로 정리함. 모든 명령은 **서버**에서 실행함.

> `my-app`, `app`, `/health` 같은 이름은 예시임. 자신의 프로젝트에 맞게 바꿔서 쓰면 됨.

<br>

## 준비

```bash
cd ~/my-app
```

긴 명령을 `dc`로 줄여 씀. 한 번만 등록하면 됨.

```bash
echo "alias dc='docker compose -f ~/my-app/docker-compose.prod.yaml'" >> ~/.bashrc && source ~/.bashrc
```

| 서비스 이름 | 역할 |
| --- | --- |
| `app` | 앱 (Spring Boot) |
| `postgres` | DB |
| `redis` | Redis |


<br>

## 실행과 배포

| 상황 | 명령어 |
| --- | --- |
| 상태 확인 | `dc ps` |
| 새 코드 배포 | `git pull && dc up -d --build` |
| `.env`를 바꿨을 때 | `dc up -d` |
| 앱만 껐다 켜기 (설정 변경 없음) | `dc restart app` |
| 앱만 멈추기 | `dc stop app` |
| 앱만 다시 켜기 | `dc start app` |
| 전체 내리기 (데이터 유지) | `dc down` |
| 전체 다시 띄우기 | `dc up -d` |

> `restart`는 바뀐 `.env`를 읽지 않음. `.env`를 고쳤다면 `dc up -d`를 써야 함.

> DB 이름, 사용자, 비밀번호는 처음 실행할 때 DB에 저장됨. 나중에 `.env`에서만 바꾸면 앱이 DB에 접속하지 못함.

<br>

## 로그

실시간으로 보기 (`Ctrl+C`로 종료)

```bash
dc logs -f --tail 100 app
```

최근 10분만 보기

```bash
dc logs --since 10m app
```

에러만 찾기

```bash
dc logs app | grep -E "ERROR|Exception"
```

DB 로그

```bash
dc logs --tail 50 postgres
```

> 로그에는 사용자 정보가 있을 수 있으니 공유하기 전에 확인해야 함.

<br>

## DB와 Redis 접속

DB (`\q`로 나가기)

```bash
dc exec postgres sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"'
```

Redis 컨테이너 (`exit`로 나가기)

```bash
dc exec redis sh
```

| psql 입력 | 기능 |
| --- | --- |
| `\dt` | 테이블 목록 |
| `\d 테이블이름` | 테이블 구조 |
| `\q` | 나가기 |

<br>

## 백업

새 버전을 배포하기 전에 백업해 두면 안전함.

```bash
mkdir -p backups && dc exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -Fc "$POSTGRES_DB"' > backups/$(date +%Y%m%d-%H%M%S).dump
```

백업 파일에는 실제 데이터가 들어 있으므로 git에 올리지 않고, 서버 밖에도 한 부 보관해야 함.

<br>

## 용량과 자원

| 상황 | 명령어 |
| --- | --- |
| CPU·메모리 사용량 | `docker stats --no-stream` |
| Docker가 쓰는 디스크 용량 | `docker system df` |
| 서버의 남은 디스크 | `df -h /` |
| 예전 빌드 이미지 정리 | `docker image prune` |
| 빌드 캐시 정리 | `docker builder prune` |

정리 명령 두 개는 DB 데이터를 지우지 않음.

<br>

## 실행하면 안 되는 명령어

| 명령어 | 이유 |
| --- | --- |
| `dc down -v` | DB 데이터가 모두 지워짐 |
| `docker volume rm ...`, `docker volume prune -a` | DB가 저장된 볼륨이 지워질 수 있음 |
| `docker system prune -a --volumes` | 쓰지 않는 이미지와 볼륨을 한꺼번에 지움. 같은 서버의 다른 서비스 것도 지워질 수 있음 |

<br>

## 서비스가 안 될 때 확인하는 순서

1. 모든 컨테이너가 `healthy`인지 확인함. (`healthcheck`를 설정한 경우)

   ```bash
   dc ps
   ```

2. 아니라면 앱 로그에서 에러를 찾음.

   ```bash
   dc logs --tail 100 app
   ```

3. 모두 정상이면 앱이 직접 응답하는지 확인함.

   ```bash
   curl -s http://127.0.0.1:8080/health
   ```

4. 여기서는 되는데 외부에서만 안 되면 Docker가 아니라 앞단(Nginx, 터널, 방화벽, DNS)을 확인함.

`restart: unless-stopped`를 설정했다면 서버를 재부팅해도 컨테이너가 자동으로 다시 켜짐. 단, `stop`이나 `down`으로 직접 내린 것은 다시 켜야 함.
