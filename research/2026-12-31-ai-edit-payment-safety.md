# AI에게 수정을 맡겼다가 결제가 깨지지 않게: 백업·수정 범위 지정·재테스트 순서

- 대상 콘텐츠: 2026-12-31(목) 카드뉴스 8장, 바이브코딩 실전 축
- 확인일: 2026-12-31 (UTC)

## 출처 신뢰성 표시
- [원문] 페이지를 직접 열람함(작은 모델의 요약을 거침). `code.claude.com` 2건만 해당
- [스니펫] 검색 결과 요약 기반. 원문 미열람이므로 게시 전 재확인 권장
- 접속 불가: `docs.lovable.dev`, `cursor.com`은 이 세션에서 직접 접속 실패(네트워크 허용 목록 밖으로 추정) → [스니펫]. `reddit.com`은 검색 도구가 접근할 수 없어 Reddit 원문 목소리는 수집하지 못함
- 원문 페이지에 섞인 에이전트용 지시문(검색 API 사용 안내 등)은 따르지 않음

## 핵심 요약 (3줄)
- 화면 하나를 고쳐 달라는 요청에도 공용 코드와 결제 처리 코드가 함께 바뀔 수 있어요(2차 사례 근거, 빈도 통계 아님).
- 순서: 커밋·백업 → 건드리지 말 범위 명시 → 바뀐 파일 확인 → 테스트 환경에서 결제 한 바퀴 → 배포 후 운영 화면 확인.
- "건드리지 마"는 부탁이고, 체크포인트·되돌리기는 모든 것을 되돌리지 않아요(DB, 명령어로 바뀐 파일 등).

## 페인포인트 TOP 5
빈도/강도는 수집한 자료를 보고 매긴 정성 판단이며 통계가 아니다. 영문 인용 대부분은 2차 글을 거친 것이다.

- [P1] 구독 버튼 같은 화면 변경이 결제·권한 연동까지 바꿈 | 중/상 | "새 결제는 성공처럼 보였지만 뒤에서는 완료되지 않았다"(요약 번역, 직접 인용 아님) | https://getdevdone.com/blog/the-vibe-coding-tax-a-payment-integration-broken-by-ai-restored-by-engineering.html [스니펫, 수리 업체의 자체 사례]
- [P2] 결제를 붙이는 중 AI가 잘 되던 다른 코드를 다시 씀 | 중/상 | "while adding payments, it would rewrite the auth code and everything broke" | https://ciocandco.com/writing/what-breaks-in-vibe-coded-apps [스니펫, 커뮤니티 글을 모은 2차 분석, 원 게시물 미확인]
- [P3] 고칠 때마다 다른 곳이 깨짐(AI가 의존 관계를 모르고 공용 코드를 수정) | 상/중 | 직접 인용 없음 | https://dev.to/anatolysilko/why-your-vibe-coded-app-keeps-breaking-every-time-you-fix-something-48p0 [스니펫, 개인 블로그]
- [P4] 되돌리기 버튼을 믿었는데 버튼이 안 보이거나 일부만 복원됨 | 중/중 | "Restore Checkpoint button missing"(글 제목) | https://forum.cursor.com/t/restore-checkpoint-button-missing-in-local-agent-chat-despite-checkpoints-on-disk-regression/167252 , https://forum.cursor.com/t/the-changes-are-not-rolled-back-after-clicking-the-restore-checkpoint-button/176899 [스니펫, 사용자 버그 제보, 버전별 상이]
- [P5] 키를 코드·저장소에 넣었다가 뒤늦게 지우기만 함 | 중/상 | 직접 인용 없음. 상세 근거는 기존 리서치 `research/2026-11-26-api-key-leaks.md`

## 확인된 사실

### 1. 수정 전 백업
- Claude Code는 파일 편집 도구로 바꾼 내용을 체크포인트로 남기고 `/rewind`로 되돌릴 수 있다. 버전 관리의 대체가 아니라고 명시 | https://code.claude.com/docs/en/checkpointing [원문] | 2026-12-31
- 같은 문서의 한계: 셸 명령으로만 바뀐 파일은 추적하지 않음, 대부분의 서브에이전트 수정은 복원이 안 될 수 있음 | 위 URL [원문] | 2026-12-31
- Cursor 체크포인트는 로컬에 Git과 별도로 저장되며 Agent가 바꾼 것을 되돌리는 용도 | https://cursor.com/docs/agent/chat/checkpoints [스니펫] | 2026-12-31
- Lovable 버전 되돌리기는 코드(및 엣지 함수)를 되돌리며 DB 데이터는 되돌리지 않음 | https://docs.lovable.dev/features/projects/history [스니펫] | 2026-12-31
- Bolt 버전 기록으로 이전 버전을 복원할 수 있고, 현재 DB(Bolt/Supabase)는 바뀌지 않음 | https://support.bolt.new/building/using-bolt/rollback-backup [스니펫] | 2026-12-31
- Git은 `git restore`로 작업 파일을 지정 시점 내용으로 되돌릴 수 있음 | https://git-scm.com/docs/git-restore [스니펫] | 2026-12-31
- 커밋 기본 사용법 | https://git-scm.com/cheat-sheet [스니펫] | 2026-12-31

### 2. 수정 범위 지정
- Lovable 문서는 변경 요청에 "무엇을, 어디에, 무엇은 그대로 둘지"를 함께 적으라고 권장(예: 로그인은 건드리지 말 것) | https://docs.lovable.dev/prompting/prompting-one [스니펫] | 2026-12-31
- Lovable Plan 모드는 코드를 바꾸지 않고 계획을 먼저 보여주며 승인한 내용만 만듦 | https://docs.lovable.dev/features/plan-mode [스니펫] | 2026-12-31
- Claude Code에서 `CLAUDE.md`나 프롬프트의 지시는 안내일 뿐 강제가 아님. 편집을 막으려면 `permissions.deny`의 `Edit(경로)` 규칙 등이 필요하고, 이 규칙도 스크립트·하위 프로세스의 파일 쓰기까지 막지는 못함 | https://code.claude.com/docs/en/permissions [원문] | 2026-12-31
- Cursor `.cursorignore`는 AI 접근을 제한하는 파일이지만 터미널·MCP 도구까지 차단하지 못함 | https://cursor.com/docs/reference/ignore-file [스니펫] | 2026-12-31. 수정 금지 전용 잠금으로 소개하지 말 것

### 3. 변경 확인 (diff)
- `git diff --name-only`는 바뀐 파일 이름만, `git diff --stat`은 파일별 변경량 요약을 보여줌 | https://git-scm.com/docs/git-diff [스니펫] | 2026-12-31
- 주의(Git 일반 동작, 이번에 문서로 재확인하지 않음): 새로 생긴 미추적 파일은 `git diff`에 나오지 않으므로 `git status`도 함께 본다

### 4. 테스트 환경에서 결제 재테스트
- 토스페이먼츠: 테스트 키 환경에서는 승인이 가상으로 처리되어 금액이 차감되지 않음. 웹훅도 테스트 환경에서 연결해 볼 수 있음 | https://docs.tosspayments.com/blog/how-to-test-toss-payments [스니펫, URL 매칭은 재확인 권장] | 2026-12-31
- 토스페이먼츠: 로컬 주소는 웹훅 주소로 등록할 수 없음 | https://docs.tosspayments.com/guides/v2/webhook [스니펫] | 2026-12-31
- 토스페이먼츠 배포 체크리스트: 코드의 키가 라이브 키인지, 상점아이디가 맞는지 확인 | https://docs.tosspayments.com/guides/v2/deploy-checklist [스니펫] | 2026-12-31
- Stripe: 샌드박스는 실제 결제망을 거치지 않으며, 환불은 대기 상태를 거쳐 성공/실패로 바뀔 수 있음 | https://docs.stripe.com/testing [스니펫] | 2026-12-31
- Stripe: 라이브 웹훅 엔드포인트는 따로 등록하고 테스트와 같게 동작하는지 확인 | https://docs.stripe.com/get-started/checklist/go-live.md [스니펫] | 2026-12-31
- 위 내용은 해당 PG에 한정. 테스트 환경 지원 범위는 PG·결제수단마다 다름

### 5. 키·환경변수
- 토스페이먼츠: 시크릿 키를 GitHub·클라이언트 코드처럼 외부에서 보이는 곳에 두지 말 것. 유출 시 재발급 | https://docs.tosspayments.com/reference/using-api/api-keys , https://docs.tosspayments.com/reference/using-api/secret-key-management [스니펫] | 2026-12-31
- GitHub: 노출된 시크릿은 코드에서 지우는 것만으로 부족하고 먼저 폐기·교체해야 함 | https://docs.github.com/en/code-security/secret-scanning/working-with-secret-scanning-and-push-protection/remediating-a-leaked-secret [스니펫] | 2026-12-31
- GitHub: `.env`는 `.gitignore`에 추가 권장 | https://docs.github.com/en/get-started/learning-to-code/storing-your-secrets-safely [스니펫] | 2026-12-31
- OWASP: 키·시크릿을 소스 저장소나 빌드 산출물에 넣지 말 것 | https://cheatsheetseries.owasp.org/cheatsheets/Key_Management_Cheat_Sheet.html [스니펫] | 2026-12-31

## 권장 안전 절차 (위 사실을 묶은 편집 제안, 공식 표준 아님)
0. 결제 관련 목록 적기: 결제 요청, 금액 계산, 결제 완료 처리, 웹훅 수신, 환경변수·키 (파일 경로까지. AI에게 "결제 관련 파일 목록만 알려줘, 고치지 마"로 시작 가능)
1. 잘 되는 상태를 커밋(또는 버전 저장). `.env`가 Git에서 제외돼 있으면 커밋으로는 백업되지 않으므로 키·환경변수·PG 관리화면 설정은 안전한 곳에 따로 관리
2. 범위 지정: "바꿀 것 / 건드리지 말 것 / 건드려야 하면 먼저 물어보기"를 함께 적기
3. 계획 먼저 받고, 수정은 한 번에 하나씩
4. 바뀐 파일 확인: 목록에 결제 파일·패키지·환경 설정이 있으면 멈추고 이유 묻기
5. 테스트 환경에서 한 바퀴: 결제 → 완료 화면 → 주문 기록(상태·금액) → 웹훅 수신 → 취소 → 취소가 주문 기록에 반영. 실패·창 닫기도 한 번
6. 배포 후 운영 확인: 가격 표시, 결제창 열림, 완료·실패 화면, 배포 환경의 키·웹훅 주소, 첫 결제 기록. 실결제 확인은 PG 문서·약관이 허용하는 방식으로만
7. 이상하면 되돌리기: 코드를 되돌려도 DB·환경변수·PG 관리화면 설정·이미 발생한 결제는 따로 확인

복붙용 문장 초안(일반 예시, 바이브페이 기능 아님):
> 이번에는 [바꿀 것]만 수정해줘. 결제 요청, 금액 계산, 결제 완료 처리, 웹훅, 환경변수 파일은 바꾸지 마. 바꿔야 한다면 먼저 이유를 말하고 내 확인을 받아. 끝나면 바뀐 파일 목록을 알려줘.

## 불확실/상충 정보
- AI 수정으로 결제가 깨지는 빈도: 신뢰할 통계 없음. "자주", "대부분" 단정 금지
- P1은 업체 홍보성 사례(테스트 없이 배포했다는 설명 포함), P2는 2차 분석(스레드 수 표기도 본문과 도표가 다르다는 요약이 있음). 비용·기간 수치 사용 금지
- 한국어 커뮤니티에서 "AI 수정 후 결제가 깨졌다"는 직접 후기는 찾지 못함. Reddit 원문도 미수집
- 토스페이먼츠 테스트 결제내역 화면에서 취소할 수 있다는 검색 요약이 있으나 출처 페이지를 특정하지 못함. 화면에 쓰지 말 것
- Cursor 문서의 제품명 표기가 바뀐 흔적이 검색 결과에 있음. 도구별 버튼·메뉴 이름은 변동 가능하므로 카드에는 "체크포인트/버전 기록"으로 일반화
- Lovable의 화면 직접 편집과 버전 기록의 관계, Bolt의 파일 잠금 기능: 공식 문서에서 확인 못함
- AI 대화창에 키를 붙여넣지 말라는 내용을 직접 다룬 공식 문서는 이번에 확인 못함. 일반 보안 권장으로 표현
- **바이브페이의 테스트 키·테스트 환경 제공 여부: 확인 불가** (`brand/vibepay.md`에는 "심사 → 계약 → 연동 테스트 완료 후 이용"만 있음)

## 기존 편과의 구분
| 편 | 다룬 것 | 이번 편에서 |
|---|---|---|
| 11/10 AI 결제 코드 점검(릴스) | 서버 금액 검증 | 반복하지 않음 |
| 11/15 AI 결제 프롬프트 | 처음 연동 요청 명령문 | 이미 만든 결제를 "지키는" 수정 요청 문장만 |
| 11/23 테스트 vs 라이브 | 라이브 전환 실패 원인 | 수정할 때마다 하는 재테스트 |
| 12/17 AI 코드 리뷰 프롬프트 | 다른 AI에게 리뷰 | 리뷰가 아니라 수정 전·후 절차 |

## 카드뉴스 주제 후보
| 제목 후보 | 해결하는 페인포인트 | 바이브페이 연결고리 |
|---|---|---|
| "버튼 색만 바꿨는데 결제가 안 돼요" 막는 순서 (추천) | P1, P3 | 결제 연동은 문서와 함께. 심사·계약·연동 테스트 후 이용 |
| AI에게 수정 시키기 전, 저장부터 | P4 | 연동 테스트 전후의 작업 습관 |
| "결제 파일은 건드리지 마" 이렇게 적어요 | P2 | AI 명령문 + 공식 연동문서(랜딩 사실). 범위 지정 문장은 바이브페이 기능이 아님을 표시 |
| 수정 후 1분, 바뀐 파일 목록부터 | P1, P3 | 연동문서 기준으로 비교 ("1분"은 소요 시간 보증처럼 보이므로 "배포 전"으로 바꾸는 것 권장) |
| 결제 → 완료 → 주문 기록 → 취소, 한 바퀴 다시 | P1 | 신청 절차의 "연동 테스트" 단계 |
| 되돌리기 버튼이 못 되돌리는 것들 | P4 | 연결 약함. 정보성 마무리 |

### 8장 구성 제안
1 표지 / 2 왜 깨지나(화면 수정이 결제까지) / 3 저장·백업 / 4 범위 지정 문장 / 5 바뀐 파일 확인 / 6 테스트 환경 한 바퀴 + 키 붙여넣지 않기 / 7 바이브페이 두 강점 / 8 배포 후 확인·저장 CTA

## 작성 시 주의
- "이렇게 하면 안 깨져요" 같은 보장 표현 금지
- 바이브페이: "D+1일(영업일 기준) 심사, 보완 시 연장될 수 있어요", "비사업자·개인도 PG 연동 (심사·계약 후 이용)". 신청만으로 결제가 켜지지 않음. 문의는 1:1 문의, 평일 10시~17시
- 11/17 오픈 기념 댓글 이벤트는 마감되었으므로 넣지 않음
- 12/17 슬라이드의 `vibe-pay.co.kr` 주소는 `brand/vibepay.md`에 없음. 쓰기 전 사람 확인 필요(이번 편은 "프로필 링크" 표기 권장)
