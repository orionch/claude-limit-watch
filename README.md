# claude-limit-watch

A tiny GitHub Actions workflow that asks Claude (via [claude-code-action](https://github.com/anthropics/claude-code-action)) to check for **Claude usage-limit and credit news** twice a week — temporary limit boosts, limit resets, free credits, promotions with deadlines — and emails you a short summary. If there is nothing new, no mail is sent.

Claude 사용량 한도·크레딧 이벤트(한도 상향, 리셋 보너스, 무료 크레딧, 마감 있는 프로모션)를 주 2회 조사해 메일로 보내는 GitHub Actions 워크플로입니다. 새 소식이 없으면 메일을 보내지 않습니다.

## How it works

1. `schedule` runs every Monday and Wednesday at 01:30 UTC (10:30 KST). Edit the cron line in `.github/workflows/watch.yml` to change it.
2. Claude reads `prompt.md` and searches official sources (release notes, changelog, status page, news) plus the web, then writes `report.md`.
3. The first line of `report.md` is the mail subject. The mail step sends it through [Resend](https://resend.com). Runs that report "no news" are skipped; failed runs always send a mail with a link to the run log.

The research instructions live in `prompt.md`, so you can change what it looks for without touching the workflow. The prompt is written in Korean; translate it if you want English reports. The mail step skips a run when the subject contains `새 소식 없음` or `No news`, and always sends when it contains `할 일 있음` or `Action needed` — keep one of these phrases in your translated subject rules.

## Setup

1. Fork or copy this repository.
2. Add these secrets in **Settings → Secrets and variables → Actions**:

| Name | Value |
| --- | --- |
| `CLAUDE_CODE_OAUTH_TOKEN` | Token from `claude setup-token` (Claude Pro/Max subscription) |
| `RESEND_API_KEY` | Resend API key |
| `MAIL_TO` | Recipient address. With Resend's free `onboarding@resend.dev` sender, this must be the address you signed up with |

3. Forks start with scheduled workflows disabled. Open the **Actions** tab and enable workflows first.
4. Run it once by hand: **Actions → Claude limit watch → Run workflow**.

## Status

The workflow ran successfully in September 2026. The author's own scheduled runs later failed because the OAuth token was rejected (see Troubleshooting), so the schedule is disabled in this repository. The workflow itself is unchanged.

## Troubleshooting

- **Run fails after about 2 seconds with `is_error: true` and no model usage**: the OAuth token was rejected. Run `claude setup-token` again and update `CLAUDE_CODE_OAUTH_TOKEN`.
- **No mail arrives**: check the "메일 발송" step log. Resend rejects recipients other than your own address until you verify a domain.

## License

MIT
