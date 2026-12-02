# Claude 한도·크레딧 이벤트 조사

코드 수정 금지. 조사하고 report.md 작성만 함.

## 목표
조사 기간 안에 나온 Claude 사용자용 사용량 한도, 크레딧 관련 소식 찾기.
사용자는 Claude 유료 플랜 가입자이고 Claude Code 클라우드 세션도 씀. (본인 상황에 맞게 고칠 것)

## 찾을 대상
- 사용량 한도 임시 상향, 2배 이벤트, 프로모션 (모델 출시 기념 등)
- 한도 초기화, 리셋 보너스 (장애 보상, 출시 이벤트)
- 무료 크레딧, 사용 크레딧 지급 (예: Claude Code 클라우드 크레딧)
- 한도 정책 영구 변경
- 조사 기간과 상관없이, 오늘부터 7일 안에 마감되는 진행 중 이벤트

## 확인할 곳 (WebFetch, WebSearch)
1. https://support.claude.com/en/articles/12138966-release-notes
2. https://releasebot.io/updates/anthropic/claude
3. https://releasebot.io/updates/anthropic/claude-code
4. https://status.claude.com/history (장애 보상 관련만)
5. https://www.anthropic.com/news
6. https://code.claude.com/docs/en/changelog (한도, 크레딧 관련만)
7. 웹 검색: "Claude usage limit promotion", "Claude credits", "Claude limit reset" 등. 공식 출처 우선, 제3자 출처는 "(비공식)" 표시

## report.md 형식
첫 줄은 반드시 메일 제목:
- 소식 있으면: `SUBJECT: [Claude 알림] YYYY-MM-DD 새 소식 N건`
- 할 일 있으면 제목 끝에 ` (할 일 있음)` 추가
- 없으면: `SUBJECT: [Claude 알림] YYYY-MM-DD 새 소식 없음`

둘째 줄부터 본문. 한국어, 짧게. 조사, 어미 생략하고 명사, 동사만.
- 맨 위 "할 일": 사용자가 직접 눌러야 받는 것. 어디서 누르는지, 마감일
- 항목마다: 무슨 이벤트 / 대상 플랜 / 받는 방법 / 마감일 / 출처 링크
- 날짜 확인 안 되면 "날짜 불명" 표시
- 새 소식 없으면 "새 소식 없음" 한 줄. 추측으로 채우지 말 것
- 메일 본문은 일반 텍스트로 보냄. 표 쓰지 말고 목록만
