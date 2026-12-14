## 구승율

대구대학교 AI학과 | Java & Spring 백엔드 · 인프라 · AI/ML 개발자

어릴 때 마인크래프트로 개발을 처음 접했고, 창업경진대회·창업동아리·대외활동을 거치며
아이디어에서 멈추지 않고 직접 서비스를 만들고 싶어 개발자가 되었습니다.
지금은 대구대학교 동아리 통합 플랫폼 DUING을 직접 개발·운영하며, Spring 백엔드부터 배포·백업 자동화까지 맡고 있습니다.

**📧 Mail.** role0606@naver.com · **🐙 GitHub.** [RublerubitZ](https://github.com/RublerubitZ)

&nbsp;

## 💻 Project

### 🏫 DUING (두잉) : 대구대학교 동아리 통합 플랫폼
`2026.05 – 현재` · 메인 개발자 (공동 기여자 2명) · 🌐 [duings.com](https://www.duings.com) · [GitHub](https://github.com/RublerubitZ/duing) · [개발 문서](https://github.com/RublerubitZ/duing/blob/develop/DEVELOPMENT.md) · [배포·운영 런북](https://github.com/RublerubitZ/duing/blob/develop/deploy/README.md)

**[프로젝트 개요]**
- 흩어져 있던 동아리 정보와 모집·지원·운영 업무를 한곳에 모은 실서비스.
- 재학생: 동아리 탐색·지원·면접 시간 선택 / 운영진: 모집 공고·지원자·면접·부원·회비 관리 / 총동연: 캠퍼스 소식·시설 예약 관리.

**[사용 기술]**
- Backend: Java 21 · Spring Boot 3.5 · Spring Security(JWT) · JPA · QueryDSL · Flyway · PostgreSQL(Supabase)
- Infra·CI: Docker · Caddy · AWS Lightsail · GitHub Actions(GHCR) · Cloudflare R2(DB 백업) · Sentry · Slack 알림
- Test: JUnit 5 · Testcontainers · RestAssured
- 기타: Next.js · TypeScript (프론트엔드)

**[역할] : 백엔드 설계·구현 + 인프라·운영 (메인 개발자, 프론트엔드 병행)**
- 병합 PR 1,612건 중 1,562건을 직접 작성. Spring Boot 백엔드(Flyway 마이그레이션 V1~V141)와 배포·운영을 주도하고 Next.js 프론트엔드도 함께 개발 (2026.12 기준)
- **도메인 API**: 모집·지원·면접(라운드 후보 조회 → 발송·재알림 → 가능 시간 응답 → 확정), 부원 초대 링크·가입 요청 일괄 승인, 회비 납부·연체 대시보드와 월 자동 발행·입금 거래 자동 매칭
- **시설 대관 도메인 신규 설계** ([#637](https://github.com/RublerubitZ/duing/pull/637), [#648](https://github.com/RublerubitZ/duing/pull/648)): 크롤 미러와 신청 데이터를 분리하고, 겹치는 승인 예약은 PostgreSQL `EXCLUDE` 제약으로 DB에서 거부
- **동시성·정합성**: 승인↔거절·매칭 확정↔관리자 취소 경합을 실스레드 테스트로 고정 ([#660](https://github.com/RublerubitZ/duing/pull/660)), `EXCLUDE` 위반을 409로 구분 ([#661](https://github.com/RublerubitZ/duing/pull/661)). 회장 인계 경합은 아래 트러블슈팅 참고
- **성능**: 알림 fan-out을 `INSERT … SELECT … ON CONFLICT DO NOTHING` 단일 문으로 변경 ([#1117](https://github.com/RublerubitZ/duing/pull/1117)). N+1 제거·마이크로캐시는 아래 트러블슈팅 참고
- **보안·개인정보**: 로그인 무차별 대입 방어 ([#381](https://github.com/RublerubitZ/duing/pull/381)), 제약 위반 메시지 속 개인정보의 로그·Sentry 유출 차단 ([#1327](https://github.com/RublerubitZ/duing/pull/1327))
- **배포·롤백** (인프라 단독 담당): Docker·Caddy 컨테이너화와 GHCR → AWS Lightsail CD, 헬스 체크 실패 시 직전 이미지 롤백 ([#462](https://github.com/RublerubitZ/duing/pull/462), [#463](https://github.com/RublerubitZ/duing/pull/463)). 배포 중단 롤백 트랩은 아래 트러블슈팅 참고
- **DB 백업·복원**: 운영 DB 일일 논리 백업 → R2 ([#665](https://github.com/RublerubitZ/duing/pull/665)), 바닐라 Postgres 17 복원 리허설 ([#1274](https://github.com/RublerubitZ/duing/pull/1274)). 실패 알림은 아래 트러블슈팅 참고
- **CI·모니터링**: 변경 영역을 판정해 CI를 호출하는 단일 필수 게이트 ([#931](https://github.com/RublerubitZ/duing/pull/931)), 요청 흐름과 격리한 Slack 운영 알림 ([#1046](https://github.com/RublerubitZ/duing/pull/1046))

<details>
<summary>세부 작업과 PR 전체 보기</summary>

- **시설 대관**: 월 단위로 전면 교체되는 크롤 미러와 신청 데이터를 분리한 쓰기 도메인. 신청 생성은 동아리 행 잠금으로 직렬화해 활성 상한·중복 검사가 동시 요청에 우회되지 않게 함. 예약 오픈 정책을 Rolling Window로 전환 ([#637](https://github.com/RublerubitZ/duing/pull/637), [#648](https://github.com/RublerubitZ/duing/pull/648))
- **동시성**: `EXCLUDE` 위반은 SQLState 23P01 + 제약명으로 판별해 슬롯 선점 실패로 응답 ([#661](https://github.com/RublerubitZ/duing/pull/661)). 회비 청구 취소·탈퇴 경로는 "첫 조회를 행 잠금 조회로 바꾸고 잠금 뒤 재검증"하도록 수정 ([#1263](https://github.com/RublerubitZ/duing/pull/1263), [#1140](https://github.com/RublerubitZ/duing/pull/1140)). 면접 쓰기 9곳은 인가를 id projection으로 잠금 앞에 두어 권한 없는 호출이 잠금을 쥐지 못하게 하고 ([#1249](https://github.com/RublerubitZ/duing/pull/1249)), 수동 배정은 화면이 본 라운드 단계를 잠금 뒤에 비교해 다르면 409 ([#1692](https://github.com/RublerubitZ/duing/pull/1692))
- **성능**: projection으로 공개 모집 조회 N+1 제거 ([#1052](https://github.com/RublerubitZ/duing/pull/1052)), 공개 달력 60초 마이크로캐시 편입 ([#1055](https://github.com/RublerubitZ/duing/pull/1055)), 알림 fan-out 단일 문 ([#1117](https://github.com/RublerubitZ/duing/pull/1117)). 세 건 모두 JDBC 문장 수를 단언하는 회귀 테스트 포함 ([#1055](https://github.com/RublerubitZ/duing/pull/1055)는 60초 창 안 재요청 0쿼리)
- **보안·개인정보**: pgjdbc `logServerErrorDetail` 차단으로 제약 위반 메시지 속 전화번호·학번 유출 방지 ([#1327](https://github.com/RublerubitZ/duing/pull/1327)), `flyway_schema_history` RLS 잠금 ([#1716](https://github.com/RublerubitZ/duing/pull/1716)), 공지 상세 403/404 열거 오라클을 404로 통일 ([#840](https://github.com/RublerubitZ/duing/pull/840)), 계좌번호 AES-256-GCM 암호화, 개인정보 익명화·파기 잡. 프론트 Sentry 이벤트의 자격 증명·쿠키·회원 이름 가림 ([#1354](https://github.com/RublerubitZ/duing/pull/1354), [#1469](https://github.com/RublerubitZ/duing/pull/1469))
- **배포**: 서드파티 Action SHA 고정과 compose·Caddyfile 2단계 검증 ([#680](https://github.com/RublerubitZ/duing/pull/680)), 배포 중단 시 배포 전 상태로 되돌리는 종료 트랩과 배포 후 검증 ([#1741](https://github.com/RublerubitZ/duing/pull/1741), [#1791](https://github.com/RublerubitZ/duing/pull/1791))
- **DB 백업**: 실패 Slack 알림·CLI 버전 고정 ([#1255](https://github.com/RublerubitZ/duing/pull/1255), [#1265](https://github.com/RublerubitZ/duing/pull/1265)), 복원 리허설 매월 자동 실행 ([#1815](https://github.com/RublerubitZ/duing/pull/1815))
- **CI·모니터링**: backend/frontend/deploy CI 호출 게이트 ([#931](https://github.com/RublerubitZ/duing/pull/931), [#1034](https://github.com/RublerubitZ/duing/pull/1034), [#1816](https://github.com/RublerubitZ/duing/pull/1816)), `AFTER_COMMIT` 이벤트 + 전용 `@Async` 실행기로 요청 흐름과 격리한 Slack 운영 알림 ([#1046](https://github.com/RublerubitZ/duing/pull/1046)), 분당 요청·429 급증 자동 감지 ([#1398](https://github.com/RublerubitZ/duing/pull/1398)), 자동 작업 지연·마지막 DB 백업을 싣는 일간 요약 ([#1748](https://github.com/RublerubitZ/duing/pull/1748))
</details>

**[트러블슈팅 · 개선]**

<details>
<summary><b>공개 모집 조회 N+1 제거 — 요청당 쿼리 수를 모집 수와 무관한 상수로</b> (<a href="https://github.com/RublerubitZ/duing/pull/1052">#1052</a>, <a href="https://github.com/RublerubitZ/duing/pull/1055">#1055</a>)</summary>

- **문제**: 공개 모집 캘린더·클럽별 목록의 쿼리 수가 모집 수에 비례 (모집 20건 기준 캘린더 41쿼리, 목록 23쿼리).
- **원인**: `mappedBy @OneToOne`인 `RecruitmentForm`이 사실상 eager로 동작해 행마다 단건 SELECT 발생, 요약 조립 중 club 프록시 초기화로 full Club까지 로드.
- **해결**: 필요한 13개 컬럼만 뽑는 QueryDSL `Projections.constructor` 조회로 전환. *의도*: Tuple 대신 생성자 projection을 써서 컬럼 수·타입 불일치를 즉시 실패시키고, 엔티티를 받는 `from()` 오버로드는 N+1이 조용히 재유입되지 않도록 삭제. 쓰기 경로는 엔티티 조회를 유지.
- **결과**: Hibernate Statistics 기준 캘린더 41 → 1쿼리, 목록 23 → 2쿼리. 1건과 20건의 쿼리 수가 같은지 단언하는 회귀 테스트 추가. 이후 60초 마이크로캐시 편입으로 창 안 반복 조회는 0쿼리.
</details>

<details>
<summary><b>탈퇴·동아리 나가기와 회장 인계가 겹쳐 회장이 공석이 되던 경합</b> (<a href="https://github.com/RublerubitZ/duing/pull/1140">#1140</a>)</summary>

- **문제**: 회장 인계가 커밋된 직후 동시에 진행 중이던 탈퇴의 soft-delete가 적용돼, 동아리의 활성 회장 행이 0이 될 수 있었음.
- **원인**: 탈퇴·나가기가 멤버십 행을 잠그지 않고 역할 검사를 먼저 끝냄. PostgreSQL은 잠금 대기 뒤 `WHERE id = ?`만 재평가하므로 잠금 전 역할 검사는 무효.
- **해결**: 두 경로의 첫 조회만 행 잠금 조회로 바꿔 기존 역할 검사가 그대로 "잠금 뒤 재검증"이 되게 함. *의도*: `@Version` 추가나 `entityManager.clear()` 없이 1차 캐시 오염을 피하고, 탈퇴(users → club_member, id 순)와 인계(club_member만)의 잠금 순서에 사이클이 없음을 모든 멤버십 잠금 경로와 대조해 확인.
- **결과**: 실스레드 테스트 2건으로 인터리빙을 결정적으로 재현 — 수정 전 회장 0명, 수정 후 409. API·마이그레이션 계약 변경 없음.
</details>

<details>
<summary><b>커넥션 풀 상향이 Supabase 풀러 한도를 다 써 DB 백업이 연속 실패</b> (<a href="https://github.com/RublerubitZ/duing/pull/1255">#1255</a>, <a href="https://github.com/RublerubitZ/duing/pull/1265">#1265</a>)</summary>

- **문제**: 재기동 뒤 새벽 DB 백업이 며칠 연속 실패했는데, 백업 워크플로에 실패 알림이 없어 늦게 발견.
- **원인**: 재기동 때 적용된 Hikari 풀 최대치 15가 Supabase 세션 풀러 한도 15를 전부 차지해, 같은 풀러를 쓰는 백업이 커넥션을 잡지 못함. 재발 방지 장치는 주석뿐이었음.
- **해결**: 백업 실패·취소 시 Slack 알림을 붙이고, 풀 상한 "10 이하"와 근거(풀러 15 − 백업·관리 도구 몫 5)를 운영 문서에 명시, Supabase CLI 버전 고정. *의도*: 백업을 Direct 연결로 분리하는 안은 GitHub 러너(IPv4)와 Supabase Direct(IPv6)가 맞지 않아 기각 — 풀러 공유가 불가피하므로 상한 문서화 + 실패 알림을 방어선으로 둠.
- **결과**: 스텝이 실패·취소되는 경우는 Slack 알림으로 잡게 됨. 다만 11/6~11/9에는 잡 자체가 시작되지 못해(Actions 계정 잠금) 실패 알림도 오지 않았고, 약 124시간 백업 공백이 생김 → 백업 성공 시각을 실행 기록에 남기고 매일 09:00 Slack 요약에서 '마지막 백업 성공'이 늦으면 경고하도록 보강 ([#1748](https://github.com/RublerubitZ/duing/pull/1748)). 실제 실행 시각 40건으로 다시 계산해 거짓 경고 기준을 30시간으로 조정 ([#1792](https://github.com/RublerubitZ/duing/pull/1792)). 운영 안전망 이슈 [#1258](https://github.com/RublerubitZ/duing/issues/1258)로 묶어 복원 리허설([#1274](https://github.com/RublerubitZ/duing/pull/1274))까지 정리.
</details>

<details>
<summary><b>배포가 중간에 끊기면 "옛 Caddy + 새 설정" 금지 조합이 남던 문제 → 롤백 트랩</b> (<a href="https://github.com/RublerubitZ/duing/pull/1563">#1563</a>, <a href="https://github.com/RublerubitZ/duing/pull/1738">#1738</a>, <a href="https://github.com/RublerubitZ/duing/pull/1741">#1741</a>)</summary>

- **문제**: 운영 Caddy 빌드에 Go HTTP/2 서버 DoS 수정이 빠져 HTTP/2를 임시로 껐고, 이후 버전을 올리며 HTTP/2를 되돌릴 때 배포가 파일 교체 직후 죽으면 "구버전 + HTTP/2 켠 설정" 조합이 남을 수 있었음.
- **원인**: 기존 스크립트는 교체 실패에도 멈추지 않았고 `compose up` 실패가 롤백을 거치지 않음. SSH 액션이 터미널 없이 실행돼 끊김·타임아웃·잡 취소가 서버에 신호로 오지 않음.
- **해결**: 새 이미지를 교체 전에 받고, 교체 시작 후 헬스 확인 전에 종료되면 `on_exit` 트랩이 Caddyfile → compose → .env 순으로 되돌린 뒤에만 `up -d`. CI에는 "HTTP/2를 켜면 Caddy 버전 ≥ 2.11.8" 단언 추가. *의도*: 상태 조합별로 갈래가 늘던 복구 문서를 판별 기준 하나와 절차 하나로 줄여 "실패한 배포는 배포 전 상태로 끝난다"를 스크립트가 보장하게 함.
- **결과**: 서버와 같은 bash 버전·가짜 docker 격리 환경에서 실패 시나리오 21개·끊김 시점 6개가 기대대로 동작하고, 수정 전 스크립트의 결함 3개를 재현. 이후 배포 뒤 Caddy 버전·HTTP/2·재시작 자동 확인 추가 ([#1791](https://github.com/RublerubitZ/duing/pull/1791)).
</details>

**[성능 개선 · 측정값]** <sub>수치는 모두 PR 본문의 측정값</sub>

| 개선 | Before → After | PR |
|:---|:---|:---|
| 테스트 컨테이너 재사용(`JdbcConnectionDetails`)으로 CI 테스트 빌드 단축 | 9분 06초 → **27초** (-95%, 로컬 측정) · 컨테이너 시작 260 → 1 | [#296](https://github.com/RublerubitZ/duing/pull/296) |
| 공개 모집 조회 N+1 제거 (QueryDSL projection) | 요청당 41 → **1** 쿼리 | [#1052](https://github.com/RublerubitZ/duing/pull/1052) |
| 시설 예약 크롤러를 전체 재작성 → 변경분만 반영 | 주기당 SQL 633 → **50** (약 1/13), 무변경 시 쓰기 0 | [#974](https://github.com/RublerubitZ/duing/pull/974) |
| 캐시 일괄 만료 → 키별 TTL + miss 병합(Caffeine) + 만료 지터 | 동시 30요청의 DB 조회 30 → **1** | [#1084](https://github.com/RublerubitZ/duing/pull/1084), [#1106](https://github.com/RublerubitZ/duing/pull/1106) |
| 알림 payload를 변경 감지에서 제외 | 저장 뒤 UPDATE 3 → **0** (2000명 공지 기준 SQL 절반) | [#1796](https://github.com/RublerubitZ/duing/pull/1796) |
| 엔티티 전체 조회 → 필요한 컬럼만 projection | 행 크기 404B → **94B** (-77%) | [#977](https://github.com/RublerubitZ/duing/pull/977) |
| 헬스체크를 DB 미포함 liveness로 분리 | 하루 DB 검증 2,880회 제거 | [#964](https://github.com/RublerubitZ/duing/pull/964) |

<details>
<summary><b>공개 API 캐시 스탬피드 — 부하 테스트에서 매분 p99가 튀던 문제</b> (<a href="https://github.com/RublerubitZ/duing/pull/1084">#1084</a>, <a href="https://github.com/RublerubitZ/duing/pull/1106">#1106</a>)</summary>

- **문제**: 운영 부하 테스트에서 매분 지연이 튐 (254 RPS p99 약 190ms → 동접 1,000명 903ms → 1,500명 2.6s).
- **원인**: 60초마다 캐시를 통째로 비워, 같은 조건의 요청이 그 순간 한꺼번에 DB로 몰림.
- **해결**: Caffeine으로 엔트리별 TTL을 두고 같은 키의 miss는 한 번만 로드하도록 병합. *의도*: null 래핑·만료 처리를 직접 구현하는 위험 대신 검증된 라이브러리로 구현체만 교체하고, 신선도 상한 60초는 유지. 후속으로 만료 시점이 겹쳐 특정 초에 p99가 4.4배 튀는 현상을 TTL 지터(5/6~1배)로 분산.
- **결과**: 동시 요청 30개의 DB 조회 30 → 1회. 같은 URL 동시 20요청이 SQL 3개로 끝나고, 병합을 빼면 60개로 실패하는 인수 테스트로 고정.
</details>

**[사용자 유입 · 온보딩]** <sub>가입자·방문자 수는 공개 저장소에 없어 작업 내용만 기재</sub>

<details>
<summary><b>가입 절차 단순화 — 이메일 인증 → 휴대폰 문자(MO)·QR 인증, 학번 로그인</b> (<a href="https://github.com/RublerubitZ/duing/pull/617">#617</a>, <a href="https://github.com/RublerubitZ/duing/pull/622">#622</a>, <a href="https://github.com/RublerubitZ/duing/pull/687">#687</a>)</summary>

- **문제**: 학교 이메일로 코드를 받아 입력해야 가입할 수 있었음.
- **해결**: 사용자가 화면의 코드를 대표번호로 문자 한 번 보내면 인증 완료(PC는 QR로 휴대폰 문자앱 실행), 로그인 ID는 학번으로 변경, 가입은 인증 → 기본 정보 2단계로 분리. *의도*: 발신 자체가 실기기 소유 증명이라 인증번호 입력이 필요 없고, 서비스 측 문자 발송 비용도 없음.
- **결과**: 인증 상태 확인 호출을 세션당 약 100건 → 13건(코드 기준 산정), 인증 업체 호출을 최악 경로 14 → 9회로 절감.
</details>

<details>
<summary><b>검색·공유 유입 — SEO, 서버 렌더링(ISR), 페이지별 공유 미리보기</b> (<a href="https://github.com/RublerubitZ/duing/pull/509">#509</a>, <a href="https://github.com/RublerubitZ/duing/pull/554">#554</a>, <a href="https://github.com/RublerubitZ/duing/pull/1349">#1349</a>, <a href="https://github.com/RublerubitZ/duing/pull/1383">#1383</a>)</summary>

- **문제**: Google 검색 결과에 사이트 이름이 "두잉"이 아닌 도메인으로 노출, 카카오톡 공유 미리보기가 어느 페이지든 홈을 가리킴, 동아리 상세는 크롤러가 받는 HTML에 이름·소개가 없음.
- **원인**: 루트 레이아웃의 og 메타 고정값이 하위 페이지까지 덮어썼고, 상세 화면이 브라우저에서만 렌더링됨.
- **해결**: sitemap·robots, JSON-LD·canonical, og:image, 네이버 서치어드바이저 등록. 동아리 상세·소식·탐색을 서버 렌더 + 24시간 ISR로 전환하고 사이트맵에 공개 동아리 URL 추가, 루트 og 고정값 제거로 페이지별 공유 미리보기.
- **결과**: 사이트맵 173개 URL(정적 7 + 동아리 166).
</details>

<details>
<summary><b>동아리 단위 온보딩 — 가입 코드·초대 링크·QR, 단체 가입 요청 한도</b> (<a href="https://github.com/RublerubitZ/duing/pull/853">#853</a>, <a href="https://github.com/RublerubitZ/duing/pull/916">#916</a>, <a href="https://github.com/RublerubitZ/duing/pull/1112">#1112</a>, <a href="https://github.com/RublerubitZ/duing/pull/1743">#1743</a>)</summary>

- **문제**: 외부 폼으로 뽑은 합격자나 기존 부원(약 40명 규모)을 두잉에 올리려면 가짜 모집을 만들어야 했음. 교내 Wi-Fi·가두모집 부스처럼 한 IP 뒤에 학생이 몰리면 11번째 학생부터 요청 한도에 막힘.
- **원인**: 가입 경로가 모집 지원뿐이었고, 프록시 뒤라 IP 레이트리밋이 실제 사용자 IP가 아닌 엣지 단위로 걸림.
- **해결**: 비로그인 상태에서도 동아리명을 보여 주고 회원가입 후 돌아오는 `/join/{code}` 랜딩, 모집과 무관한 부원 초대 링크(자동 승인·상한 150), 오프라인 단체 가입용 QR. 프록시 실IP 복원, 로그인한 요청은 사용자 단위로 한도 계산.
- **결과**: 통합 테스트에서 같은 IP 학생 11명 모두 가입 성공(201).
</details>

---

### 📚 설스터디 (SEOLSTUDY) : 수능 국영수 학습 코칭 플랫폼
`2026.02` · 6인 팀 · 2026 제4회 블레이버스 MVP 개발 해커톤 서울 본선 진출 · [GitHub](https://github.com/RublerubitZ/semicolon)

**[프로젝트 개요]**
- 멘토–멘티 1:1 학습 코칭 플랫폼. 멘토가 맞춤 학습 플랜·과제·피드백을 주고, 멘티는 플래너·공부 시간·스트릭으로 실행력을 관리.

**[사용 기술]**
- Backend: Node.js · Express · TypeScript · Prisma · PostgreSQL · JWT(Access/Refresh) · node-cron · winston
- Infra: Railway · Neon · Cloudinary

**[역할] : 백엔드 · DB/Infra (주담당), 프론트 API 연동·인증 처리 일부**
- Express·TypeScript·Prisma 백엔드 초기 구조와 인증·멘토·멘티·업로드 라우트 구성 ([9128239](https://github.com/RublerubitZ/semicolon/commit/9128239decb69d84f4701db465339f7d78ac3f28)), Cloudinary 과제 제출·멘토 플래너 조회 API ([3e87312](https://github.com/RublerubitZ/semicolon/commit/3e8731218220abbc8b98b6d6b3921790a3b784a2))
- Neon PostgreSQL 사용 (앱은 pooler URL, 마이그레이션은 directUrl로 분리 — [1084236](https://github.com/RublerubitZ/semicolon/commit/1084236dab068150d7b46f318b014155702cab4a)), 알림 API와 node-cron 스케줄러(매일 09시 과제 리마인더·21시 미완료 알림) ([1bba6de](https://github.com/RublerubitZ/semicolon/commit/1bba6de8ba885ccd1e794aacd1e9ca932f7e503f))
- 리포트 집계·22시 데일리 피드백 미작성 알림·winston 로깅 ([597e355](https://github.com/RublerubitZ/semicolon/commit/597e35513998fd96c6d8bc0a22cbc543622ca825)), 스트릭·랭킹·히트맵 모듈과 하드코딩 값의 상수 분리 ([d31cc99](https://github.com/RublerubitZ/semicolon/commit/d31cc99239a747edb5f6e5b0e056462b294ca896)), 달성률 기준을 '과제 제출'로 바꾸고 피드백 작성 시 자동 승인 ([28c1900](https://github.com/RublerubitZ/semicolon/commit/28c19001a0b790ce979590ff2fb5bc8f87f9e631))
- Railway 배포 설정과 Prisma 마이그레이션 baseline·배포 가이드 작성 ([33e6f49](https://github.com/RublerubitZ/semicolon/commit/33e6f49771258b1f44ac379e7bfd8f691509626b), [d9dd171](https://github.com/RublerubitZ/semicolon/commit/d9dd17186900ce5a7c209df8e27ba03dc35cdf1a))

**[트러블슈팅 · 개선]**

<details>
<summary><b>Railway 배포 시 Prisma 마이그레이션 실패 → 런타임 마이그레이션 + 재시도</b> (<a href="https://github.com/RublerubitZ/semicolon/commit/60b4bef2314261810f090fbd1cd14bb5a6f55e35">60b4bef</a>, <a href="https://github.com/RublerubitZ/semicolon/commit/3d25b73e1e511efd84185573596b60b42f807e0d">3d25b73</a>, <a href="https://github.com/RublerubitZ/semicolon/commit/1084236dab068150d7b46f318b014155702cab4a">1084236</a>)</summary>

- **문제**: 빌드 단계의 `prisma migrate deploy`가 실패하고, 런타임으로 옮긴 뒤에는 Neon이 suspend 상태일 때 P1001 크래시 루프 발생.
- **원인**: 빌드 타임에는 외부 DB에 접근할 수 없고, Neon은 깨어나는 데 시간이 걸리며, 마이그레이션은 connection pooler로 연결할 수 없음.
- **해결**: 마이그레이션을 startCommand로 옮기고 5초 간격 재시도 루프 추가, 앱은 pooler URL·마이그레이션은 `directUrl`로 분리. *의도*: 빌드 산출물과 DB 의존 작업을 분리.
- **결과**: 빌드 단계에서 DB 접근이 사라지고, Neon이 suspend 상태여도 재시도 루프가 마이그레이션 성공까지 기다린 뒤 앱을 기동 ([60b4bef](https://github.com/RublerubitZ/semicolon/commit/60b4bef2314261810f090fbd1cd14bb5a6f55e35) → [3d25b73](https://github.com/RublerubitZ/semicolon/commit/3d25b73e1e511efd84185573596b60b42f807e0d) → [1084236](https://github.com/RublerubitZ/semicolon/commit/1084236dab068150d7b46f318b014155702cab4a) 순으로 단계 수정).
</details>

<details>
<summary><b>KST 기준 날짜 통일</b> (<a href="https://github.com/RublerubitZ/semicolon/commit/1bba6de8ba885ccd1e794aacd1e9ca932f7e503f">1bba6de</a>, <a href="https://github.com/RublerubitZ/semicolon/commit/d31cc99239a747edb5f6e5b0e056462b294ca896">d31cc99</a>)</summary>

- **문제**: 날짜(YYYY-MM-DD) 단위 과제·플래너에서 프론트와 백엔드의 날짜가 어긋남.
- **원인**: '오늘'을 계산하는 기준이 서버 타임존에 따라 달라짐.
- **해결**: `Intl.DateTimeFormat`(`Asia/Seoul`)로 KST 날짜를 구해 UTC 00:00으로 파싱하고 프론트도 같은 방식으로 맞춤, cron 타임존도 상수로 통일. *의도*: 서버가 어느 타임존에서 돌든 한국 시간 기준으로 계산.
- **결과**: 프론트와 백엔드가 같은 날짜 계산 방식을 사용.
</details>

<details>
<summary><b>로그인 세션 끊김 → Refresh Token 흐름 도입</b> (<a href="https://github.com/RublerubitZ/semicolon/commit/d31cc99239a747edb5f6e5b0e056462b294ca896">d31cc99</a>, <a href="https://github.com/RublerubitZ/semicolon/commit/69bd30cdc2e0afe8bad359381d19f5dd0c127189">69bd30c</a>)</summary>

- **문제**: Access Token이 만료되거나 갱신에 실패하면 바로 로그아웃됨.
- **원인**: refresh token 흐름이 없었음.
- **해결**: Access(30분)·Refresh 토큰 분리와 `POST /auth/refresh`, 401을 받으면 갱신 후 재요청하는 `fetchWithAuth` 구현. *의도*: 동시에 들어온 401이 하나의 갱신 결과를 공유해 refresh 요청 중복을 막음.
- **결과**: 갱신까지 실패할 때만 로그인 화면으로 이동.
</details>

---

### 🔍 먹어볼래 (Mukabolrae) : AI 기반 블로그 광고 판별 & 맛집 추천
`2025.03 – 2025.09` · 3인 팀 · [GitHub](https://github.com/RublerubitZ/Mukablorae)

**[프로젝트 개요]**
- 대구대 하양캠퍼스 주변 맛집 블로그 리뷰에서 광고성 글과 진짜 후기를 구별해주는 웹 서비스.
- 정규식 규칙 판정을 중심으로 KoBERT·OCR을 보조로 둔 광고 판별, KoBART 리뷰 요약.

**[사용 기술]** Python · FastAPI · PyTorch · KoBERT · KoBART · Tesseract OCR · BeautifulSoup4 · aiohttp · (기타: React)

**[역할] : 백엔드 · 모델 서빙 API (풀스택 개발, AI 모델 개발은 팀장 담당)**
- FastAPI 모델 서빙·크롤링 API 구성: 블로그 검색·광고 판별, 맛집 상세(감성 점수·KoBART 요약), 피드백 수집·통계 API
- KoBERT·KoBART 지연 로딩 + `/api/warmup` 사전 로딩, CPU 작업(파싱·OCR·추론)의 `ThreadPoolExecutor` 분리, 5분 TTL 인메모리 캐시
- JSON 파일 기반 피드백 시스템(광고 판별·평점·검색 만족도 집계)과 추천 많은 블로그 우선 노출

**[트러블슈팅 · 개선]**

<details>
<summary><b>첫 검색 요청의 모델 로딩 지연 → warmup 사전 로딩</b> (<a href="https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/backend/main.py#L787-L805">main.py</a>, <a href="https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/frontend/src/App.js#L28-L52">App.js</a>)</summary>

- **문제**: KoBERT·KoBART 로딩 비용이 첫 검색 요청에 그대로 붙음.
- **원인**: 모델을 요청 시점에 로드하는 구조.
- **해결**: 모델을 전역에 한 번만 올리고, `/api/warmup`이 두 모델 로드 + 더미 추론을 수행하며 프론트가 앱 마운트 시 호출. *의도*: 서버 기동은 빠르게 두고, 사용자가 검색어를 입력하는 동안 로딩을 끝냄.
- **결과**: 모델 로딩이 첫 검색 요청 경로에서 빠지고 앱 진입 시점으로 이동 (수치 측정은 하지 않음).
</details>

<details>
<summary><b>블로그 분석 비용 절감 → 규칙 판정 우선 + 조건부 OCR</b> (<a href="https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/backend/main.py#L269-L335">main.py</a>)</summary>

- **문제**: 블로그 18개마다 파싱·OCR·추론을 모두 돌리면 응답이 느림.
- **원인**: Tesseract OCR과 BERT 추론이 CPU 집약 작업.
- **해결**: 규칙 판정을 먼저 하고 본문이 '불명'일 때만 이미지 최대 3장 OCR, 규칙으로 판정되면 모델 생략, 블로그별 작업은 스레드 풀 + future당 30초 타임아웃.
- **결과**: 규칙으로 판정되는 블로그는 OCR·모델 추론을 건너뜀. 남은 과제: HTML 페치가 순차 `await`라 실제 동시 실행이 아니고, async 엔드포인트 안의 동기 호출이 이벤트 루프를 막음.
</details>

> 저장소는 2026.03에 한 번에 정리해 올린 것이라 커밋 이력이 1건입니다.

---

### 😋 WAGUWAGU : 감정인식 맛집 추천 시스템
`2024.09 – 2024.12` · 3인 팀 · 2024-2 LINC 3.0 캡스톤디자인 경진대회 우수상 · [GitHub](https://github.com/RublerubitZ/capstone_ers) · [백엔드 프로토타입(KOCBF)](https://github.com/RublerubitZ/KOCBF)

**[프로젝트 개요]**
- 사용자의 감정 텍스트를 분석해 감정에 맞는 음식과 위치 기반 맛집을 추천하고 응원 메시지를 주는 반응형 웹 서비스(PC/모바일).

**[사용 기술]** Python · FastAPI · PyTorch · KoBERT · scikit-learn(CBF) · NCF · Kakao Local API · (기타: React — 팀원 담당)

**[역할] : 백엔드 · 서버 구축 · ML 서빙 (데이터셋 크롤링·전처리 포함, 모델 개발은 팀 공통)**
- KoBERT 추론 모듈: `skt/kobert-base-v1` + 분류 헤드, 학습된 state_dict를 CPU·eval 모드로 서빙해 5개 감정 클래스 확률 반환 ([model.py](https://github.com/RublerubitZ/capstone_ers/blob/master/backend/model.py))
- CBF 추천 모듈: 음식이름·감정·카테고리 유사도 가중 합산(0.3/0.5/0.2) 행렬과 벡터라이저를 pickle로 저장해 서버 시작 시 로드, 요청 시에는 감정 TF-IDF 코사인 유사도 상위 2N개 중 N개를 무작위로 추천 ([cbf.py](https://github.com/RublerubitZ/capstone_ers/blob/master/backend/cbf.py))
- 감정 분류 → 음식 추천 통합 API `POST /predict-and-recommend`와 NCF 맛집 추천 `POST /recommend-ncf` 구현 ([b5e2366](https://github.com/RublerubitZ/KOCBF/commit/b5e2366e4700eb543285b32d8bc51fca990a4e4c), [f046af1](https://github.com/RublerubitZ/KOCBF/commit/f046af1d153698e9c1a7bedc9e20a23ab9ee6d60))
- 저장소 운영과 README(기술 구조·기여 규칙) 작성, 프론트(팀원)와 REST API 연동

**[트러블슈팅 · 개선]**

<details>
<summary><b>감정 예측→추천 2단계 호출을 서버 1회 호출로 통합 (설계 개선)</b> (<a href="https://github.com/RublerubitZ/KOCBF/commit/b5e2366e4700eb543285b32d8bc51fca990a4e4c">b5e2366</a>)</summary>

- **문제**: 초기 `/predict-emotion`은 감정만 반환해 클라이언트가 추천을 따로 요청해야 함.
- **원인**: 추천의 유일한 입력이 감정 라벨인데 두 단계가 분리돼 있었음.
- **해결**: 한 요청에서 감정 예측 결과를 바로 CBF에 넘기는 `/predict-and-recommend`로 대체. *의도*: 두 모델을 서버에서 연결해 왕복을 줄임.
- **결과**: 요청 한 번으로 감정·확률·추천 목록을 반환, 빈 텍스트 입력은 400으로 차단.
</details>

<details>
<summary><b>산출물 형식이 다른 세 모델을 FastAPI 서버 하나에서 서빙</b> (<a href="https://github.com/RublerubitZ/KOCBF/commit/f046af1d153698e9c1a7bedc9e20a23ab9ee6d60">f046af1</a>, <a href="https://github.com/RublerubitZ/capstone_ers/commit/70d058f0d2080ac72c2a35221ca40aa993c5765a">70d058f</a>)</summary>

- **문제**: KoBERT(state_dict), CBF(벡터라이저·행렬 pickle), NCF(별도 모듈)가 따로 개발됨.
- **원인**: 모델마다 산출물 형식이 다름.
- **해결**: 기동 시 KoBERT·CBF 산출물을 한 번 로드해 메모리에 두고 NCF는 서브모듈 import, 대용량 산출물은 Git LFS로 관리. *의도*: 요청마다 재계산하지 않음.
- **결과**: 세 모델이 uvicorn 서버 하나에 연결.
</details>

**🎥 시연 영상:** [PC](https://github.com/user-attachments/assets/4771c6e3-bb77-4f40-ad96-4b5782df5c5b) · [모바일](https://github.com/user-attachments/assets/1c8affcf-27ab-4fce-82b0-87871b93f10e)

---

<details>
<summary><b>기타: 🪙 시각장애인을 위한 동전 분류 시스템</b> (2024.03 – 2024.06 · 4인 팀 · YOLOv5)</summary>

- 시각장애인이 동전 크기만으로 구분하기 어렵다는 점에서 출발해, 동전을 인식하고 음성으로 알려주는 시스템.
- 동전 인식 YOLOv5 모델 학습, 실시간 인식 및 분류 결과 음성 출력 시스템 제작

<p align="center">
  <img src="https://github.com/user-attachments/assets/402c736b-fe64-452e-9d7a-92d75e6467a3" width="45%">
  &nbsp;
  <img src="https://github.com/user-attachments/assets/03becf08-4443-48e5-b987-e3d19bb950e9" width="45%">
</p>
</details>

&nbsp;

## 📙 Education
- 대구대학교 AI학과 · `2020.02 – 2027.02 (졸업 예정)`
- Chichester College 어학연수 · `2025.09 – 2025.12`

## 💳 Experience
- 멋쟁이사자처럼 대학 14기 · `2026.04 – 현재`
- 42경산 1기 본과정 · `2024.02 – 2025.02`

## 🏆 Awards
- 2026 제4회 블레이버스 MVP 개발 해커톤 · [서울 본선 진출](https://github.com/user-attachments/assets/85695049-9aba-42b2-9c18-dd8234bb09ff)
- 2025 IT·공학대전 학생작품 경진대회 · [장려상](https://github.com/user-attachments/assets/b091e997-6b09-4df9-b71e-1c87718fdbc4)
- 2024-2 LINC 3.0 캡스톤디자인 경진대회 · [우수상](https://github.com/user-attachments/assets/1529da5a-d1fb-489d-8b72-994438ade410)

## 🏅 External Activities
- 2025 영남일보 허깅페이스 경진대회 · [대구지역 참가](https://github.com/user-attachments/assets/0c26de27-e8b5-4a7e-a9b4-d481f1a9d359)

<details>
<summary>창업·대외 활동 5건 보기</summary>

- 24년 취·창업 업그레이드 캠프 및 성과보고회 · `2024.11.28 – 11.29` · 수료 및 대상
- 경북 지역재생 로컬캠프 · `2024.11.21 – 11.22` · 최우수상
- 초광역 대학연합 특허셀럽캠프 · `2024.10.25 – 10.26` · 수료
- 하나소셜벤처 유니버시티 · `2024.07.01 – 07.25` · 수료
- 소셜벤처 해커톤 캠프 · `2023.12.20 – 12.21` · 우수상
</details>

## 🛠 Stack
| 분야 | 기술 |
|:---|:---|
| **Backend** | Java · Spring Boot · Spring Security · JPA · QueryDSL · Flyway · PostgreSQL · JUnit 5 · Testcontainers · Node.js · Express · Prisma · FastAPI |
| **Infra·DevOps** | Docker · Caddy · AWS Lightsail · GitHub Actions · Supabase · Cloudflare R2 · Railway · Neon · Linux |
| **AI·ML** | Python · PyTorch · KoBERT · KoBART · scikit-learn · YOLOv5 · Tesseract OCR |

기타: TypeScript · Next.js · React · C
