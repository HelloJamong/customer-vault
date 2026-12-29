# 메이저 버전 전환 계획

작성일: 2026-12-29 · 기준 버전: 26.11.4 + 보안 패치·Node.js 24 전환 작업분

한 릴리즈에는 메이저 전환을 하나만 담습니다. 문제가 생겼을 때 원인을 좁히고 되돌리기 쉽게 하기 위해서입니다.

## 순서

| 순서 | 대상 | 현재 → 목표 | 이유 | 위험도 |
|---|---|---|---|---|
| 1 | archiver, @nestjs/cli | 7 → 8, 11 → 12 | 남은 npm 취약점(moderate 6건) 해소 | 낮음 |
| 2 | MariaDB | 10.11 → 11.8 LTS | 10.11 지원 종료 2028-02-16 | 높음 (데이터) |
| 3 | Prisma | 5.22 → 6 → 7 | 5.x는 두 세대 이전 버전 | 높음 (DB 접근 전체) |
| 4 | NestJS | 11 → 12 | 관련 패키지 동시 전환 필요 | 중간 |
| 5 | Vite, MUI | 7 → 8, 7 → 9 (MUI X 8 → 9) | 최신화 | 중간 (화면) |
| 6 | ESLint, TypeScript | 9 → 10, 5.9 → 7 | 개발 도구, 운영 영향 없음 | 낮음 |

## 공통 완료 조건

- 백엔드 `npm run test:all`, 프론트엔드 `npm run lint && npm run build` 통과
- `npm audit`에 새 취약점 없음
- DB·문서 백업을 실행하고 복원까지 확인
- 오프라인 업그레이드 스크립트(`scripts/offline-upgrade.sh`)로 이전 릴리즈에서 올려 확인

현재 E2E는 3건(상태 확인, 미인증 차단, 최초 비밀번호 변경)뿐입니다. 2번 작업 전에 고객사 수정, 가상 PC 이미지 재제작, 백업 실행 E2E를 먼저 추가합니다.

## 1. archiver 8, @nestjs/cli 12

- archiver 8은 `archiver('tar', …)` 함수가 없고 `TarArchive` 클래스를 사용합니다. 수정 위치는 `backend/src/backup/backup.service.ts`의 두 곳입니다.
- 확인함: CommonJS로 컴파일한 `new TarArchive({ gzip: true })` 코드가 Node.js 24.24.0에서 한글 파일명을 포함해 정상 동작
- @nestjs/cli 12는 NestJS 12 본체와 따로 올릴 수 있는지 먼저 확인하고, 안 되면 4번에서 함께 올립니다. 개발 의존성이라 운영 이미지에는 들어가지 않습니다.
- 되돌리기: 이전 이미지로 복귀

## 2. MariaDB 11.8 LTS

12.3 LTS(지원 종료 2029-06-12)도 후보입니다. 11.8(2028-06-04)은 10.11보다 지원 기간이 약 4개월 길 뿐이므로, **착수 시점에 12.3을 우선 검토**합니다.

### 리허설 결과 (2026-12-29, 임시 컨테이너)

| 확인 항목 | 11.8.10 | 12.3.4 |
|---|---|---|
| 10.11.20 데이터 디렉터리 업그레이드 (테이블 28개, 한글, 콜레이션 유지) | 정상 | 정상 |
| 앱 E2E 3건 (Prisma 5.22) | 헬스체크 수정 후 통과 | 헬스체크 수정 후 통과 |
| 앱의 DB 백업 | 정상 | 정상 |

운영 규모의 데이터와 동시 접속은 시험하지 않았습니다.

### 필요한 변경

- **헬스체크**: 11 이상 이미지에는 `mysqladmin`이 없어 DB가 unhealthy가 되고 백엔드가 기동하지 않습니다. `docker-compose.yml`과 `docker-compose.offline.yml`에서 `mariadb-admin`으로 바꿉니다.
- **시스템 테이블 갱신**: `MARIADB_AUTO_UPGRADE=1`을 추가합니다.
- **동시 수정**: `innodb_snapshot_isolation`이 켜져 있어 동시 수정 시 `ERROR 1020`이 새로 발생할 수 있습니다. `backend/src/customers/customers.service.ts`의 트랜잭션 3곳과 `legacy-support-log-converter.ts`를 동시 요청으로 시험하고, 필요하면 409로 변환합니다.
- **이미지 태그**: compose, CI, 오프라인 스크립트와 배포 보안 테스트의 태그를 함께 바꿉니다.

### 되돌리기

MariaDB는 메이저 다운그레이드를 공식 지원하지 않습니다. 리허설에서 10.11이 업그레이드된 데이터로 기동은 했지만 InnoDB 오류를 남겼으므로 사용하지 않습니다.

**현재 `offline-upgrade.sh`의 자동 롤백은 compose와 .env만 되돌립니다.** 이 전환에서는 이전 DB 이미지가 변환된 데이터를 열게 되므로, 착수 전에 롤백 절차를 다음과 같이 바꿔야 합니다.

1. 업그레이드 직전 서비스를 멈추고 `data/mariadb`를 별도로 보관
2. 실패 시 변환된 디렉터리를 치우고 보관본을 복원한 뒤 10.11로 기동
3. 전환 이후 입력된 데이터는 사라지므로, 확인이 끝날 때까지 사용자 접속을 막음

## 3. Prisma 5 → 6 → 7

**Prisma 8은 대상이 아닙니다.** 공식 전환 안내가 PostgreSQL과 MongoDB만 다룹니다. npm의 `latest`가 8.0.1이므로 `prisma@latest`로 설치하지 말고 `prisma@7`로 지정합니다.

### 6으로 전환

- 스키마에 `Bytes` 필드가 없어 `Buffer` 변경의 영향은 없을 것으로 보입니다. 비교적 작은 작업입니다.

### 7로 전환

- `@prisma/adapter-mariadb` 도입. `PrismaService` 생성자 수정과 연결 풀·타임아웃 값 재설정 필요
- `prisma.config.ts` 추가, `schema.prisma`의 `url` 이전, 클라이언트 생성 위치와 import 변경
- 공식 안내는 ESM 전환을 요구합니다. 현재 백엔드는 CommonJS이므로, CommonJS를 유지할 수 있는지 먼저 시제품으로 확인
- `backend/Dockerfile`의 `.prisma` 복사, `docker-entrypoint.sh`의 `migrate deploy`·`db execute --stdin`, 오프라인 스크립트의 migrate 명령 재검증
- 어댑터가 쓰는 드라이버의 TLS·인증 동작을 대상 MariaDB 버전에서 확인

되돌리기: 이 단계에 스키마 변경을 섞지 않으면 이전 이미지로 복귀할 수 있습니다.

## 4. NestJS 12

- 패키지는 ESM 전용이지만 앱은 CommonJS로 유지할 수 있습니다(`require(esm)`, Node.js 20.19/22.12 이상). Node.js 24 전환으로 조건을 충족합니다.
- `@nestjs/*` 패키지를 한 번에 올립니다. `@nestjs/schedule`이 고정하는 `cron` 버전에 맞춰 직접 의존성 `cron`도 조정합니다. 다르면 타입 오류로 빌드가 실패합니다.
- 확인할 부분: `onModuleInit` 호출 순서 변경(`PrismaService`의 초기 관리자 생성, `BackupService`의 스케줄 등록), 예외 필터의 오류 응답, 종료 시 요청 처리
- 되돌리기: 이전 이미지로 복귀

## 5. Vite 8, MUI 9

두 작업은 별도 릴리즈로 진행합니다.

- **Vite 8**: 번들러가 Rolldown으로 바뀝니다. `vite.config.ts`의 함수형 `manualChunks`는 지원 중단 예정이므로 `codeSplitting`으로 옮깁니다. 기본 지원 브라우저가 Chrome·Edge 111, Firefox 114, Safari 16.4로 올라가므로 폐쇄망 PC의 브라우저 버전을 먼저 확인합니다.
- **MUI 9**: 8은 없고 7에서 9로 올립니다. 지원 중단 props가 제거되므로 `InputProps` 계열 사용처(약 35곳)를 `slotProps`로 바꾸고, Grid 호환 래퍼 `frontend/src/mui-grid2.tsx`를 재검증합니다. 자동 화면 테스트가 없어 주요 화면은 직접 확인해야 합니다.

## 6. ESLint 10, TypeScript 7

- ESLint 9는 npm에서 지원 종료로 표시됩니다.
- `eslint-plugin-react-hooks`는 7.0.x로 묶어 두었습니다. 7.1에서 기존 코드 62곳이 새로 오류로 잡힙니다(`static-components` 47, `set-state-in-effect` 11, `immutability` 4). 이 코드를 정리한 뒤 제한을 풉니다.
- TypeScript 7은 typescript-eslint와 NestJS CLI의 지원 여부를 확인한 뒤 진행합니다.

## 참고

- [MariaDB 다운그레이드](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/downgrading-between-major-versions-of-mariadb) · [MariaDB 11.4 → 11.8](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/upgrading/mariadb-community-server-upgrade-paths/upgrading-from-mariadb-11-4-to-mariadb-11-8)
- [Prisma 6](https://www.prisma.io/docs/guides/upgrade-prisma-orm/v6) · [Prisma 7](https://www.prisma.io/docs/guides/upgrade-prisma-orm/v7) · [Prisma 8](https://www.prisma.io/docs/guides/upgrade-prisma-orm)
- [NestJS 12](https://docs.nestjs.com/migration-guide) · [Vite 8](https://vite.dev/guide/migration) · [MUI 9](https://mui.com/material-ui/migration/upgrade-to-v9/)
- [지원 종료일](https://endoflife.date/mariadb)
