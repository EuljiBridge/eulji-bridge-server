# Eulji Bridge — Server

을지브릿지 백엔드 API 서버

## 기술 스택
- **Java 17 (LTS) + Spring Boot 3**
- Gradle
- **Spring Data JPA** (Hibernate) + **Flyway** (버전 마이그레이션)
- **MySQL 8.0** (InnoDB, utf8mb4) — 적합성 검증: [PM/verify/RESULT.md](https://github.com/EuljiBridge/PM/blob/main/verify/RESULT.md)
- Redis (세션·인증코드 TTL·알림 큐)
- Spring Security (JWT 인증)
- AWS S3, GitHub Actions

## 패키지 구조
```
src/main/java/com/euljibridge/server/
├── common/        security · annotation · exception · interceptor · dto
├── modules/        auth · user · community · directory · mentorship ·
│                   job · leave · study · notification · admin
├── infra/          redis · storage(S3) · mailer(SES) · push(FCM)
└── scheduler/      @Scheduled 배치 작업

src/main/resources/
└── db/migration/   Flyway 버전 마이그레이션 (V1__init.sql, ...)
```

## 문서
기획·운영 문서는 [`EuljiBridge/PM`](https://github.com/EuljiBridge/PM) 레포에 있다.
- [04. 백엔드 기능 명세](https://github.com/EuljiBridge/PM/blob/main/docs/pm/04_기능명세_백엔드.md)
- [08. API 계약](https://github.com/EuljiBridge/PM/blob/main/docs/pm/08_API_계약.md)
- [10. 페어링 배정표](https://github.com/EuljiBridge/PM/blob/main/docs/pm/10_페어링_배정표.md) — 파드 구성

## 브랜치 전략
`main`(배포) ← `develop`(통합) ← `feature/{기능ID}-{요약}`

## 시작하기

개발환경은 **서주원(BE 팀장)이 초기 세팅**하고, 팀원은 레포를 clone해서 작업한다. 환경 설정 변경은 팀장이 PR로 반영한다.

```bash
git clone https://github.com/EuljiBridge/eulji-bridge-server.git
cd eulji-bridge-server
```

이후 실행 명령은 초기 세팅 PR에서 이 README에 확정한다.

<!-- 초기 세팅 기준: Spring Initializr · Gradle · Java 17 · Spring Boot 3 · Spring Web, Spring Data JPA, Spring Security, MySQL Driver, Flyway, Validation -->
