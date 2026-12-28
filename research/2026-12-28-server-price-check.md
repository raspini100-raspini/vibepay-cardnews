# 상품 가격표는 서버에 두기: 화면 금액을 믿지 않고 결제 금액 대조하는 법

- 용도: 2026-12-28(월) 결제연동 축 릴스
- 확인일: 2026-12-28
- 근거 수준: **전부 검색 스니펫(검색 도구의 발췌·요약) 기준, 원문 페이지 미열람.** docs.tosspayments.com, cheatsheetseries.owasp.org 직접 접속은 세션 네트워크 허용 목록 밖이라 실패했고, 이후 직접 접속을 더 시도하지 않음. 따옴표 인용은 게시 전 원문 대조 필요.
- 범위: '금액의 출처와 대조'만 다룸. 가격 블록 표시(12/16), AI 코드 리뷰 프롬프트(12/17), 중복 결제 방지(12/21)는 제외.

## 핵심 요약 (3줄)
- 브라우저의 금액은 사용자가 바꿀 수 있으므로, 화면은 '무엇을 몇 개'(상품 ID·수량)만 보내고 금액은 서버 가격표로 계산한다.
- 결제 요청 전에 서버가 주문번호와 최종 금액을 저장하고, 결제 결과를 확정하기 전에 그 금액과 실제 결제 금액을 대조한다.
- 다르면 주문을 완료 처리하지 않는다. 대조 시점(승인 전 / 결제 후 조회)은 PG 연동 방식마다 달라 문서 확인이 필요하다.

## 페인포인트 TOP N
빈도·강도는 검색 결과로 본 정성 평가이며 통계가 아니다. 실사용자의 피해 후기는 거의 찾지 못했다.

- [P1] AI가 만든 결제 화면이 브라우저의 금액을 그대로 서버·결제창에 넘긴다 | 중/상 | "Your Checkout Trusts the Price the Browser Sends It"(글 제목, 보안 점검 업체 블로그) | https://vibeaudits.com/blog/client-side-price-tampering-vibe-coded-checkout
- [P2] 결제 버튼은 되는데 서버 검증이 빠져 있다 | 중/상 | "결제 버튼은 만들었지만 서버 검증과 웹훅 처리가 빠진 상태"(블로그, 스니펫. 아래 URL의 문장인지 대조 필요) | https://monstereae.com/entry/%EB%B0%94%EC%9D%B4%EB%B8%8C%EC%BD%94%EB%94%A9-%EA%B2%B0%EC%A0%9C%EC%8B%9C%EC%8A%A4%ED%85%9C-ai%EA%B0%80-%EB%A7%8C%EB%93%A0-%EC%BD%94%EB%93%9C%EC%97%90%EC%84%9C-%EA%B2%B0%EC%A0%9C%EA%B0%80-%EB%A7%89/
- [P3] 주문번호·금액을 언제 DB에 저장하고 무엇과 비교할지 모른다 | 중/중 | "결제 완료 시점에 ... db에 저장된 결제 금액과 실제 결제된 금액이 일치하는지 판단"(답변 취지) | https://okky.kr/questions/1476564
- [P4] 테스트에서 정상 결제만 해 보고, 금액을 바꿔 보내는 경우는 확인하지 않는다 | 하/중 | 인용 없음(점검 글의 권고에서 추론) | https://dev.to/greystatedevelopment/i-ran-a-pre-launch-audit-on-a-deliberately-broken-vibe-coded-app-here-are-10-findings-and-the-4nbh
- [P5] 가격 외에 수량·할인·배송비도 조작 대상이라는 것을 놓친다 | 하/중 | "Quantity tampering can produce negative totals"(OWASP 요지) | https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/10-Business_Logic_Testing/10-Test-Payment-Functionality

## 확인된 사실
모두 확인일 2026-12-28, 스니펫 기반.

### OWASP
- 가격 관련 정보는 모두 서버에서 처리하고, 클라이언트 요청에는 상품 식별자와 수량만 담는 것을 권고. HTML 폼 수정이나 POST 요청 가로채기로 가격이 바뀔 수 있음. | https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/10-Business_Logic_Testing/10-Test-Payment-Functionality
- 주문 생성 전에 상품 ID·가격·할인을 백엔드에서 검증하고 신뢰할 수 있는 데이터로 합계를 다시 계산. "Recalculate totals server-side using trusted data before order creation." | https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Payment_Gateway_Integration_Cheat_Sheet.html
- 주문 처리(상품 제공) 전에 PG API로 서버에서 결제 상태를 확인하고 금액·통화·주문번호를 대조. 리다이렉트 파라미터는 신뢰하지 않음. | 위와 같은 URL

### 토스페이먼츠
- 결제 요청 전에 orderId와 amount를 서버에 임시 저장. "결제를 요청하기 전에 orderId와 amount를 서버에 임시로 저장하세요." 쿠폰·적립금 적용 시 최종 금액을 저장. | https://docs.tosspayments.com/guides/v2/payment-widget/integration
- 성공 URL의 amount가 요청 금액과 같은지 확인. "클라이언트에서 결제 금액을 조작하는 행위를 방지할 수 있습니다." | https://docs.tosspayments.com/guides/v2/payment-widget/integration
- 흐름은 요청, 인증, 승인 단계로 나뉨. | https://docs.tosspayments.com/guides/v2/get-started/payment-flow

### 포트원
- 서버가 결제 조회 API로 상태를 확인한 뒤 완료 처리하고, 예시는 DB 주문 금액과 `payment.amount.total`을 비교해 불일치를 위변조 의심으로 분기. | https://developers.portone.io/opi/ko/integration/start/v2/checkout?v=v2 (스니펫 요약, 정확한 페이지·필드명 대조 필요)

### Stripe (해외 PG의 같은 원칙)
- 금액은 클라이언트가 아니라 서버(신뢰 환경)에서 정함. | https://docs.stripe.com/payments/accept-a-payment-deferred?platform=android&type=payment
- 서버에서 금액을 다시 계산하고 클라이언트가 보낸 가격·합계를 믿지 않음. | https://docs.stripe.com/payments/advanced/dynamically-update-amounts

## 릴스에 쓸 일반 흐름 (위 근거를 정리한 것, 특정 PG의 코드가 아님)
1. 서버에 상품 가격표를 둔다. 예: `basic = 9900` (예시 금액)
2. 화면은 `상품 ID + 수량`만 보낸다. 서버는 없는 상품, 0 이하·정수가 아닌 수량을 거절한다(수량 검증 조건은 일반 원칙에서 덧붙인 것).
3. 서버가 금액을 계산해 `주문번호 + 금액`을 저장한 뒤 결제를 요청한다.
4. 결제 결과가 오면 서버가 저장 금액과 결제 금액(및 주문번호)을 대조한다.
5. 다르면 승인·완료 처리를 하지 않는다. 이미 결제가 성립한 방식이라면 취소·확인 절차를 문서대로 설계한다.

직접 점검: 테스트 환경의 내 서비스에서만, 개발자 도구로 요청 금액을 바꿔 보내 서버가 거절하는지 확인한다.

## 불확실/상충 정보
- **대조 시점 차이:** 토스 흐름은 승인 API 호출 전에 대조할 수 있고, 포트원 예시는 결제 후 조회로 대조한다. "승인 전에 막는다"를 모든 PG에 일반화하지 말 것. 콘텐츠 표현은 "주문 완료 처리 전에 대조"가 안전.
- 토스 스니펫의 비교 대상은 `setAmount()`에 넣은 값이다. 서버 저장 금액과의 비교로 안내하는 것은 '서버에 임시 저장' 문구와 합친 해석이므로 원문 확인 필요.
- 토스 v1 가이드의 "10분 이내 승인" 조건은 이번 주제와 무관하고 버전 확인이 안 되어 사용하지 않음.
- Stripe의 호스팅 결제처럼 서버에 등록한 가격 ID를 쓰는 방식 등 연동 형태에 따라 구현이 다르다.
- 금액 변조 피해의 빈도·규모 자료 없음. "많이 당한다"류 표현 금지.
- 사용자 목소리 부족: Reddit은 검색 도구에서 접근 불가. 위 인용은 블로그·점검 업체·OKKY 게시글 위주이며, 점검 업체 글은 홍보 목적이 있을 수 있음.
- 바이브페이의 연동 방식(승인 API 유무, 금액 검증 제공 여부)은 `brand/vibepay.md`에 없음. 언급·암시 금지.

## 카드뉴스 주제 후보 (이번 릴스 후보 포함)
연결고리 공통 단서: 금액 대조는 **내 서비스가 만들 부분**이다. 바이브페이가 대신 해 준다고 쓰지 않는다.

| 제목 후보 | 해결하는 페인포인트 | 바이브페이 연결고리 |
|---|---|---|
| 결제 금액, 화면이 정하게 두지 마세요 (릴스 추천) | P1, P2 | 랜딩 예시 프롬프트 "승인·취소·결과 확인과 중복 결제 방지를 설계해줘"를 출발점으로, '서버에서 금액 대조'는 내가 덧붙일 요청 |
| 가격표는 서버에, 화면에는 상품 번호만 | P1 | 제작 환경·결제 방식을 고르면 AI 명령문 생성, 공식 연동문서와 함께 AI에게 전달. 제작 도구가 서버 기능·외부 API 연결을 지원해야 함 |
| 주문번호와 금액, 결제창 열기 전에 저장 | P3 | 심사 완료 시 이메일로 연동문서 발송, 문서를 보며 내 서비스의 주문 저장을 설계 |
| 내 결제 화면에 100원을 넣어 봤다면 (테스트 환경 점검) | P4 | 랜딩 예시 프롬프트의 "실제 연동 전에 테스트할 항목도 알려줘" |
| 수량 -1, 쿠폰 두 번: 금액은 서버가 다시 계산 | P5 | 판매 상품에 맞는 규칙은 내 서비스가 만들 부분 |
| AI에게 결제 맡길 때 한 줄: "금액은 서버 가격표에서만" | P1, P2 | AI 명령문에 덧붙이는 사용자 작성 요청 예시(바이브페이 제공 문구가 아님을 구분). 12/17 편과 겹치지 않게 금액 한 가지만 |

### 강점 장면 표기 (brand/vibepay.md)
- "D+1 빠른 심사": 접수 후 D+1일(영업일 기준), 보완 필요 시 연장될 수 있어요.
- "개인·비사업자도 PG 연동으로 고객에게 온라인 결제를 받을 수 있어요 (심사·계약 후 이용)". 이 표현을 강조하면 캡션에 "사업자등록·신고 의무는 판매 상황에 따라 별도 확인".
