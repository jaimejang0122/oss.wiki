# Troubleshooting

자주 겪는 문제와 해결 방법입니다. 환경 설정 자체는 [[Getting Started]]를 먼저 확인하세요.

## 푸시가 거절됨 (rejected)
- **원인:** GitHub의 브랜치에 내 PC에 없는 커밋이 있습니다.
- 내가 커밋을 수정한 경우: `git push --force-with-lease origin <브랜치>`
- 다른 사람이 올린 커밋이 있는 경우: `git pull` 후 다시 푸시

## gh 명령이 안 됨
- `gh auth status`로 로그인 상태 확인 → 안 되어 있으면 `gh auth login`

## 커밋에 원하지 않는 파일이 들어감
- `Git: 마지막 커밋 실행 취소` → 해당 파일만 스테이징 취소(−) → 다시 커밋

## main에 직접 푸시가 안 됨
- 브랜치 보호 규칙 때문입니다. 브랜치를 만들어 PR로 반영하세요. (규칙은 [[Development Guide]] 참고)

---
**관련 문서:** [[Home]] · [[Getting Started]] · [[Development Guide]]