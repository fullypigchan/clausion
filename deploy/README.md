# 데모 서버 구성

데모 서버(AWS EC2 1대, 메모리 2GB)에서 실제로 쓰는 파일입니다.

| 파일 | 내용 |
| --- | --- |
| `docker-compose.yml` | PostgreSQL · Redis · Spring Boot 백엔드 · Caddy 컨테이너 구성 |
| `Caddyfile` | HTTPS 인증서 자동 발급, `/api` 와 채팅 웹소켓만 백엔드로 전달 |

- 화면은 Vercel 에 따로 배포하고, 이 서버는 API 만 제공합니다. 화면과 API 의 주소가 달라 CORS 허용 주소를 Vercel 주소 하나로 제한했습니다.
- 비밀값(DB 비밀번호, JWT 서명 키)은 서버의 `clausion.conf` 에만 두고 레포에는 올리지 않습니다. 실행은 `docker compose --env-file clausion.conf up -d` 입니다.
- 서버에서는 빌드하지 않습니다. [`deploy.yml`](../.github/workflows/deploy.yml) 워크플로가 GitHub 러너에서 jar 를 빌드해 `app.jar` 로 전송하고 백엔드 컨테이너만 재시작합니다.
- 같은 서버에 Bideo 데모도 함께 돌아가서, `Caddyfile` 에 Bideo 주소가 같이 들어 있습니다.
