# 구승율 · Backend / Infra Engineer

> 운영 중인 서비스를 직접 만들고, 측정하고, 고치는 백엔드 개발자입니다.

- **Education** | 대구대학교 AI학과 · 2027.02 졸업 예정 (신입)
- **Email** | role0606@naver.com
- **GitHub** | [github.com/RublerubitZ](https://github.com/RublerubitZ)
- **Service** | [duings.com](https://www.duings.com) — 대구대학교 동아리 통합 플랫폼 (개발·운영 중)

&nbsp;

## 💁‍♂️ Introduction

- **느리다고 느끼면 먼저 측정합니다.**
  - 쿼리 수·빌드 시간을 먼저 재고, 줄인 쿼리 수는 테스트로 고정해 다시 느려지지 않게 합니다. 요청당 DB 쿼리 41 → 1, 크롤러 주기당 SQL 633 → 50, 테스트 빌드 9분 06초 → 27초(로컬 측정).
- **데이터 정합성은 행 잠금·DB 제약으로 지키고, 실패하는 테스트로 고정합니다.**
  - 납부된 회비 청구가 취소되는 버그, 동아리 회장이 0명이 되는 경합은 수정 전에 실패하는 테스트로 먼저 재현하고 행 잠금으로 막았습니다. 시설 예약은 설계 단계부터 겹치는 승인을 `EXCLUDE` 제약으로 DB가 거부하게 했습니다.
- **배포와 운영까지 책임집니다.**
  - Docker·GitHub Actions·AWS Lightsail 배포, 실패 시 자동 복구, 일일 백업과 월간 복원 리허설을 직접 구축하고 운영합니다.

&nbsp;

## 💻 Projects

### 🏫 DUING (두잉) — 대구대학교 동아리 통합 플랫폼

흩어져 있던 동아리 정보와 모집·지원·면접·회비·시설 예약 업무를 한곳에 모은 **실서비스**입니다.

`2026.05 – 현재` · 메인 개발자 (병합 PR 1,612건 중 1,562건 작성) · [duings.com](https://www.duings.com) · [GitHub](https://github.com/RublerubitZ/duing) · [개발 문서](https://github.com/RublerubitZ/duing/blob/develop/DEVELOPMENT.md) · [운영 런북](https://github.com/RublerubitZ/duing/blob/develop/deploy/README.md)

`Java 21` `Spring Boot 3.5` `JPA` `QueryDSL` `PostgreSQL` `Flyway` `Testcontainers` `Docker` `GitHub Actions` `AWS Lightsail`

**담당 기능**: 모집·지원·면접(라운드 발송 → 가능 시간 응답 → 확정), 부원 관리, 회비 자동 발행·입금 거래 자동 매칭 도메인 API

#### ⚡ 성능

<details>
<summary><b>공개 모집 조회 N+1</b> → 요청당 쿼리 <b>41 → 1</b></summary>

- **원인**: `mappedBy @OneToOne`인 모집 폼이 사실상 eager로 동작해 행마다 단건 SELECT가 나가고, 요약을 만들며 동아리 엔티티 전체까지 로드됨 (모집 20건 기준 41쿼리).
- **해결**: 필요한 13개 컬럼만 뽑는 QueryDSL `Projections.constructor` 조회로 전환. *의도*: Tuple 대신 생성자 projection을 써서 컬럼 수·타입이 어긋나면 즉시 실패하게 하고, N+1을 다시 부를 수 있는 엔티티용 `from()` 오버로드는 삭제.
- **결과**: 캘린더 41 → 1쿼리, 목록 23 → 2쿼리. 모집 1건과 20건의 쿼리 수가 같은지 단언하는 회귀 테스트 추가.
- PR: [#1052](https://github.com/RublerubitZ/duing/pull/1052), [#1055](https://github.com/RublerubitZ/duing/pull/1055)
</details>

<details>
<summary><b>CI 테스트가 30분 타임아웃까지 늘어남</b> → 컨테이너·컨텍스트 재사용으로 로컬 빌드 <b>9분 06초 → 27초</b></summary>

- **원인**: 76개 클래스의 `@DirtiesContext`가 테스트마다 Spring 컨텍스트를 폐기했고, `@Bean @ServiceConnection` 컨테이너는 컨텍스트 lifecycle에 묶여 폐기 때마다 stop → 새 컨테이너 start. static 싱글톤이 실제로는 매번 새 컨테이너였음 (컨텍스트 260개에 고유 JDBC URL 259개).
- **해결**: 컨테이너 재사용·`@DynamicPropertySource`·`JdbcConnectionDetails` 빈·lifecycle 비활성 네 가지 안을 비교해, CI 환경 설정에 기대지 않고 파일 하나로 끝나는 Spring Boot 공식 방식(`JdbcConnectionDetails`)을 선택. 데이터 격리는 `@Transactional` 롤백 / TRUNCATE로 대체해 `@DirtiesContext` 제거, 단계별로 나눠 매번 전체 테스트로 확인.
- **결과**: 빌드 9분 06초 → 27초(-95%, 로컬 측정), 컨테이너 시작 260 → 1, 컨텍스트 260 → 4, 595/595 통과.
- PR: [#296](https://github.com/RublerubitZ/duing/pull/296)
</details>

<details>
<summary><b>캐시가 한꺼번에 만료돼 매분 응답 지연</b> → 같은 키 동시 20요청 SQL <b>60 → 3</b></summary>

- **문제**: 운영 부하 테스트에서 매분 지연이 튐 (동접 1,000명 p99 903ms, 1,500명 2.6s).
- **원인**: ① 60초마다 캐시를 통째로 비워, 같은 키 요청이 동시에 DB로 몰림(캐시 스탬피드). ② [#1084](https://github.com/RublerubitZ/duing/pull/1084) 배포 후 재측정(287 RPS)에서도 매분 같은 초에 p99 244ms(평소 55ms) — 기동 직후 함께 적재된 키들이 같은 위상으로 계속 만료.
- **해결**: ① Caffeine으로 엔트리별 TTL과 같은 키 miss 병합 적용. ② TTL에 지터(5/6~1배)를 넣어 만료 위상을 흩음. *의도*: 만료·null 처리를 직접 구현하는 위험 대신 검증된 라이브러리로 구현체만 교체하고, 데이터 신선도 상한 60초는 유지.
- **결과**: 같은 URL 동시 20요청이 SQL 3개로 끝나는지(병합을 빼면 60개로 실패) 인수 테스트로 고정. 지터 적용 후 p99 재측정 수치는 PR에 남기지 않음.
- PR: [#1084](https://github.com/RublerubitZ/duing/pull/1084), [#1106](https://github.com/RublerubitZ/duing/pull/1106)
</details>

<details>
<summary><b>크롤러가 10분마다 두 달치 예약을 재작성</b> → 변경분만 반영해 SQL <b>633 → 50</b></summary>

- **원인**: 비교 없이 월 단위로 통째 재작성하는 구조라, 사용자가 없어도 하루 1.1만~1.5만 건의 INSERT가 발생.
- **해결**: 원본의 고유 키(`schedule_seq`)로 필드 단위 비교 후 바뀐 행만 INSERT/UPDATE/DELETE. 자동 확정에 쓰던 세대 표식은 월 메타 테이블로 옮겨, 변경이 없으면 예약 행을 전혀 쓰지 않게 함.
- **결과**: 주기당 SQL 633 → 50(약 1/13), 변경이 없는 정상 상태에서는 예약 행 쓰기 0. 통합 테스트 9건.
- PR: [#974](https://github.com/RublerubitZ/duing/pull/974)
</details>

- 그 외: jsonb payload 변경 감지 제외로 알림 저장 직후 UPDATE 3 → 0 ([#1796](https://github.com/RublerubitZ/duing/pull/1796), fan-out 단일 INSERT [#1117](https://github.com/RublerubitZ/duing/pull/1117)), 엔티티 전체 대신 필요한 컬럼만 조회해 행 크기 404B → 94B ([#977](https://github.com/RublerubitZ/duing/pull/977)), 헬스체크를 DB 미포함 liveness로 분리해 하루 2,880회의 DB 검증 제거 ([#964](https://github.com/RublerubitZ/duing/pull/964))

#### 🔒 정합성 · 동시성

<details>
<summary><b>납부 기록이 있는 회비 청구도 취소되던 금전 버그</b> → 행 잠금 + 납부 합계 검사로 409</summary>

- **문제**: 이미 납부된 청구를 취소하면 받은 돈이 합계에서 빠지고, 은행 매칭 거래가 묶여 재매칭이 안 되며, 재발행 시 이미 낸 회원에게 새 청구가 감. 납부와 취소가 동시에 들어오면 취소가 덮어쓰는 경합도 있음.
- **원인**: 취소 경로가 활성 납부 합계를 검사하지 않았고, 청구 행을 잠금 없이 읽음.
- **해결**: 청구 행을 잠근 뒤 활성 납부 합계가 0보다 크면 409로 거절, 이미 취소된 청구는 204로 멱등 유지. *의도*: 잠금 순서(청구 → 정책)가 납부·은행 매칭 경로와 사이클을 만들지 않는지 대조해 교착을 예방.
- **결과**: 수정 전 실패하던 인수 테스트·동시성 테스트가 통과, 회비 패키지 테스트 351건 통과.
- PR: [#1263](https://github.com/RublerubitZ/duing/pull/1263)
</details>

<details>
<summary><b>탈퇴와 회장 인계가 겹치면 회장이 0명</b> → 첫 조회를 행 잠금으로 바꿔 409</summary>

- **원인**: 탈퇴의 soft-delete UPDATE가 인계 트랜잭션이 잡은 행 잠금을 기다렸다가, 커밋 뒤 최신 행에 `WHERE id = ?`만 다시 평가하고 그대로 적용(PostgreSQL READ COMMITTED). 탈퇴가 잠금 전에 끝낸 '회장 아님' 검사는 다시 확인되지 않음.
- **해결**: 두 경로의 첫 조회만 행 잠금 조회로 바꿔 기존 역할 검사가 그대로 "잠금 뒤 재검증"이 되게 함. *의도*: 이미 영속성 컨텍스트에 올라간 엔티티는 잠금 조회를 해도 옛 값이 반환되므로 잠금 조회를 트랜잭션의 첫 조회로 둬 `@Version`·`clear()` 없이 해결, 모든 멤버십 잠금 경로와 잠금 순서를 대조해 사이클 없음을 확인.
- **결과**: 실제 스레드 테스트 2건으로 인터리빙을 결정적으로 재현 — 수정 전 회장 0명, 수정 후 409.
- PR: [#1140](https://github.com/RublerubitZ/duing/pull/1140)
</details>

<details>
<summary><b>시설 예약 신규 설계</b> → 겹치는 승인을 PostgreSQL <code>EXCLUDE</code> 제약으로 DB 레벨에서 거부</summary>

- **배경(설계)**: 신규 기능 설계 단계에서, 매월 전면 교체되는 크롤 데이터와 같은 테이블에 두면 신청이 지워지고, 겹치는 승인을 DB가 막을 장치가 없음.
- **해결**: 신청 도메인을 별도 테이블로 분리, 겹치는 승인 예약은 `EXCLUDE` 제약으로 거부, 동아리 행 잠금으로 신청 생성을 직렬화해 활성 상한·중복 검사가 동시 요청에 우회되지 않게 함. 제약 위반은 SQLState `23P01` + 제약명으로 판별해 일반 오류가 아닌 "슬롯 선점 실패(409)"로 안내.
- **결과**: `@Version`만이 방어선이던 경합 2종(승인↔거절, 자동 확정↔관리자 취소)을 실제 스레드 테스트로 고정. 특정 승자를 단언하지 않고 "누가 이기든 지켜져야 할 불변식"을 단언해 flaky 방지.
- PR: [#637](https://github.com/RublerubitZ/duing/pull/637), [#660](https://github.com/RublerubitZ/duing/pull/660), [#661](https://github.com/RublerubitZ/duing/pull/661)
</details>

#### 🚀 인프라 · 운영 <sub>배포·CI·백업 인프라 단독 담당</sub>

<details>
<summary><b>배포가 중간에 끊기면 서버가 잘못된 설정으로 남음</b> → 실패하면 배포 전 상태로 자동 복구</summary>

- **문제**: Caddy 버전을 올리며 HTTP/2를 다시 켤 때, 배포가 파일 교체 직후 끊기면 "구버전 + HTTP/2 설정"(금지 조합)이 남을 수 있었음.
- **원인**: 스크립트가 교체 실패에도 멈추지 않았고, SSH 액션이 터미널 없이 실행돼 끊김·제한 시간·잡 취소가 신호가 아니라 '다음 출력 쓰기 실패'로 나타남.
- **해결**: 새 이미지를 교체 전에 받아 두고, 헬스 확인 전에 종료되면 `on_exit`(EXIT) 트랩이 설정·compose·환경 파일을 되돌린 뒤에만 재기동. *의도*: 상황별로 늘어나던 복구 문서를 "실패한 배포는 배포 전 상태로 끝난다"는 규칙 하나로 줄여 스크립트가 맡게 함(서버 중단·프로세스 강제 종료는 범위 밖, 런북 절차로 남김). *대가*: 헬스 확인 중 연결이 잠깐 끊겨도 정상으로 뜨던 새 버전을 되돌림.
- **결과**: 서버와 같은 bash·가짜 docker 격리 환경에서 수동 검증(저장소·CI 미포함) — 실패 시나리오 21개·끊김 시점 6개가 기대대로 동작, 수정 전 스크립트의 결함 3개 재현.
- PR: [#1563](https://github.com/RublerubitZ/duing/pull/1563), [#1738](https://github.com/RublerubitZ/duing/pull/1738), [#1741](https://github.com/RublerubitZ/duing/pull/1741), [#1791](https://github.com/RublerubitZ/duing/pull/1791)
</details>

<details>
<summary><b>커넥션 풀 상향 후 DB 백업 연속 실패</b> → 실패 알림 + 마지막 백업 감시 + 풀 상한 명시</summary>

- **원인**: 고정 풀(`minimum-idle` = 최대치)이라 Hikari가 유휴 때도 15개를 유지해 Supabase 세션 풀러 한도 15를 전부 차지, 같은 풀러를 쓰는 백업이 커넥션을 잡지 못함. 백업 실패 알림이 없어 늦게 발견.
- **해결**: 백업 실패·취소 Slack 알림 추가. 재발 방지로 풀 상한 "10 이하"(풀러 15 − 백업·관리 도구 몫 5)를 근거와 함께 `.env.example`·배포 문서에 명시. *기각한 대안*: 백업을 Direct 연결로 분리 — GitHub 러너(IPv4)와 Supabase Direct(IPv6)가 호환되지 않음.
- **결과**: 실패·취소는 Slack으로 즉시 알림. 이후 Actions 계정 문제로 잡 자체가 시작되지 않아 약 124시간 백업 공백 발생 → 실패 알림만으로는 못 잡는 경우라, 매일 09:00 요약에서 "마지막 백업 성공 시각"이 늦으면 경고하도록 보강하고 실제 실행 40건으로 기준을 30시간으로 조정. *대가*: 전날 일찍 돌고 당일 누락된 하루짜리 공백은 당일 요약에서 못 잡음 — 하루 누락만으로 RPO 24시간 초과.
- PR: [#1255](https://github.com/RublerubitZ/duing/pull/1255), [#1265](https://github.com/RublerubitZ/duing/pull/1265), [#1748](https://github.com/RublerubitZ/duing/pull/1748), [#1792](https://github.com/RublerubitZ/duing/pull/1792)
</details>

- Docker·Caddy 컨테이너화와 GHCR → AWS Lightsail 자동 배포, 헬스 체크 실패 시 직전 이미지 롤백 ([#462](https://github.com/RublerubitZ/duing/pull/462), [#463](https://github.com/RublerubitZ/duing/pull/463))
- 운영 DB 일일 백업 → Cloudflare R2, 복원 리허설 매월 자동 실행 ([#665](https://github.com/RublerubitZ/duing/pull/665), [#1274](https://github.com/RublerubitZ/duing/pull/1274), [#1815](https://github.com/RublerubitZ/duing/pull/1815))
- 변경 영역을 판정해 필요한 CI만 돌리는 단일 필수 게이트, 요청 흐름과 분리한 Slack 운영 알림 ([#931](https://github.com/RublerubitZ/duing/pull/931), [#1046](https://github.com/RublerubitZ/duing/pull/1046))

#### 👥 사용자 유입 · 온보딩

<details>
<summary><b>가입에 이메일 인증이 필요</b> → 문자 발신(MO)·QR 인증으로 교체, 학번 로그인</summary>

- **해결**: 화면의 코드를 대표번호로 문자 한 번 보내면 인증 완료(PC는 QR로 휴대폰 문자앱 실행), 가입은 인증 → 기본 정보 2단계. *의도*: 발신 자체가 실기기 소유 증명이라 인증번호 입력이 필요 없고, 서비스 측 문자 발송 비용도 없음.
- **결과**: 인증 상태 확인 호출 세션당 약 100 → 13건(코드 기준 산정), 인증 업체 호출 최악 경로 14 → 9회.
- PR: [#617](https://github.com/RublerubitZ/duing/pull/617), [#622](https://github.com/RublerubitZ/duing/pull/622), [#687](https://github.com/RublerubitZ/duing/pull/687)
</details>

<details>
<summary><b>검색·공유 미리보기에 내용이 안 나옴</b> → SEO 메타·서버 렌더링(ISR)·사이트맵 173개 URL</summary>

- **원인**: 루트 레이아웃의 og 고정값이 모든 페이지를 덮어썼고, 동아리 상세는 브라우저에서만 렌더링돼 크롤러가 받는 HTML에 이름·소개가 없었음.
- **해결**: sitemap·robots·JSON-LD·canonical, 동아리 상세·소식·탐색을 서버 렌더(ISR)로 전환(소식 24시간, 탐색 1시간, 동아리 상세 7일 + 변경 시 즉시 재생성), 페이지별 공유 미리보기.
- **결과**: 사이트맵 173개 URL(정적 7 + 동아리 166).
- PR: [#509](https://github.com/RublerubitZ/duing/pull/509), [#554](https://github.com/RublerubitZ/duing/pull/554), [#1349](https://github.com/RublerubitZ/duing/pull/1349), [#1367](https://github.com/RublerubitZ/duing/pull/1367), [#1369](https://github.com/RublerubitZ/duing/pull/1369), [#1371](https://github.com/RublerubitZ/duing/pull/1371), [#1383](https://github.com/RublerubitZ/duing/pull/1383), [#1408](https://github.com/RublerubitZ/duing/pull/1408)
</details>

<details>
<summary><b>기존 부원 등록·단체 가입이 막힘</b> → 가입 코드·초대 링크·QR, 사용자 단위 요청 한도</summary>

- **문제**: 기존 부원을 올리려면 가짜 모집을 만들어야 했고, 교내 Wi-Fi·모집 부스처럼 한 IP 뒤에 학생이 몰리면 11번째부터 요청 한도에 막힘.
- **원인**: ① 가입 경로가 모집 지원뿐. ② Caddy가 Cloudflare를 신뢰하지 않아 모든 요청의 IP가 Cloudflare 엣지 IP로 집계됨. ③ 실IP를 복원해도 교내 Wi-Fi·부스는 실제로 한 IP라 IP 단위 한도(가입 요청 분 10회)에 11번째부터 막힘.
- **해결**: 회원가입 후 돌아오는 `/join/{code}` 랜딩, 자동 승인·상한 150의 부원 초대 링크, 오프라인용 QR. `CF-Connecting-IP`로 실IP 복원, 로그인한 사용자의 요청은 사용자 단위·비로그인 확인만 IP 단위로 한도 계산.
- **결과**: 통합 테스트에서 같은 IP 학생 11명 모두 가입 성공.
- PR: [#853](https://github.com/RublerubitZ/duing/pull/853), [#916](https://github.com/RublerubitZ/duing/pull/916), [#1112](https://github.com/RublerubitZ/duing/pull/1112), [#1743](https://github.com/RublerubitZ/duing/pull/1743)
</details>

#### 🧩 그 외 담당

- 로그인 무차별 대입 방어 ([#381](https://github.com/RublerubitZ/duing/pull/381)), 제약 위반 메시지 속 전화번호·학번의 로그·Sentry 유출 차단 ([#1327](https://github.com/RublerubitZ/duing/pull/1327)), 계좌번호 AES-256-GCM 암호화, 보관 기간 지난 개인정보 익명화·파기 잡
- Next.js 프론트엔드 병행 개발

---

### 📚 설스터디 (SEOLSTUDY) — 수능 국영수 학습 코칭 플랫폼

멘토가 맞춤 학습 플랜·과제·피드백을 주고, 멘티가 플래너·공부 시간·스트릭으로 실행력을 관리하는 1:1 코칭 플랫폼입니다.

`2026.02` · 6인 팀 · 백엔드·DB·인프라 주담당 (프론트 API 연동·인증 일부) · 제4회 블레이버스 MVP 개발 해커톤 **서울 본선 진출 · 최종 발표** · [GitHub](https://github.com/RublerubitZ/semicolon)

`Node.js` `Express` `TypeScript` `Prisma` `PostgreSQL(Neon)` `JWT` `node-cron` `Railway` `Cloudinary`

<details>
<summary><b>Railway 배포 시 마이그레이션 실패·크래시 루프</b> → 런타임 마이그레이션 + 재시도 + directUrl 분리</summary>

- **원인**: 빌드 단계에서는 외부 DB에 접근할 수 없고, Neon은 suspend 상태에서 깨어나는 데 시간이 걸리며, 마이그레이션은 connection pooler로 실행할 수 없음.
- **해결**: 마이그레이션을 기동 명령으로 옮기고 5초 간격 재시도, 앱은 pooler URL·마이그레이션은 `directUrl`로 분리. *의도*: 빌드 산출물과 DB 의존 작업을 분리.
- **결과**: 빌드에서 DB 접근이 사라지고, Neon이 잠들어 있어도 마이그레이션 성공까지 기다린 뒤 앱 기동. 한계: 재시도 상한이 없어 실제 마이그레이션 오류도 대기로 보임 → 횟수 상한을 두고 연결 실패만 재시도하는 것이 맞음.
- 커밋: [60b4bef](https://github.com/RublerubitZ/semicolon/commit/60b4bef2314261810f090fbd1cd14bb5a6f55e35) → [3d25b73](https://github.com/RublerubitZ/semicolon/commit/3d25b73e1e511efd84185573596b60b42f807e0d) → [1084236](https://github.com/RublerubitZ/semicolon/commit/1084236dab068150d7b46f318b014155702cab4a)
</details>

<details>
<summary><b>프론트·백엔드 날짜가 하루씩 어긋남</b> → KST 기준 날짜 계산 통일</summary>

- **원인**: '오늘'을 계산하는 기준이 서버 타임존에 따라 달라짐.
- **해결**: `Intl.DateTimeFormat`(`Asia/Seoul`)으로 KST 날짜를 구해 프론트·백엔드·cron이 같은 방식을 쓰도록 통일. *의도*: 서버가 어느 타임존에서 돌든 한국 시간 기준으로 계산.
- 커밋: [1bba6de](https://github.com/RublerubitZ/semicolon/commit/1bba6de8ba885ccd1e794aacd1e9ca932f7e503f), [d31cc99](https://github.com/RublerubitZ/semicolon/commit/d31cc99239a747edb5f6e5b0e056462b294ca896)
</details>

<details>
<summary><b>토큰 만료 시 바로 로그아웃</b> → Refresh Token 흐름 + 401 자동 갱신 후 재요청</summary>

- **해결**: Access(30분)·Refresh 토큰 분리와 `POST /auth/refresh`, 401을 받으면 갱신 후 재요청하는 `fetchWithAuth`. *의도*: 동시에 들어온 401이 하나의 갱신 결과를 공유해 refresh 요청 중복을 막음.
- **결과**: 갱신까지 실패할 때만 로그인 화면으로 이동.
- 커밋: [d31cc99](https://github.com/RublerubitZ/semicolon/commit/d31cc99239a747edb5f6e5b0e056462b294ca896), [69bd30c](https://github.com/RublerubitZ/semicolon/commit/69bd30cdc2e0afe8bad359381d19f5dd0c127189)
</details>

- Express·Prisma 백엔드 초기 구조와 인증·멘토·멘티·업로드 API ([9128239](https://github.com/RublerubitZ/semicolon/commit/9128239decb69d84f4701db465339f7d78ac3f28)), 스트릭·랭킹·히트맵·리포트 집계 ([d31cc99](https://github.com/RublerubitZ/semicolon/commit/d31cc99239a747edb5f6e5b0e056462b294ca896), [597e355](https://github.com/RublerubitZ/semicolon/commit/597e35513998fd96c6d8bc0a22cbc543622ca825))
- node-cron 알림 스케줄러(09시 과제 리마인더·21시 미완료·22시 피드백 미작성) ([1bba6de](https://github.com/RublerubitZ/semicolon/commit/1bba6de8ba885ccd1e794aacd1e9ca932f7e503f))

---

### 🔍 먹어볼래 (Mukabolrae) — AI 기반 블로그 광고 판별 & 맛집 추천

대구대 하양캠퍼스 주변 맛집 블로그 리뷰에서 광고성 글과 진짜 후기를 구별하고, 리뷰를 요약해 주는 웹 서비스입니다.

`2025.03 – 2025.09` · 3인 팀 · 풀스택 (백엔드·모델 서빙 API 중심, AI 모델 개발은 팀장) · 2025 IT·공학대전 학생작품 경진대회 장려상 · [GitHub](https://github.com/RublerubitZ/Mukablorae)

`Python` `FastAPI` `PyTorch` `KoBERT` `KoBART` `Tesseract OCR` `aiohttp`

<details>
<summary><b>블로그마다 OCR·추론을 돌려 응답이 느림</b> → 규칙 판정 우선 + 필요할 때만 OCR</summary>

- **해결**: 규칙 판정을 먼저 하고 판정이 안 될 때만 이미지 최대 3장 OCR, 규칙으로 판정되면 모델 추론 생략. CPU 작업은 스레드 풀(4)에서 병렬 처리.
- **결과**: 규칙으로 판정되는 블로그는 OCR·추론을 건너뜀.
- **남은 과제**: HTML 페치가 순차 `await`라 실제 동시 실행이 아님. 결과 수집을 async 핸들러 안에서 동기로 기다려 처리 중 이벤트 루프가 막히고, `as_completed` 뒤 `result(timeout=30)`은 실제 타임아웃이 아님 → `run_in_executor` + `asyncio.wait_for`로 바꿔야 함. 화면의 광고 확률은 규칙 판정 시 구간 난수, 모델 판정 시 원확률에 +10~20 보정을 더한 표시값이라 확률로 해석할 수 없음(calibration 미적용).
- 코드: [main.py 판정](https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/backend/main.py#L269-L335), [main.py 스레드 풀](https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/backend/main.py#L934-L947)
</details>

- 모델을 전역에 한 번만 올리고, 두 모델 로드 + 더미 추론을 하는 `/api/warmup`을 프론트가 앱 진입 시 호출해 첫 검색 요청 경로에서 모델 로딩을 뺌 ([main.py](https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/backend/main.py#L787-L805), [App.js](https://github.com/RublerubitZ/Mukablorae/blob/19057b35cac920dffb2a57649c8df4d504febb71/frontend/src/App.js#L28-L52))
- 블로그 검색·광고 판별, 맛집 상세(감성 점수·KoBART 요약), 피드백 수집·통계 FastAPI 구성

---

### 😋 WAGUWAGU — 감정인식 맛집 추천 시스템

사용자의 감정 텍스트를 분석해 감정에 맞는 음식과 위치 기반 맛집을 추천하는 반응형 웹 서비스입니다.

`2024.09 – 2024.12` · 3인 팀 · 백엔드·ML 서빙 담당 · LINC 3.0 캡스톤디자인 경진대회 우수상 · [GitHub](https://github.com/RublerubitZ/capstone_ers) · [백엔드 프로토타입](https://github.com/RublerubitZ/KOCBF) · 시연 영상 [PC](https://github.com/user-attachments/assets/4771c6e3-bb77-4f40-ad96-4b5782df5c5b) / [모바일](https://github.com/user-attachments/assets/1c8affcf-27ab-4fce-82b0-87871b93f10e)

`Python` `FastAPI` `PyTorch` `KoBERT` `scikit-learn` `NCF` `Kakao Local API`

<details>
<summary><b>감정 예측과 추천이 2번의 요청으로 나뉨</b> → 서버에서 연결한 1회 호출 API</summary>

- **해결**: 감정 예측 결과를 바로 CBF 추천에 넘기는 `/predict-and-recommend`로 통합. *의도*: 추천의 유일한 입력이 감정 라벨이므로 서버에서 두 모델을 연결해 왕복을 줄임.
- **결과**: 요청 한 번으로 감정·확률·추천 목록 반환, 빈 텍스트는 400으로 차단.
- 커밋: [b5e2366](https://github.com/RublerubitZ/KOCBF/commit/b5e2366e4700eb543285b32d8bc51fca990a4e4c)
</details>

<details>
<summary><b>KoBERT·CBF 산출물 형식이 제각각</b> → FastAPI 기동 시 1회 로드해 서빙</summary>

- **해결**: KoBERT(state_dict)·CBF(벡터라이저·행렬 pickle)는 기동 시 한 번 로드해 메모리에 두고, 대용량 산출물은 Git LFS로 관리. 팀원이 만든 NCF 모듈은 `/recommend-ncf` 엔드포인트로 연결. *의도*: 요청마다 재계산하지 않음.
- 커밋: [b5e2366](https://github.com/RublerubitZ/KOCBF/commit/b5e2366e4700eb543285b32d8bc51fca990a4e4c), [f046af1](https://github.com/RublerubitZ/KOCBF/commit/f046af1d153698e9c1a7bedc9e20a23ab9ee6d60)
</details>

- KoBERT 5개 감정 분류 추론 모듈, CBF(감정 라벨 TF-IDF 코사인 유사도 상위 10개 중 5개 무작위 추천) 모듈, NCF 추천 API 엔드포인트 연결, 데이터셋 크롤링·전처리
- 프론트엔드(팀원 담당)와 REST API 연동

---

<details>
<summary><b>기타 프로젝트</b> — 🪙 시각장애인을 위한 동전 분류 시스템 (2024.03 – 2024.06 · 4인 팀 · YOLOv5)</summary>

- 동전을 인식해 음성으로 알려주는 시스템. YOLOv5 동전 인식 모델 학습과 실시간 인식·음성 출력 구현.

<p align="center">
  <img src="https://github.com/user-attachments/assets/402c736b-fe64-452e-9d7a-92d75e6467a3" width="45%">
  &nbsp;
  <img src="https://github.com/user-attachments/assets/03becf08-4443-48e5-b987-e3d19bb950e9" width="45%">
</p>
</details>

&nbsp;

## 🛠️ Skills

- **Backend** | Java · Spring Boot · Spring Security · JPA · QueryDSL · PostgreSQL · Flyway · JUnit 5 · Testcontainers · Node.js · Express · Prisma · FastAPI
- **Infra · DevOps** | Docker · Caddy · AWS Lightsail · GitHub Actions · Supabase · Cloudflare R2 · Railway · Neon · Linux
- **AI · ML** | Python · PyTorch · KoBERT · KoBART · scikit-learn · YOLOv5 · Tesseract OCR
- **기타** | TypeScript · Next.js · React · C

## 🧑‍🎓 Education

- **대구대학교 AI학과** · `2020.02 – 2027.02` 졸업 예정
- **Chichester College** 어학연수 · `2025.09 – 2025.12`

## 🏃 Experience

- **멋쟁이사자처럼 대학 14기** · `2026.04 – 현재`
- **42경산 1기 본과정** · `2024.02 – 2025.02`

## 🏆 Awards

- **블레이버스 MVP 개발 해커톤 서울 본선 진출 · 최종 발표** · `2026` · 설스터디 · [수료증](https://github.com/user-attachments/assets/85695049-9aba-42b2-9c18-dd8234bb09ff)
- **IT·공학대전 학생작품 경진대회 장려상** · `2025` · 먹어볼래 · [증빙](https://github.com/user-attachments/assets/b091e997-6b09-4df9-b71e-1c87718fdbc4)
- **LINC 3.0 캡스톤디자인 경진대회 우수상** · `2024` · WAGUWAGU · [증빙](https://github.com/user-attachments/assets/1529da5a-d1fb-489d-8b72-994438ade410)

<details>
<summary>대외활동 6건 보기</summary>

- Hugging Face LeRobot Worldwide Hackathon 2025 대구 지역 (영남일보 주관) · `2025` · 참가 · [증빙](https://github.com/user-attachments/assets/0c26de27-e8b5-4a7e-a9b4-d481f1a9d359)
- 24년 취·창업 업그레이드 캠프 및 성과보고회 · `2024.11` · 수료 및 대상
- 경북 지역재생 로컬캠프 · `2024.11` · 최우수상
- 초광역 대학연합 특허셀럽캠프 · `2024.10` · 수료
- 하나소셜벤처 유니버시티 · `2024.07` · 수료
- 소셜벤처 해커톤 캠프 · `2023.12` · 우수상
</details>
