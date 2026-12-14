# Hyeonjun Kil

**Backend Engineer · Platform Part Leader**

6개 라이브 게임의 공통 백엔드를 설계·운영합니다. DB 병목·동시성·공통 패키지를 다루며, BE·FE·AI 3인 파트의 설계·검증 기준을 이끕니다.

<div align="center">

  [![Resume](https://img.shields.io/badge/Resume-30A9DE?style=flat-square&logo=Google%20Docs&logoColor=white)](https://career.kilpenguin.com/)
  [![Blog](https://img.shields.io/badge/Blog-DD0B78?style=flat-square&logo=Astro&logoColor=white)](https://blog.kilpenguin.com/)
  [![Email](https://img.shields.io/badge/kboxstar@gmail.com-EA4335?style=flat-square&logo=Gmail&logoColor=white)](mailto:kboxstar@gmail.com)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=LinkedIn&logoColor=white)](https://linkedin.com/in/kilhyeonjun)

  ![AI Dev Infra](https://img.shields.io/badge/AI%20Dev%20Infra-0--to--1%20Platform-8B5CF6?style=flat-square)

</div>

## Featured Project · Harness Launcher

[Harness Launcher](https://github.com/kilhyeonjun/harness-launcher) gives each project a named command for Claude Code, Codex, or Kiro on macOS. Check which project a directory selects before starting an agent.

[Try the two-profile demo](https://github.com/kilhyeonjun/harness-launcher-demo#try-the-public-launcher): compare `harness-auto --explain codex` in two registered directories and their unregistered parent. No AI login is needed.

Native Codex uses a project-scoped `CODEX_HOME` for configuration, MCP settings and session history. [Native sign-in remains shared](https://github.com/kilhyeonjun/harness-launcher/blob/main/docs/codex-integration.md#auth-behavior), and skills can include global entries. This is not an account boundary or an OS sandbox.

## 👋 About Me

직접 설계·구현하는 백엔드 엔지니어입니다. 공통 패키지와 완료 기준을 팀에 적용하고, AI 도구 산출물은 테스트·리뷰로 검증합니다. 아래 실무 사례에는 선택 이유와 측정 조건을, 공개 프로젝트에는 직접 확인할 수 있는 코드·테스트를 연결했습니다.

## Impact Snapshot

- **운영 DB 병목:** 백필 처리량 **9.3→247건/분** — [원인 분석과 쿼리 변경](https://career.kilpenguin.com/portfolio/rds-saturation-rca/).
- **채팅 서버 설계:** **6K msg/s 부하 시험에서 ACK p95 767.6→6.6ms** — [채널 샤딩과 원자성 경계](https://career.kilpenguin.com/portfolio/realtime-game-chat/). dev/sandbox 시험이며 라이브 트래픽 수치가 아닙니다.
- **공통 플랫폼:** **7개 프로젝트 업그레이드 반영 약 3시간→15분** — [패키지·CI 설계와 이관 회귀](https://career.kilpenguin.com/portfolio/shared-package-ci-platform/).

## Core Strengths

- **Backend Architecture** — DB 최적화, 동시성 제어, 이벤트 기반 아키텍처
- **Game / Cloud Infrastructure** — 게임 서버, AWS 인프라, 운영 자동화
- **Engineering Quality** — 테스트, 코드 리뷰, GitHub Actions, 반복 가능한 개발 프로세스
- **AI Development Infrastructure** — Claude Code, Codex, Amazon Q, RAG, MCP, Git Hooks 기반 컨텍스트/품질 관리

## Featured Highlights

### 🎤 Games on AWS 2025

**Amazon Q Developer를 활용한 개발 생산성 향상** 발표<br>
개발자 1인이 10일 만에 **시간당 병렬 처리 Job 수 기준** 데이터 파이프라인 용량을 **270배 확장**한 사례를 공유했습니다.

[📺 발표 영상](https://www.youtube.com/watch?v=2jRicD15jXk) · [발표 후기](https://www.linkedin.com/posts/kilhyeonjun_%EC%A0%9C-%EC%83%9D%EC%95%A0-%EC%B2%AB-%EB%8C%80%EC%99%B8-%EC%BB%A8%ED%8D%BC%EB%9F%B0%EC%8A%A4-%EB%B0%9C%ED%91%9C%EB%A5%BC-%EC%84%B1%EA%B3%B5%EC%A0%81%EC%9C%BC%EB%A1%9C-%EB%A7%88%EC%B3%A4%EC%8A%B5%EB%8B%88%EB%8B%A4-%EC%A7%80%EB%82%9C-10%EC%9B%94-activity-7383826538632249344--0Yz)

<a href="https://www.youtube.com/watch?v=2jRicD15jXk">
  <img src="https://img.youtube.com/vi/2jRicD15jXk/maxresdefault.jpg" alt="Games on AWS 2025" width="520" />
</a>

### 공개 코드로 확인할 수 있는 작업

| 프로젝트 | 확인할 설계·검증 | 근거 |
|---|---|---|
| [Harness Launcher](https://github.com/kilhyeonjun/harness-launcher) | 프로젝트 경계별 런타임 격리, 영속 접수·목적지별 FIFO, 중복 접수·대기 timeout 처리 | [사례와 검증 범위](https://career.kilpenguin.com/portfolio/ai-coding-harness/) |
| [대신물류 배차 원장](https://github.com/kilhyeonjun/daesin-logistics-bot-be) | ARM64 배포·복구, singleton 수집, 실제 변경 행과 API 일치 관측 | [운영 사례와 한계](https://career.kilpenguin.com/portfolio/daesin-logistics-bot/) |
| [콘서트 예약](https://github.com/hhpb-code/hhplus-concert) | 좌석·지갑 경합 범위, 낙관적 락·사용자 단위 분산 락, 공개 부하 보고서 | [코드·테스트 연결](https://career.kilpenguin.com/portfolio/concert-reservation/) |

대신물류의 운영 기록은 운영자가 기록한 단일 배포 관측으로, 독립 검증이나 가동률·최신성 SLA가 아닙니다.

## 🛠️ Tech Stack

<div align="center">

**Backend**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=TypeScript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=NestJS&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=Node.js&logoColor=white)

**Infra / Data**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=Amazon%20AWS&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=MySQL&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=Redis&logoColor=white)

**Quality / Automation**<br>
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=Jest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=GitHub%20Actions&logoColor=white)
![Git Hooks](https://img.shields.io/badge/Git%20Hooks-181717?style=flat-square&logo=Git&logoColor=white)

**AI Dev Infra**<br>
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square)
![Codex](https://img.shields.io/badge/Codex-111827?style=flat-square)
![Amazon Q](https://img.shields.io/badge/Amazon%20Q-FF9900?style=flat-square&logo=Amazon%20AWS&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-8B5CF6?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-6366F1?style=flat-square)

</div>

## 🌍 Open Source Contributions

외부 공개 소프트웨어 **8개 프로젝트에 PR 32건 병합**(2026-12-14 기준). 개인 저장소와 스터디·커뮤니티 저장소는 제외했습니다. 프로젝트별 건수를 누르면 GitHub의 해당 병합 목록을 볼 수 있습니다.

| Project | Merged PRs | 대표 기여 |
|---|---:|---|
| [Ovis](https://github.com/ovis-sh/ovis) | [20](https://github.com/ovis-sh/ovis/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | 터미널 패널별 `CODEX_HOME`에서 대화 기록 읽기 [#486](https://github.com/ovis-sh/ovis/pull/486) · 로컬 푸시가 정상일 때 상태 폴링 줄이기 [#2722](https://github.com/ovis-sh/ovis/pull/2722) |
| [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | [4](https://github.com/code-yeongyu/oh-my-openagent/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | Anthropic 모델별 캐시 컨텍스트 한도 반영 [#2664](https://github.com/code-yeongyu/oh-my-openagent/pull/2664) · Claude Code 모델 별칭을 사용자 지정 provider로 라우팅 [#3295](https://github.com/code-yeongyu/oh-my-openagent/pull/3295) |
| [opencode](https://github.com/anomalyco/opencode) | [1](https://github.com/anomalyco/opencode/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | macOS에서 데스크톱 sidecar 시작 시 멈춤 방지 [#15136](https://github.com/anomalyco/opencode/pull/15136) |
| [CodexBar](https://github.com/steipete/CodexBar) | [1](https://github.com/steipete/CodexBar/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | Kiro CLI의 새 Q Developer 출력 형식 지원 [#288](https://github.com/steipete/CodexBar/pull/288) |
| [kiro-gateway](https://github.com/jwadow/kiro-gateway) | [2](https://github.com/jwadow/kiro-gateway/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | AWS SSO 토큰 갱신 전 SQLite 자격 증명 다시 읽기 [#22](https://github.com/jwadow/kiro-gateway/pull/22) · `toolResults`가 있을 때 thinking 태그를 넣지 않아 잘못된 요청 방지 [#23](https://github.com/jwadow/kiro-gateway/pull/23) |
| [atlassian-skills](https://github.com/langpingxue/atlassian-skills) | [2](https://github.com/langpingxue/atlassian-skills/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | Jira Cloud의 새 JQL 검색 엔드포인트로 전환 [#6](https://github.com/langpingxue/atlassian-skills/pull/6) · API v3 댓글에 ADF 형식 적용 [#7](https://github.com/langpingxue/atlassian-skills/pull/7) |
| [SuperClaude_Plugin](https://github.com/SuperClaude-Org/SuperClaude_Plugin) | [1](https://github.com/SuperClaude-Org/SuperClaude_Plugin/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | 설치 문서의 마켓플레이스 이름 수정 [#18](https://github.com/SuperClaude-Org/SuperClaude_Plugin/pull/18) |
| [cyan](https://github.com/coralblack/cyan) | [1](https://github.com/coralblack/cyan/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) | 조회 조건에 `NOT IN` 연산자 지원 추가 [#110](https://github.com/coralblack/cyan/pull/110) |

## 📅 Activities

- **[2026.04 ~ 진행중] AI 코딩 하네스 프레임워크** — 팀 공유 AI 개발 인프라, RAG/MCP/Git Hooks 기반 컨텍스트·품질 관리
- **[2026.01 ~ 진행중] 시스템 디자인 스터디 2권** — [리포지토리](https://github.com/seungwontech/system-design-study2)
- **[2025.10] Games on AWS 2025 컨퍼런스 발표** — 시간당 병렬 처리 Job 수 기준 파이프라인 용량 270배 확장 사례
- **[2025.10 ~ 2025.12] Node.js 디자인 패턴 바이블 스터디** — [리포지토리](https://github.com/TSBM-Studio/nodejs-design-pattern-study)
- **[2025.08 ~ 2025.10] 시스템 디자인 스터디 1권** — [리포지토리](https://github.com/jyjae/system-design-study)
- **[2024.09 ~ 2024.11] 항해 플러스 백엔드 6기** — TDD, Clean Architecture, 대용량 트래픽 처리 — [프로젝트](https://github.com/hhpb-code)
- **[2024.03] AWS SES 이벤트 로깅 기술 세미나** — [세미나 내용 보기](https://jnp.tech/posts/2024-03-aws-ses-event-log)

## 📜 Certifications

| Date | Certification | Issuer |
|------|---------------|--------|
| 2025.12 | SQLD (Structured Query Language Developer) | 한국데이터산업진흥원 |
| 2023.06 | 정보처리기사 | 한국산업인력공단 |

<details>
<summary><b>AI coding activity</b></summary>

[![Tokscale Stats](https://tokscale.ai/api/embed/kilhyeonjun/svg?template=minimal&color=blue&graph=1)](https://tokscale.ai/u/kilhyeonjun)

</details>

![footer](https://capsule-render.vercel.app/api?type=waving&color=30A9DE&height=120&section=footer)
