# Eulji Bridge — Server

을지브릿지 백엔드 API 서버

## 기술 스택
- Node.js 20 + **NestJS**
- **MySQL 8.0** (InnoDB, utf8mb4) — 적합성 검증: [PM/verify/RESULT.md](https://github.com/EuljiBridge/PM/blob/main/verify/RESULT.md)
- Redis (세션·인증코드 TTL·알림 큐)
- Prisma 또는 TypeORM (마이그레이션 필수 — MySQL DDL 롤백 불가)
- AWS S3, GitHub Actions

## 문서
기획·운영 문서는 [`EuljiBridge/PM`](https://github.com/EuljiBridge/PM) 레포에 있다.
- [04. 백엔드 기능 명세](https://github.com/EuljiBridge/PM/blob/main/docs/pm/04_기능명세_백엔드.md)
- [08. API 계약](https://github.com/EuljiBridge/PM/blob/main/docs/pm/08_API_계약.md)
- [10. 페어링 배정표](https://github.com/EuljiBridge/PM/blob/main/docs/pm/10_페어링_배정표.md) — 파드 구성

## 브랜치 전략
`main`(배포) ← `develop`(통합) ← `feature/{기능ID}-{요약}`

## 시작하기
```bash
# TODO: S1 스프린트에 NestJS 프로젝트 스캐폴딩 (서주원)
```
