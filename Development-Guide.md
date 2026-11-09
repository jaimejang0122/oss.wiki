# Development Guide

이 문서는 팀이 따르는 개발 규칙을 정리합니다.

## 브랜치 전략 (GitHub Flow)
- `main`은 항상 배포 가능한 상태로 유지합니다.
- 새 작업은 최신 `main`에서 브랜치를 만들어 진행합니다.

| 접두사 | 용도 |
|---|---|
| `feature/*` | 새 기능 |
| `fix/*` | 버그 수정 |
| `hotfix/*` | 긴급 수정 |
| `docs/*` | 문서 |
| `chore/*` | 설정·기타 |

흐름: 브랜치 생성 → 커밋 → Pull Request → 리뷰 → Squash merge

## 커밋 메시지 (Conventional Commits)
형식: `<type>(<scope>): <subject>`

예시: `feat: add login form UI`, `docs(adr): add ADR template`, `ci: add issue auto-reply workflow`

## 코드 리뷰 태그
- `[MUST]`: 반드시 수정
- `[SHOULD]`: 수정 강력 권장
- `[NITS]`: 사소한 제안

자세한 내용: [코드 리뷰 가이드](https://github.com/jaimejang0122/oss/blob/main/docs/REVIEW_GUIDE.md)

## 기술 결정 기록 (ADR)
중요한 결정은 [docs/adr](https://github.com/jaimejang0122/oss/tree/main/docs/adr)에 템플릿 형식으로 기록합니다.

환경 설정은 [[Getting Started]], 문제 해결은 [[Troubleshooting]]을 참고하세요.

---
**관련 문서:** [[Home]] · [[Getting Started]] · [[Troubleshooting]]