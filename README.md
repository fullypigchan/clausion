# ✨ Clausion (ClassPulse Twin)

직업훈련 과정의 수강생마다 **디지털 트윈**(숙달도 · 실행력 · 동기 · 이탈 위험 · 상담 필요도)을 만들어, AI가 학습 상태를 추론하고 강사 · 운영자에게 인사이트를 주는 **AI 학습 관리 플랫폼**입니다.

> 팀 레포 [ct-clausion/Openclaude](https://github.com/ct-clausion/Openclaude)의 fork입니다. (3인 팀)

| | |
| --- | --- |
| **유형** | 팀 프로젝트 (2026.04) |
| **담당** | 교육 운영자(Operator) 콘솔 · 공통 레이아웃 · 학생/강사 화면 QA |

## 🛠️ Tech Stack

- **Frontend** — React 19, TypeScript, Vite
- **Backend** — Spring Boot 3.3, Java 17
- **DB** — PostgreSQL 16, Redis
- **Infra** — Docker Compose

## ⚙️ 담당 구현 — 교육 운영자 콘솔

| 화면 | 내용 |
| --- | --- |
| 대시보드 · 운영 리포트 | 과정 전체 현황과 운영 지표 |
| 과정 · 강사 · 수강생 관리 | 과정 상세, 강사 분석, 수강생 관리, 초대 코드 |
| 출결 관리 | 세션별 출석 · 지각 · 보정 |
| 개입 센터 · What-if 시뮬레이션 | 위험 수강생 개입 워크플로우, 개입 효과 시뮬레이션 |
| 공지 · 감사 로그 | 공지사항, 운영자 작업 이력 |

이 밖에 공통 레이아웃 컴포넌트와 학생 · 강사 화면의 QA 이슈(상담 수락/거절, AI 문제 승인 등)를 수정했습니다.
