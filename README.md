<div align="center">

# Changhyun Kim

### Backend Engineer · Reliability · Observability

“누군가 하겠지”를 기다리지 않습니다. 문제를 재현하고, 측정하고, 직접 해결합니다.<br>
I don’t wait for someone else to solve it. I reproduce the problem, measure it, and build the solution myself.

[GitHub](https://github.com/milcho0604) · [Email](mailto:milcho0604@gmail.com) · [Technical writing](https://velog.io/@milcho0604/posts)

</div>

## About me

협업툴 **FLOW**의 백엔드 개발자로 일하며, 메시징 신뢰성·성능·관측 가능성과 운영 자동화에 관심이 많습니다.<br>
불편을 발견하면 재현 가능한 증거를 만들고, 코드와 도구로 끝까지 해결하는 편입니다.

I am a backend engineer working on **FLOW**, a collaboration platform. My interests include messaging reliability, performance, observability, and operational automation. I enjoy turning hard-to-reproduce production problems into measurable evidence and maintainable solutions.

## [모일까? (moilga)](https://moilga.com)

> 친구들이 모일 날짜를 회원가입 없이 링크 하나로 정하는 실시간 일정 투표 서비스<br>
> A real-time group scheduling app that works with one link and no sign-up.

[**Live service**](https://moilga.com) · [**Source code**](https://github.com/milcho0604/daypoll)

<p>
  <img src="assets/moilga-main.png" alt="moilga latest main screen" width="390" align="left">
  <img src="assets/moilga-results.png" alt="moilga live poll results with ranked dates" width="390" align="right">
</p>
<br clear="all">

- 직접 기획·개발·운영하는 개인 프로젝트로, 회원가입 없이 날짜별·사람별 실시간 투표부터 일정 확정과 `.ics` 내보내기까지 제공합니다.
- 닉네임과 선택형 PIN으로 여러 기기에서 투표를 복원하고, Socket.IO와 폴링 fallback으로 결과를 실시간 동기화합니다.
- **Next.js 16, NestJS 11, PostgreSQL 16** 기반으로 API·DB·백업을 Docker에서 직접 운영하며, Cloudflare Tunnel·CI/CD·uptime 점검·백업과 데이터 정리를 자동화했습니다.

## Open source contributions

**9 merged · 2 awaiting review · 1 design proposal**

- **stablyai/orca** · [Merged · PR #52282](https://github.com/stablyai/orca/pull/52282) · [Issue #52293](https://github.com/stablyai/orca/issues/52293) · [Released in v1.4.283](https://github.com/stablyai/orca/releases/tag/v1.4.283)<br>
  Kept app startup alive when antivirus quarantines the SSH PowerShell bootstrap chunk, by moving it off the startup require chain and loading it only when needed.
- **redis/ioredis** · [Merged · PR #2158](https://github.com/redis/ioredis/pull/2158) · [Released in v6.0.0](https://github.com/redis/ioredis/releases/tag/v6.0.0)<br>
  Exported three public API types with compile-time coverage; shipped to npm as `ioredis@6.0.0`.
- **prometheus/client_js** · [Merged · PR #798](https://github.com/prometheus/client_js/pull/798)<br>
  Normalizes non-string labels once at storage so generated Prometheus exposition stays valid without adding render-path overhead.
- **prometheus/client_js** · [Merged · PR #815](https://github.com/prometheus/client_js/pull/815)<br>
  Renders the histogram export straight from the store iterator, dropping an intermediate array allocation on the export path.
- **prometheus/client_js** · [Merged · PR #804](https://github.com/prometheus/client_js/pull/804) · [Released in `@prometheus-io/client@0.16.0`](https://github.com/prometheus/client_js/releases/tag/v0.16.0)<br>
  Avoids label array manipulation in the registry happy path.
- **prometheus/client_js** · [Merged · PR #790](https://github.com/prometheus/client_js/pull/790) · Released in `@prometheus-io/client@0.16.0`<br>
  Replaced a declaration-only numeric enum with a runtime-aligned string union, preventing type-checked runtime failures.
- **prometheus/client_js** · [Merged · PR #786](https://github.com/prometheus/client_js/pull/786) · Released in `@prometheus-io/client@0.16.0`<br>
  Exported public metric types and added TypeScript consumer coverage.
- **VeXell/pm2-prom-module** · [Merged · PR #16](https://github.com/VeXell/pm2-prom-module/pull/16) · Released in `2.7.3`<br>
  Fixed stale dynamic metric snapshots when a metric becomes an empty series.
- **VeXell/pm2-prom-module-client** · [Merged · PR #1](https://github.com/VeXell/pm2-prom-module-client/pull/1) · Released in `1.0.4`<br>
  Replaced an `any` IPC metrics payload with a type inferred from `prom-client`.
- **firebase/firebase-admin-node** · [Awaiting review · PR #3229](https://github.com/firebase/firebase-admin-node/pull/3229)<br>
  Surfaces the APNs guidance for `THIRD_PARTY_AUTH_ERROR` instead of a bare error code.
- **firebase/firebase-admin-node** · [Design proposal · Issue #2488](https://github.com/firebase/firebase-admin-node/issues/2488) · [Benchmark repo](https://github.com/milcho0604/http2-session-reuse-bench)<br>
  Showed with a reproducible benchmark that `sendEach` opens a new HTTP/2 session per call, and submitted a design proposal for opt-in session reuse; shared with the Firebase team.
- **microsoft/TypeScript-Website** · [Awaiting review · PR #3615](https://github.com/microsoft/TypeScript-Website/pull/3615)<br>
  Documents implicit export visibility in `.d.ts` declaration files.

## Selected projects

### 📅 [플래니 (Planny)](https://play.google.com/store/apps/details?id=com.moilga.planny)

일정·할 일·주간 시간표를 한 앱에서 관리하는 모바일 앱으로, 2026년 12월 Google Play에 출시했고 ChatGPT 앱도 배포했습니다.<br>
A mobile app for events, to-dos, and weekly timetables in one place, released on Google Play and as a ChatGPT app in December 2026.

AI 비서가 사용자 허락 아래 일정을 읽고 쓰도록 MCP 서버(도구 17개, OAuth 2.1)와 REST API(개인 토큰), llms.txt를 열었고, 권한은 모두 PostgreSQL RLS에 두고 DB 테스트로 검증합니다.<br>
An MCP server (17 tools, OAuth 2.1), a REST API with personal tokens, and llms.txt let AI assistants such as Claude and ChatGPT read and write the same data with the user's consent; all authorization lives in PostgreSQL RLS, covered by database tests.

<p align="center">
  <img src="assets/planny-1-home.png" alt="Planny home screen with today's events, anniversaries, and to-dos" width="250">
  <img src="assets/planny-2-quickadd.png" alt="Planny one-line quick add parsing date and time from Korean text" width="250">
  <img src="assets/planny-4-timetable.png" alt="Planny weekly timetable" width="250">
</p>

`React Native` `Expo` `TypeScript` `Supabase` `PostgreSQL` `MCP` · [Google Play](https://play.google.com/store/apps/details?id=com.moilga.planny) · [홈페이지 / Website](https://planny.moilga.com)

### 🔌 [velog-mcp](https://github.com/milcho0604/velog-mcp)

Velog의 글 조회·초안·발행·백업·통계와 다이어그램·커버 렌더링을 지원하는 공개 MCP 서버입니다.<br>
A public MCP server for reading, drafting, publishing, backing up, and rendering visuals for Velog content.

공개 발행은 사용자가 직접 활성화해야 하며, npm 패키지와 Claude Code 플러그인으로 배포합니다.<br>
Public publishing requires explicit opt-in; distributed through npm and a Claude Code plugin.

`TypeScript` `Node.js 22.18+` `MCP` `GraphQL` · [npm v0.9.6](https://www.npmjs.com/package/@milcho0604/velog-mcp) · **684 tests**

### 🧚 [페어리 (Fairy)](https://github.com/milcho0604/fairy)

화면 위를 돌아다니는 작은 페어리가 할 일·일정·메모를 챙겨 주는 데스크톱 비서입니다.<br>
A desktop companion that helps manage to-dos, events, and notes through a little fairy living on your screen.

Claude Code·Codex 등 AI CLI와 로컬 AI를 연결하고, MCP로 할 일·메모·일정을 다룰 수 있습니다.<br>
Connects AI CLIs such as Claude Code and Codex or an on-device AI, with MCP integration for to-dos, notes, and events.

<p align="center">
  <a href="https://fairy.moilga.com">
    <img src="https://raw.githubusercontent.com/milcho0604/fairy/main/docs/assets/screens/desktop.png" alt="Fairy desktop app with three companions, a daily planning panel, and an event reminder" width="780">
  </a>
</p>

`Electron` `TypeScript` `React` `MCP` `Local AI` · [홈페이지 / Website](https://fairy.moilga.com) · [다운로드 / Download](https://fairy.moilga.com/download/)

### 🏥 [TODAKTODAK](https://github.com/milcho0604/TodakTodak_backend)

실시간 소아과 예약·대기 현황과 비대면 진료를 구현한 팀 프로젝트로, **한화시스템 BEYOND SW Camp 7기 최종 프로젝트 1위**를 수상했습니다.<br>
A real-time pediatric reservation and telemedicine platform. **1st-place final project at Hanwha Systems BEYOND SW Camp.**

**Role:** Backend · Frontend · Deployment<br>
`Spring` `Vue.js` `Kubernetes` `Kafka` `Prometheus` `Grafana` · [![Frontend Repo](https://img.shields.io/badge/Frontend_Repo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/milcho0604/TodakTodak_frontend)

### 🥗 [MealPlan](https://github.com/milcho0604/MealPlanning)

가족·그룹이 식단과 냉장고 재료, 쇼핑 목록을 함께 관리하고 알림을 받는 개인 프로젝트입니다.<br>
A personal mobile project for shared meal planning, pantry management, shopping lists, and scheduled notifications.

`React Native` `Expo` `NestJS` `Turborepo` `Supabase` `AWS S3`

### 🧩 Published Chrome extensions

- **[Universal Decoder](https://github.com/milcho0604/universal-decoder)** ([Chrome Web Store](https://chromewebstore.google.com/detail/universal-decoder-all-in/ghkcchkhafjdhahkmkbakfedbbifdibb)): URL, Base64, JWT 등 10가지 이상의 인코딩을 자동 감지해 로컬에서 디코딩합니다.
- **[Emoji Pocket](https://github.com/milcho0604/EMOJI-POCKET)** ([Chrome Web Store](https://chromewebstore.google.com/detail/%EC%9D%B4%EB%AA%A8%EC%A7%80-%ED%8F%AC%EC%BC%93/nopjdllffljcogdfcilmhhbjjjanoccj)): 한글·영문 검색, 즐겨찾기, 최근 사용과 기기 간 동기화를 지원합니다.

## Technologies

| Area | Technologies |
|---|---|
| **Backend** | <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java" align="left"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" align="left"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000" alt="JavaScript" align="left"><img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring" align="left"><img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" align="left"><img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" align="left"><br clear="all"> |
| **Data & messaging** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" align="left"><img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB" align="left"><img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" align="left"><img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" align="left"><br clear="all"> |
| **Platform & operations** | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" align="left"><img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" align="left"><img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" align="left"><img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" align="left"><img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" align="left"><br clear="all"> |
| **Observability** | <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" align="left"><img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" align="left"><img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" alt="k6" align="left"><br clear="all"> |
| **Frontend & mobile** | <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" align="left"><img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" align="left"><img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=000" alt="React Native" align="left"><br clear="all"> |
