# FitProof — 피트니스 트레이너 검증 채용 플랫폼

AI 부트캠프 6기 **10팀** 프로젝트입니다. 피트니스 센터 대표·관리자가 **면접 전에** 트레이너의 역량을 판단할 수 있도록, 프로필·케이스 테스트 결과·평가 데이터를 묶어 보여주는 채용 플랫폼입니다.

10개 팀 중 구현 범위가 가장 넓습니다. (브랜치 21개, 커밋 52개)

## 문제 정의

피트니스 센터 대표는 트레이너 채용이 급한 상황에서 실력 있는 인재를 빠르게 뽑으려 합니다. 하지만 이력서와 자격증만으로는 회원 지도 역량, 수업 스타일, 매출 기여 가능성을 판단하기 어렵습니다.

잘못 뽑으면 약 3개월의 시간 낭비, 재교육 비용, 회원 이탈, 운영 손실이 발생합니다. 채용 실패 1회당 손실은 수백만 원대로 가정합니다.

**기회** — 피트니스 업계에는 트레이너 역량을 객관적으로 비교할 신뢰 기준이 없습니다. FitProof는 검증 프로필·평가 문항·케이스 테스트 결과·포트폴리오 템플릿을 묶어 채용 전 판단 근거를 제공합니다.

## 역할과 화면

두 개의 역할이 각자 흐름을 가집니다.

**채용자(센터 대표·관리자)**

| 화면 | 설명 |
| --- | --- |
| `RecruiterHome` | 채용자 홈 |
| `Trainers` | 트레이너 목록 — 조건 기반 필터·추천 |
| `TrainerDetail` | 트레이너 상세 |
| `GradingReport` | AI 채점 리포트 |

**트레이너(`candidate`)**

| 화면 | 설명 |
| --- | --- |
| `Onboarding` | 온보딩 — 조건 입력, 임시 저장 지원 |
| `TrainerFlow` | 케이스 테스트·인증·채용 제안 대응 |

하위 PRD는 `docs/prd-trainer-flow-1.0.md`입니다. 역할 접근 제어는 `components/RequireRole.tsx`가 담당합니다.

## 기술 스택

React 18 · TypeScript · Vite · React Router 7 · Tailwind CSS 4 · Docker (Node 22)

## 실행 방법

```bash
bun install
```

```bash
bun run dev
```

`.env.example`을 참고해 `.env`를 먼저 만들어야 합니다.

테스트 — 10개 팀 중 유일하게 테스트가 있습니다.

```bash
npm test
```

빌드 확인:

```bash
bun run build
```

## 폴더 구조

```
src/
├── routes/
│   ├── Home.tsx · Login.tsx
│   ├── RecruiterHome.tsx
│   ├── Trainers.tsx · TrainerDetail.tsx
│   ├── Onboarding.tsx · onboardingConditions.ts · onboardingDraft.ts
│   ├── TrainerFlow.tsx
│   ├── GradingReport.tsx
│   └── trainerFilters.ts
├── components/
│   ├── TrainerCard.tsx · TrainerFilterBar.tsx
│   ├── HireProposalButton.tsx · RequireRole.tsx
│   ├── match/
│   └── Avatar · ChipGroup · Segmented · ProductHeader
├── data/           trainers · gradingReports 샘플 데이터
├── lib/            notifications · offers
├── auth/session.ts 세션 관리
├── demoMode.ts     데모 모드
└── trainerFlow.ts
tests/              node:test 기반 테스트
```

## 문서

| 문서 | 내용 |
| --- | --- |
| `AGENTS.md` | AI 작업 시 지켜야 할 실행 규칙 |
| `docs/prd-1.0.md` | 제품 요구사항 (문제 정의·목표·역할) |
| `docs/prd-trainer-flow-1.0.md` | 트레이너 플로우 하위 PRD |
| `docs/project-rules.md` | 협업·브랜치·PR·병합 기준 |
| `docs/data-guide.md` | 데이터 이름·상태값·역할 기준 |
| `docs/design-system.md` | 화면 디자인 기준 |
| `docs/firebase-guide.md` | Firebase 사용 범위·환경변수·배포 |
| `docs/onboarding.md` | 클론 직후 팀 온보딩 절차 |

## 브랜치

기본 브랜치는 `main`이며, 총 21개 브랜치가 보존되어 있습니다. 대부분 `student/<이름>/<작업>` 규칙을 따르는 개인 작업 브랜치입니다.

```bash
git branch -r
```

## 주의사항

- `.env`는 Git에 올리지 않습니다.
- 팀장이 PR 최종 병합을 담당합니다.

---

## 아카이브 안내

이 저장소는 AI 부트캠프 **6기 수료 자료를 보존하기 위한 아카이브**입니다.

- 원본 저장소 `AL06-Class/AL06TEAM10` 는 그대로 유지되며, 이 저장소는 사본입니다.
- 브랜치 21개와 전체 커밋 히스토리를 원본과 동일하게 보존했습니다. (README 커밋만 추가)
- **GitHub Actions는 비활성화**되어 있습니다.
- 코드와 문서는 학습·참고용입니다. 로컬 실행은 가능하지만 운영 용도로 사용하지 않습니다.
