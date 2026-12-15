# DuckSpace 백엔드 개발 가이드

[← README로 돌아가기](../README.md)

## 로컬 실행

로컬 실행과 **테스트 모두** MySQL 이 필요합니다.

```bash
# 1. 개발(duckspace) 및 테스트(duckspace_test) DB 동시 생성
docker compose up -d

# 2. 로컬 서버 실행 (기본 프로필: local)
./gradlew bootRun
```

> **Swagger UI 확인**: `http://localhost:8080/swagger-ui.html`

**`./gradlew test` 도 MySQL 로 돕니다.** `docker compose up -d` 를 먼저 하지 않으면 테스트가 전부 실패합니다.
H2 를 쓰지 않는 이유는 **운영(MySQL)과 미묘하게 다르게 동작하는 지점** 때문입니다 — 실제로 enum 을
varchar 로 매핑할 때 H2 가 잘못된 check 제약을 만들어 INSERT 가 전부 실패한 적이 있습니다.

<details>
<summary>Docker 없이 로컬에 설치된 MySQL 을 쓰는 경우</summary>

`docker/mysql-init/README-local-mysql.sql` 에 DB·계정 생성 SQL 이 있습니다.

```bash
mysql -uroot -p < docker/mysql-init/README-local-mysql.sql
```

`duckspace` 와 `duckspace_test` 두 DB 가 만들어집니다. 이미 `docker compose up -d` 를 돌린 뒤라면
초기화 스크립트가 **볼륨이 비어 있을 때만** 실행되므로, `Unknown database 'duckspace_test'` 가 날 때도
같은 SQL 을 직접 넣어주면 됩니다.

</details>

## 환경 변수 (.env)

프로젝트 루트 디렉토리에 `.env` 파일을 생성하고 필요한 키를 작성해 주세요.

*(API 키가 없어도 서버 부팅은 가능하나, 배경 제거 및 관련 AI 기능만 제한됩니다.)*

```env
REMOVEBG_API_KEYS=your_key_1,your_key_2
OPENAI_API_KEY=your_openai_key
```

> ⚠️ **remove.bg 무료 플랜은 계정당 월 50회, `preview`(0.25MP) 전용입니다.**
> 키를 넣은 상태로 사진 업로드를 누르면 **진짜 크레딧이 나갑니다.** 반복 테스트가 필요하면
> 키를 비워두세요 — 키가 없으면 배경 제거만 건너뛰고 원본이 그대로 저장됩니다.
> 서로 다른 계정의 키를 콤마로 여러 개 넣으면 하나가 소진(402)될 때 다음 키로 자동 전환됩니다.

## 패키지 구조

```text
com.duckspace
├── global/                  # 공통 인프라
│   ├── auth/                # JwtTokenProvider, JwtAuthenticationFilter, AuthUser
│   ├── config/               # Security, CORS, Swagger, JpaAuditing
│   ├── entity/               # BaseTimeEntity
│   ├── exception/            # BaseErrorCode, BusinessException, GlobalExceptionHandler
│   ├── filter/                # TraceIdFilter
│   ├── response/              # ApiResponse
│   └── support/               # Paging(커서 페이징), LikeEscaper, ServiceZone, openai/
└── domain/                  # 비즈니스 도메인
    └── <domain>/
        ├── controller/
        ├── service/
        ├── repository/
        ├── entity/
        ├── dto/               # request/, response/
        └── exception/          # <domain>ErrorCode
```

## 공통 응답 포맷

모든 API 응답은 통합 규격인 `ApiResponse` 객체를 통해 일관되게 반환됩니다.

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "traceId": "a1b2c3d4-..."
}
```

## Spring Boot 4 주의

> Spring Boot **4.x** 라 3.x 와 다른 점이 있습니다 — Jackson 은 `tools.jackson.*`(Jackson 3),
> 웹 스타터는 `spring-boot-starter-webmvc`, 테스트 슬라이스 어노테이션도 패키지가 바뀌었습니다.
> 서드파티 라이브러리를 추가할 때는 Boot 4 호환 여부를 먼저 확인해 주세요.
