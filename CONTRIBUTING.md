# 협업 규칙

[← README로 돌아가기](README.md)

## Git

1. **Branch Rule**: 이슈 생성 후 이슈 번호를 포함하여 브랜치를 작성합니다.
   * Format: `<Type>/<Issue-Number>-<Slug>` (예: `feat/12-catalog-api`)

2. **Commit / PR Title Prefix**:
   * `[Feat]:` 새로운 기능 추가
   * `[Fix]:` 버그 수정
   * `[Refactor]:` 코드 리팩토링
   * `[Chore]:` 빌드 업무, 패키지 매니저 설정 등

3. **PR Process**: PR 템플릿(Issue / As-Is / To-Be)을 작성하고 Label 및 Assignee 지정 후 리뷰를 진행합니다. (`main` 브랜치 직접 커밋 금지)

## 코드 컨벤션

- **응답은 항상 `ApiResponse`** 로 반환합니다. `ResponseEntity` 를 직접 반환하지 않습니다.
  ```java
  return ApiResponse.success(data);   // 데이터 있음
  return ApiResponse.noContent();     // 데이터 없음 (DELETE 등)
  ```
- **에러코드는 도메인별 enum** 으로 만듭니다. `GlobalErrorCode` 에 도메인 에러를 추가하지 않습니다(3명이 같은 파일을 건드리면 충돌).
  ```java
  throw new BusinessException(CatalogErrorCode.SERIES_NOT_FOUND);
  ```
- 로그인 유저는 `@AuthenticationPrincipal AuthUser authUser` 로 꺼냅니다(JWT의 `userId` 만, DB 조회 없음).
- 엔티티는 `BaseTimeEntity` 를 상속해 `createdAt` / `updatedAt` 을 자동으로 채웁니다.
- 인증 없이 열 API 는 `SecurityConfig.PUBLIC_ENDPOINTS` 에 추가합니다. **기본은 전부 인증 필요**입니다.

## 영역 규칙

- **도메인 폴더는 담당자가 소유합니다.** 남의 도메인을 고쳐야 하면 먼저 물어봅니다. (담당은 [README](README.md#-백엔드-담당-도메인) 참고)
- `global/` 패키지는 상의 없이 수정하지 않습니다.

## 하지 말 것

- `.env`, API 키, `*.pem` 커밋
- `application.yml` 에 시크릿 **기본값** 넣기 — dev/prod 는 환경변수로 주입합니다
