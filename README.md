# claude-limit-watch

Claude 사용량 한도, 크레딧 이벤트를 매주 월, 수 10:30 KST에 조사해서 메일로 보냄.

- 실행: GitHub Actions (`.github/workflows/watch.yml`)
- 조사 지시문: `prompt.md` (수정하면 다음 실행부터 반영)
- 메일 발송: Resend
- "새 소식 없음"이면 메일 안 보냄. 실행 실패는 보냄

## 필요한 비밀값 (Settings → Secrets and variables → Actions)

| 이름 | 내용 |
| --- | --- |
| `CLAUDE_CODE_OAUTH_TOKEN` | `claude setup-token`으로 발급한 토큰 |
| `RESEND_API_KEY` | Resend API 키 |
| `MAIL_TO` | 받을 메일 주소 (Resend 가입 주소와 같아야 함) |

## 수동 실행

Actions 탭 → Claude limit watch → Run workflow
