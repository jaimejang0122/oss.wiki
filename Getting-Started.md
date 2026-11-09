# Getting Started

이 문서는 프로젝트에 처음 참여할 때 필요한 개발 환경 설정 방법을 설명합니다.

## Development Setup
1. 레포 클론: VS Code에서 `Cmd + Shift + P` → `Git: Clone` → `https://github.com/jaimejang0122/oss` 입력
2. 클론한 폴더를 VS Code에서 열기
3. 커밋 작성자 설정 (VS Code 터미널)
    - `git config --global user.name "이름"`
    - `git config --global user.email "이메일"`
4. GitHub CLI 로그인: `gh auth login`

## 첫 기여하기
1. 최신 `main`에서 작업 브랜치를 만듭니다. (예: `feature/login-page`)
2. 작업 후 Conventional Commits 형식으로 커밋합니다.
3. 푸시하고 Pull Request를 만듭니다.

브랜치·커밋·리뷰 규칙은 [[Development Guide]]를, 문제가 생기면 [[Troubleshooting]]을 확인하세요.

---
**관련 문서:** [[Home]] · [[Development Guide]] · [[Troubleshooting]]