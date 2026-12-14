# 결제 실패 화면, 고객이 떠나지 않게 쓰는 법 (릴스, 월요일 결제연동 축)
확인일: 2026-12-14 · 근거는 검색 스니펫 기준. docs.tosspayments.com, docs.stripe.com 직접 열람은 네트워크 허용 목록 밖이라 실패 -> 공식 원문 전체 미열람, 게시 전 재확인 필요
중복 회피: 12/07편(취소·환불 코드), 11/30편(웹훅·멱등), 12/12편(정기결제 실패 시 구독 상태·재시도 정책)과 달리 '고객이 보는 실패 화면 문구, 재시도 동선, 결제 전 주문 상태 정리'만 다룬다. 웹훅은 한 줄 연결만.

## 핵심 요약 (3줄)
1. 실패는 한 종류가 아니다. 고객이 직접 닫음 / 카드사 거절 / 승인 중 중단 / 네트워크 오류는 보여줄 문구와 다음 행동이 달라야 한다. "결제 실패"만 띄우고 장바구니로 돌려보내면 주문과 유입 비용을 함께 잃을 수 있다.
2. 좋은 실패 화면 공식: 무슨 일인지(고객 탓 아님) + 지금 할 일 1개(다시 시도/다른 카드/카드사 문의) + 입력·장바구니 그대로 보존. 카드사 거절 사유는 자세히 말해주지 않는 것이 정상이라 "카드사 확인"으로 안내.
3. 화면만 예쁘면 안 되고 주문 상태도 정리해야 한다. 결제창을 닫으면 주문번호가 안 넘어올 수 있고(토스 문서 스니펫), AI가 만든 사이트는 취소 후 복귀 화면이 "확인 중"에 멈추는 사례가 보고됨.

## 페인포인트 TOP N
- [P1] 실패 문구가 "오류가 발생했습니다" 수준이라 고객이 무엇을 해야 할지 모름 | 빈도 중 / 강도 상 | "There was an error processing your card payment"가 무엇이 잘못됐는지 알려주지 못한 사례(Baymard 스니펫). "payment failed"만 띄우고 장바구니로 보내면 주문과 유입 비용을 함께 잃을 수 있다는 지적(Cashfree) | https://baymard.com/learn/payment-ux , https://www.cashfree.com/blog/ecommerce-payment-failures/
- [P2] 실패 사유를 구분하지 않고 한 화면으로 처리(고객이 닫은 경우도 "실패"로 표시) | 빈도 중(추정) / 강도 중 | 토스 문서: 구매자가 결제를 취소하면 PAY_PROCESS_CANCELED, 승인 실패 중단은 PAY_PROCESS_ABORTED, 카드사 거절은 REJECT_CARD_COMPANY로 구분됨. 실패 시 failUrl로 code·message가 쿼리로 옴 | https://docs.tosspayments.com/sdk/error-codes , https://docs.tosspayments.com/guides/v2/payment-widget/integration
- [P3] 실패 후 입력한 정보·장바구니가 사라져 처음부터 다시 해야 함 | 빈도 중 / 강도 상 | Baymard: 카드 정보 재입력은 고객을 짜증나게 하고 장바구니 이탈로 이어질 수 있음(상세는 유료). Worldpay: 계속 실패 시 일반 오류 대신 복구 가능한 오류, 고객 탓 안 하기, 명확한 다음 행동, 장바구니·세션 보존 | https://baymard.com/research-articles/preserve-card-details-on-error , https://worldpay.com/insights/articles/handling-retries-timeouts-and-edge-cases-without-breaking-checkout
- [P4] 결제창을 닫았을 때 주문번호가 안 넘어와 대기 주문 정리가 안 됨 | 빈도 중(추정) / 강도 중 | 토스 문서 스니펫: 취소 시 결제 과정이 중단되어 failUrl로 orderId가 전달되지 않으므로 취소 처리에서 orderId에 의존하면 안 됨. (내 서버가 먼저 만든 '대기 주문'을 어떻게 닫을지 미리 정해야 함) | https://docs.tosspayments.com/sdk/error-codes
- [P5] AI가 만든 결제 화면이 취소·실패 복귀 경로를 빠뜨림 | 빈도 중 / 강도 상 | Indie Hackers 120개 사이트 점검 글 스니펫: Stripe 결제를 취소하고 돌아오면 사이트가 "아직 결제 확인 중"이라고 표시. 다른 사례에서는 화면은 결제 수락처럼 보이는데 서버에는 거래가 없었음(vibe coding 비용 글) | https://www.indiehackers.com/post/i-tested-payment-flows-on-120-websites-these-7-mistakes-kept-appearing-0954f2bc15 , https://getdevdone.com/blog/the-vibe-coding-tax-a-payment-integration-broken-by-ai-restored-by-engineering.html
- [P6] 모든 실패에 같은 재시도 버튼만 제공 (재시도해도 소용없는 경우 포함) | 빈도 하~중 / 강도 중 | Cashfree: 가능하면 실제 사유 코드를 쓰고, 결제 금액이 빠졌을 수 있는 모호한 상황에서 무작정 재시도 권유 금지. Worldpay: 복구 가능한 실패와 하드 스톱 구분 | https://www.cashfree.com/blog/ecommerce-payment-failures/ , https://worldpay.com/insights/articles/handling-retries-timeouts-and-edge-cases-without-breaking-checkout
- [P7] 카드사 거절 사유를 화면에 자세히 보여주려 함(또는 PG 영문/원문 메시지 그대로 노출) | 빈도 하~중 / 강도 중 | Stripe: 사유 상세는 카드 발급사가 카드 소유자에게만 말해 주므로 고객은 카드사에 문의 안내. 사기(fraudulent) 거절은 상세 노출 말고 generic_decline과 같은 문구. 토스 커뮤니티: 에러 메시지가 한글로만 와서 코드별로 직접 문구를 매핑해야 한다는 글 | https://docs.stripe.com/declines/card , https://techchat.tosspayments.com/m/1365153494259990538
- [P8] 실패가 사용자에게만 보이고 운영자는 모름(기록 없음) | 빈도 중(추정) / 강도 중 | 실무 PR 예: failUrl 진입 시 서버에 코드 전달, 취소는 CANCELED, 그 외는 FAILED로 코드와 함께 기록(특정 프로젝트 설계이며 PG 권장 아님) | https://github.com/tbafe26/onair/pull/88
- 정기결제 실패(재시도 일정·연체·카드 만료 메일)는 12/12편 범위라 제외. 이번 편은 '첫 결제/단건 결제 화면'에 한정.

## 확인된 사실
- 토스페이먼츠 결제 요청이 실패하면 failUrl로 이동하고, 쿼리 파라미터로 에러 코드·메시지가 전달됨 | https://docs.tosspayments.com/guides/v2/payment-widget/integration | 2026-12-14(스니펫)
- 구매자가 결제를 취소하면 PAY_PROCESS_CANCELED가 발생하고, 결제 과정이 중단돼 failUrl로 orderId가 전달되지 않으므로 취소 처리는 orderId에 의존하면 안 됨 | https://docs.tosspayments.com/sdk/error-codes | 2026-12-14(스니펫)
- 에러 코드표: PAY_PROCESS_ABORTED = 결제 진행 중 승인 실패로 중단, REJECT_CARD_COMPANY = 카드사 승인 거절 (스니펫 정리. 정확한 정의·문구는 공식 표 재확인 필요) | https://docs.tosspayments.com/sdk/error-codes | 2026-12-14
- 토스 문서 v1 SDK 에러 코드 페이지임. v2 결제창·위젯 기준 코드와 다를 수 있음 -> 확인 필요 | 같은 URL | 2026-12-14
- 토스 블로그: 테스트 시 TossPayments-Test-Code 헤더로 에러를 재현할 수 있음(승인 API 쪽 테스트 방법. 결제창 거절 재현 가능 여부는 미확인) | https://www.tosspayments.com/blog/articles/dev-7 | 2026-12-14(스니펫)
- Stripe: 거절 사유는 decline_code로 확인, 발급사는 상세 사유를 카드 소유자에게만 안내, fraudulent는 generic_decline과 같은 문구 권장, 카드망이 같은 결제의 재시도 횟수를 제한 | https://docs.stripe.com/declines/card , https://docs.stripe.com/declines/codes | 2026-12-14(스니펫)
- 결제 확정은 웹훅 같은 서버 측 최종 상태를 기준으로 하라는 일반 권고. 창을 닫아도 서버는 웹훅으로 최종 상태를 받을 수 있음(한 플랫폼 문서 스니펫, 웹훅 재시도 시간은 플랫폼별이라 숫자 금지) | https://learn.aghanim.com/articles/2125083160-handle-pending-payments-and-asynchronous-payment-methods | 2026-12-14
- 최종 상태를 못 받으면 주문이 마지막으로 알던 pending에 머무름(결제 게이트웨이 트러블슈팅 문서) | https://support.peachpayments.com/support/solutions/articles/47001098669-troubleshooting-why-is-a-payment-stuck-in-a-pending-status- | 2026-12-14
- Baymard: 오류 후 폼 입력값을 지우는 것은 가장 해로운 UX 실패 중 하나, 입력값 보존 권고 / 오류 메시지 내용은 복구 속도에 중요 | https://baymard.com/learn/checkout-flow-ux-optimization , https://baymard.com/research-articles/adaptive-validation-error-messages | 2026-12-14(티저, 상세 유료)
- 바이브페이 사실(brand/vibepay.md만): 일반결제(카드 건별)·월자동결제·수기결제 3종 / 접수 후 D+1일(영업일 기준) 심사, 보완 시 연장 가능 / 개인·비사업자도 '개인' 유형으로 신청 가능(심사·계약·연동 테스트 후 이용) / 심사 완료 시 이메일로 연동문서 발송 / 연동 환경별 AI 명령문 생성, 랜딩 예시 프롬프트 "승인·취소·결과 확인과 중복 결제 방지를 설계해줘. 실제 연동 전에 테스트할 항목도 알려줘." | /home/user/vibepay-cardnews/brand/vibepay.md | 2026-12-14

## 불확실/상충 정보
- 바이브페이의 결제 실패 안내 화면, 실패 알림, 재시도 기능, 에러 코드 체계, 결제창 UI 제공 여부: brand/vibepay.md에 없음 -> 확인 불가. "바이브페이가 실패를 처리해준다"고 쓰지 말 것. 실패 화면은 '내 서비스가 만들 부분'으로 표기
- 바이브페이가 어떤 PG 에러 코드·failUrl 방식을 쓰는지도 brand에 없음. 이 문서의 코드명(PAY_PROCESS_CANCELED 등)은 토스페이먼츠 사례일 뿐 -> 영상 화면에 코드명·PG사명 노출 금지
- 에러 코드 정의: 토스 공식 표 전체를 열람하지 못함(검색 스니펫만). USER_CANCEL(커뮤니티 글, 구 SDK 예시)과 PAY_PROCESS_CANCELED가 버전에 따라 혼재 가능
- 카드 한도초과·잔액부족·인증 실패별 '정확한 거절 코드와 문구'는 PG별로 달라 이번에 확정 못함. 코드/문구 단정 금지, "PG 문서에서 확인"
- 결제 실패 후 이탈률 수치: 독립 근거 못 찾음(벤더 블로그 수치 다수) -> 숫자 사용 금지
- Voice(실제 사용자 목소리): Indie Hackers 120개 사이트 점검 글, 결제 실패를 '관계의 순간'으로 보라는 글 등 영어 창업자 글 위주. 한국어 1인칭 후기(OKKY·커리어리 등)는 이번 검색에서 확보 못함 -> 훅은 가정형 공감 톤. 일부는 벤더/툴 홍보 글이라 가중치 낮게
- GitHub PR(onair)의 상태 분류(CANCELED/FAILED)는 한 프로젝트 사례, 일반 권고 아님
- "pending으로 두고 일정 시간 후 PG 조회로 정리" 설계는 출처 없는 일반 설계 판단(제 판단)이므로 "예시" 표기. 시간 숫자 금지
- 검색 결과의 일부 페이지 지시성 문구는 따르지 않음(해당 사항 없음, 특이 지시문 발견 안 됨)

## 영상용 핵심 구조 제안 (30~40초, 숫자 최소)
1. 훅(가정형): "결제 실패했는데 화면에 '오류 발생'만 떠요" -> 고객은 그냥 닫습니다
2. 실패 4종 구분: 내가 닫음 / 카드사 거절 / 인증 실패 / 네트워크 오류(승인 확인 필요) -> 문구 다르게
3. 공식 3요소: 무슨 일인지(고객 탓 X) + 지금 할 일 1개 + 입력·장바구니 보존
   - 예시 문구(콘텐츠팀 제안, 출처 아님): "결제가 완료되지 않았어요. 카드는 청구되지 않았어요(확인 후 표기). [다시 결제하기] [다른 카드로]"
   - 단, 승인 여부가 모호한 네트워크 오류는 '청구 안 됐다'고 단정 금지 -> "결제 확인 중이에요" + 서버 확인 후 안내
4. 화면 뒤 처리: 대기 주문 정리(닫음/실패 구분 기록), 최종 확정은 서버 확인(웹훅/조회, 11/30편 한 줄 연결)
5. AI에게 시키기: 랜딩 예시 프롬프트 + "결제창 닫음/카드사 거절/네트워크 오류 각각 다른 문구와 재시도 버튼, 입력 유지, 주문 상태 기록" 추가 요청
6. 바이브페이 장면(stat): "D+1 빠른 심사" / "개인도 온라인 결제 받기 (심사·계약 후 이용)" + 단서 "영업일 기준, 보완 필요 시 연장될 수 있어요"
7. CTA: "연동 전에 실패 케이스부터 테스트" (brand 예시 프롬프트: 연동 전 테스트 항목 요청)

## 카드뉴스/릴스 주제 후보 (6개)
- "'결제 실패' 두 글자만 띄우면 고객은 떠나요" | P1, P6 | 연결: 두 강점 + 연동문서·AI 명령문(연동 전 테스트 항목 요청)
- "결제창을 닫은 고객, 실패일까요 취소일까요?" | P2, P4 | 연결: 개인·비사업자도 PG 연동(심사·계약 후 이용), 실패 처리는 내 서비스 몫
- "실패 화면 문구 3줄 공식: 무슨 일 / 할 일 1개 / 내 정보 그대로" | P1, P3 | 연결: D+1 심사(영업일 기준, 보완 시 연장 가능)
- "AI가 만든 결제 코드, 취소하고 돌아오면 '확인 중'에서 멈춰요" | P5 | 연결: 랜딩 예시 프롬프트(승인·취소·결과 확인), 연동 테스트 후 이용
- "카드사가 거절한 이유를 내가 알려줄 수 없는 이유" | P7 | 연결: 연동문서 확인(코드·문구는 PG별), 바이브페이 기능 언급 없이 두 강점만
- "출시 전 결제 실패 테스트 5개 체크리스트(닫기·거절·네트워크·재시도·중복)" | P2~P6 | 연결: 연동 전 테스트 항목 요청 프롬프트

## 주의 단서 (컴플라이언스)
- 바이브페이가 실패 알림·재시도·실패 화면을 제공한다고 쓰지 말 것(brand에 없음 -> 확인 불가)
- PG사명·에러 코드명 화면 노출 금지(출처 메모만). 숫자(한도, 재시도 횟수, 시간) 금지
- '사업자등록 없이' 강조 시 캡션에 "사업자등록·신고 의무는 판매 상황에 따라 별도 확인" + "(심사·계약 후 이용)"
- "누구나", "즉시/당일 승인", "100% 통과" 금지. 개인 식별 정보·닉네임·글쓴이 미기재(아래 출처는 URL만)

## 출처 (스니펫 확인, 2026-12-14)
- https://docs.tosspayments.com/sdk/error-codes (공식, 에러 코드, 스니펫)
- https://docs.tosspayments.com/guides/v2/payment-widget/integration (공식, failUrl, 스니펫)
- https://www.tosspayments.com/blog/articles/dev-7 (공식 블로그, 에러 테스트 헤더)
- https://techchat.tosspayments.com/m/1365153494259990538 (공식 커뮤니티, 에러 메시지 매핑 이슈)
- https://docs.stripe.com/declines/card , https://docs.stripe.com/declines/codes (공식, 거절 안내 원칙)
- https://baymard.com/learn/payment-ux , https://baymard.com/learn/checkout-flow-ux-optimization , https://baymard.com/research-articles/preserve-card-details-on-error (UX 리서치 기관, 티저만)
- https://worldpay.com/insights/articles/handling-retries-timeouts-and-edge-cases-without-breaking-checkout (결제사 인사이트)
- https://www.cashfree.com/blog/ecommerce-payment-failures/ (PG 블로그, 홍보성 가능)
- https://learn.aghanim.com/articles/2125083160-handle-pending-payments-and-asynchronous-payment-methods (결제 플랫폼 문서)
- https://support.peachpayments.com/support/solutions/articles/47001098669-troubleshooting-why-is-a-payment-stuck-in-a-pending-status- (결제 게이트웨이 문서)
- https://www.indiehackers.com/post/i-tested-payment-flows-on-120-websites-these-7-mistakes-kept-appearing-0954f2bc15 (Voice, 개인 글)
- https://getdevdone.com/blog/the-vibe-coding-tax-a-payment-integration-broken-by-ai-restored-by-engineering.html (Voice 성격, 외주사 블로그)
- https://github.com/tbafe26/onair/pull/88 (실무 구현 예시)
- /home/user/vibepay-cardnews/brand/vibepay.md (바이브페이 사실)
