# Guide

## 브랜치 전략 (GitHub Flow)
- main은 항상 배포 가능한 상태로 유지
- 작업은 main에서 브랜치를 만들어 진행: feature/*, fix/*, hotfix/*, docs/*, chore/*
- PR → 리뷰 → Squash merge

## 커밋 메시지 (Conventional Commits)
형식: `<type>(<scope>): <subject>`
예: `feat: add login form UI`, `docs(adr): add ADR template`

## 코드 리뷰 태그
- [MUST] 반드시 수정
- [SHOULD] 수정 강력 권장
- [NITS] 사소한 제안
자세한 내용: [REVIEW_GUIDE.md](https://github.com/jaimejang0122/oss/blob/main/docs/REVIEW_GUIDE.md)

## 의사결정 기록
아키텍처 결정은 [docs/adr](https://github.com/jaimejang0122/oss/tree/main/docs/adr)에 ADR로 남깁니다.