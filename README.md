# 길현준 · Hyeonjun Kil

TypeScript와 Node.js로 서버를 만드는 백엔드 엔지니어입니다. 게임 회사에서 여러 게임이 함께 쓰는 서버와 공통 패키지를 맡고 있고, 플랫폼 파트를 이끕니다.

느린 곳은 재 보고 고치고, 실패했을 때 무엇이 남는지까지 정해 둡니다.

**[이력서](https://career.kilpenguin.com/)** · **[경력기술서](https://career.kilpenguin.com/career/)** · **[포트폴리오](https://career.kilpenguin.com/portfolio/)** · **[블로그](https://blog.kilpenguin.com/)** · [LinkedIn](https://linkedin.com/in/kilhyeonjun) · [kboxstar@gmail.com](mailto:kboxstar@gmail.com)

## 회사에서 한 일

| 문제 | 바뀐 것 | 확인한 곳 |
|---|---|---|
| [여러 채널의 메시지가 저장 노드 하나에 몰려 응답이 밀렸습니다](https://career.kilpenguin.com/portfolio/#c-chat) | 접수 응답 시간(p95) 약 99% 단축 | 개발 환경 부하 시험 |
| [과거 집계를 다시 만드는 일이 데이터베이스 한계에 막혔습니다](https://career.kilpenguin.com/portfolio/#c-agg) | 처리량 약 26배 | 운영 환경 |
| [공통 패키지를 고칠 때마다 도는 CI가 오래 걸렸습니다](https://career.kilpenguin.com/portfolio/#c-package) | CI 시험 평균 시간 약 60% 단축 | 나눠 돌린 시험의 실행 시간 |

회사 코드는 공개할 수 없어 구조와 판단, 비율만 적었습니다.

## 코드로 볼 수 있는 작업

| 저장소 | 볼 만한 곳 |
|---|---|
| [harness-launcher](https://github.com/kilhyeonjun/harness-launcher) | 프로젝트마다 AI 코딩 도구의 설정과 대화 기록을 나눠 실행하는 macOS 명령줄 도구입니다. [로그인 없이 해 보는 예제](https://github.com/kilhyeonjun/harness-launcher-demo#try-the-public-launcher)가 있습니다. |
| [family-budget-demo](https://github.com/kilhyeonjun/family-budget-demo) | 둘이 쓰던 가계부의 공개 데모입니다. 지어낸 자료로 움직입니다. |
| [hhplus-concert](https://github.com/hhpb-code/hhplus-concert) | 같은 좌석에 예약이 몰려도 하나만 남게 하고, 충전과 결제가 겹쳐도 잔액이 맞게 만든 교육 과제입니다. 통합 시험과 부하 시험 기록이 있습니다. |

## 오픈소스 기여

외부 프로젝트 8곳에 PR 32건이 병합됐습니다(2026년 12월 기준).

- **[Ovis](https://github.com/ovis-sh/ovis/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun)** 20건: 푸시가 정상일 때 상태 확인 요청 줄이기([#2722](https://github.com/ovis-sh/ovis/pull/2722)), 터미널 패널별 대화 기록 읽기([#486](https://github.com/ovis-sh/ovis/pull/486))
- **[oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun)** 4건: 모델별 캐시 한도 반영([#2664](https://github.com/code-yeongyu/oh-my-openagent/pull/2664))
- **[opencode](https://github.com/anomalyco/opencode/pull/15136)** 1건: macOS 데스크톱 앱이 시작할 때 멈추는 문제 수정
- **[kiro-gateway](https://github.com/jwadow/kiro-gateway/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun)** 2건: 토큰 갱신 전에 저장된 자격 증명을 다시 읽기([#22](https://github.com/jwadow/kiro-gateway/pull/22))
- 그 밖에 [atlassian-skills](https://github.com/langpingxue/atlassian-skills/pulls?q=is%3Apr+is%3Amerged+author%3Akilhyeonjun) 2건, [CodexBar](https://github.com/steipete/CodexBar/pull/288), [cyan](https://github.com/coralblack/cyan/pull/110), [SuperClaude_Plugin](https://github.com/SuperClaude-Org/SuperClaude_Plugin/pull/18) 각 1건

## 발표와 글

- Games on AWS 2025: Amazon Q Developer를 활용한 개발 생산성 향상 ([영상](https://www.youtube.com/watch?v=2jRicD15jXk))
- 이메일 발송 결과를 수집하고 실패를 알리는 구조 ([jnp.tech](https://jnp.tech/posts/2024-03-aws-ses-event-log))
