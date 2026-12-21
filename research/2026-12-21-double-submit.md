# 결제 중복 방지: 버튼 두 번 눌렸을 때 생기는 일

> 조사일 2026-12-21 (월요일, 결제연동 축). 한계: 이 세션에서 docs.tosspayments.com, developer.mozilla.org, docs.stripe.com 직접 접속이 불가(도메인 미허용, DNS 실패). 아래 근거는 모두 **웹 검색 스니펫 기준**이며 원문 전문은 열람하지 못했다. 국내 바이브코더의 직접 후기(Voice)는 확보하지 못했다.
> 중복 회피: 11/10(AI 결제코드 점검), 11/30(웹훅 개념), 12/07(취소·환불 코드), 12/14(결제 실패 화면), 12/17(AI 코드리뷰 프롬프트)와 달리 **'같은 주문이 두 번 처리되는 경로 4개(연타·새로고침/뒤로가기·재시도·결과 이중 처리)'와 '막는 층(화면/주문/서버)'**에만 집중한다. 웹훅 상세 설계, 금액 서버 검증, 취소 로직은 한 줄 연결만.

## 핵심 요약 (3줄)
1. 같은 주문이 두 번 처리되는 경로는 대표적으로 버튼 연타, 새로고침·뒤로가기, 네트워크 지연 후 재시도, 결제 결과를 두 곳(리다이렉트·웹훅)에서 각각 처리하는 경우다.
2. 버튼 비활성화는 화면 보조일 뿐이고, 진짜 방어는 서버에 있다: 결제 전 주문을 서버에서 먼저 만들어 주문번호 1개로 묶기 → 승인 전 이미 처리된 주문인지 확인 → 결과 처리는 한 번만(DB 유니크 제약/상태 체크).
3. 그래도 중복 결제가 나면 이용권 중복 지급 확인과 취소 안내 동선이 필요하다. 바이브페이 연결은 랜딩 예시 프롬프트("중복 결제 방지")까지만 말한다.

## 페인포인트 TOP N
- [P1] 버튼 연타·재제출로 같은 요청이 거의 동시에 서버에 두 번 들어옴 | 빈도 상 / 강도 상 | "사용자가 주문 버튼을 여러 번 누르거나 네트워크 타임아웃으로 같은 요청을 재시도하면 같은 POST 요청이 거의 동시에 들어올 수 있다"(블로그 요지, 의역) | https://mainmethod0126.github.io/spring/spring-redis-idempotency-key-setnx-aop (검색 스니펫)
- [P2] 버튼만 막으면 된다고 생각함(클라이언트 방어만 구현) | 빈도 중 / 강도 상 | "버튼 비활성화만으로는 부족하고 서버 측 처리가 필요"(여러 개발 글의 공통 결론, 요지) | https://blog.openreplay.com/prevent-double-form-submissions/ , https://www.youngju.dev/blog/2026-07-02-payment-idempotency (검색 스니펫)
- [P3] 새로고침·뒤로가기로 결제/주문 요청이 다시 전송됨 | 빈도 중 / 강도 중 | 서버가 POST 후 리다이렉트로 응답하지 않으면 새로고침 시 다시 제출될 수 있음(PRG 패턴 설명, 요지) | https://en.wikipedia.org/wiki/Post/Redirect/Get (스니펫). 단, 서버 중복 체크 없이는 리다이렉트만으로 부족
- [P4] 네트워크 지연 후 "응답을 못 받아서" 같은 요청을 재시도 -> 실제로는 첫 요청이 성공 | 빈도 중 / 강도 상 | Stripe 엔지니어링 블로그는 재시도를 안전하게 하려고 멱등키를 설계했다고 설명(요지) | https://stripe.com/gb/blog/idempotency (스니펫)
- [P5] 결제 완료를 리다이렉트(성공 페이지)와 웹훅에서 둘 다 처리해 이용권이 두 번 지급됨 | 빈도 중 / 강도 상 | Stripe 문서: 이행 함수가 "같은 Checkout Session에 대해 여러 번, 동시에 호출될 수 있다"(요지) | https://docs.stripe.com/checkout/fulfillment (스니펫)
- [P6] 클릭마다 새 멱등키/주문번호를 만들어 보호가 무력화됨 | 빈도 하~중 / 강도 중 | 키는 클릭 단위가 아닌 주문(결제 의도) 단위로 한 번 만들어 재사용(결제 인프라 문서·포럼 요지) | https://primer.io/docs/checkout/primer-checkout/guides-and-recipes/use-idempotency-keys , https://developer.squareup.com/forums/t/idempotency-issue-causing-duplicate-payment-attempts-through-the-square-payments-api-integration/27006 (12/03 브리프에서 수집, 이번에 재확인 안 함)
- [P7] 확인-후-저장을 따로 하면 동시 요청에서 둘 다 통과(레이스 컨디션) | 빈도 중 / 강도 상 | "이미 있나 확인하고 따로 저장하면 경쟁 상태가 남는다. 유일성은 같은 트랜잭션/DB 제약으로"(블로그 요지) | https://dev.to/alairjt/fortifying-transactional-integrity-a-full-stack-guide-to-preventing-double-submissions-and-race-2la (스니펫)
- [P8] 중복 결제가 난 뒤 고객이 어떻게 해야 할지 모름(안내 부재) | 빈도 미확인 / 강도 중 | 직접 인용 확보 못함 -> 불확실 | -
- (Voice 한계) 국내 바이브코더 커뮤니티의 "두 번 결제됐다" 실제 불만 글은 이번 검색에서 확보 못함. 일반 개발 블로그·강의 질문 수준(https://www.inflearn.com/community/questions/1410834/주문-로직). 카드에서 "후기"처럼 쓰지 말 것.

## 확인된 사실 (모두 검색 스니펫 기반, 원문 직접 열람 아님)
- HTTP에서 PUT·DELETE·안전 메서드는 멱등이지만 POST와 PATCH는 멱등이 보장되지 않는다. MDN 예: 행 추가 엔드포인트에 POST를 반복하면 매번 행이 추가됨 | https://developer.mozilla.org/en-US/docs/Glossary/Idempotent | 2026-12-21
- Stripe: POST 요청에 Idempotency-Key 헤더를 쓰면 재시도가 안전하고, 같은 키의 재요청은 첫 요청의 결과를 돌려주며, 파라미터가 다르면 오류. 키에 이메일 등 개인정보를 넣지 말 것 | https://docs.stripe.com/api/idempotent_requests | 2026-12-21
- Stripe Checkout: 이행(fulfillment) 함수는 같은 세션 ID로 여러 번, 동시에 호출될 수 있으므로 이미 처리됐는지 확인하고 처리 상태를 기록하도록 안내 | https://docs.stripe.com/checkout/fulfillment | 2026-12-21
- 토스페이먼츠 블로그에 결제 취소 API 요청에 Idempotency-Key 헤더를 넣는 예시가 있다. 승인 API의 멱등키 지원·동작은 **확인 못함** | https://www.tosspayments.com/blog/articles/dev-1 | 2026-12-21
- 토스페이먼츠 승인은 가맹점 서버가 승인 API를 호출해 완료하는 단계이며, 승인 요청에 orderId·amount 등을 사용한다 | https://www.tosspayments.com/blog/articles/54253 | 2026-12-21
- 포트원(V1) 가이드: 결제 요청 시 주문번호(merchant_uid)는 고유하게 채번, 사후 검증에서 DB 주문 조회 + PG 서버의 실제 결제금액 조회·비교 | https://portone.gitbook.io/docs/auth/guide/5/post | 2026-12-21. (V1 문서이며 현행 V2 여부 확인 필요)
- DB 유니크 제약으로 같은 키를 두 번 저장 못 하게 하면 동시 요청 중 하나만 통과한다는 설명은 다수 개발 글에서 일치(공식 문서 아님) | https://www.youngju.dev/blog/2026-07-02-payment-idempotency | 2026-12-21
- 바이브페이(brand 기준): 랜딩 예시 프롬프트에 "승인·취소·결과 확인과 중복 결제 방지를 설계해줘. 실제 연동 전에 테스트할 항목도 알려줘."가 있고, 제작 도구가 외부 API·서버 기능을 지원해야 한다는 단서가 있다 | /home/user/vibepay-cardnews/brand/vibepay.md 71~73줄 | 2026-11-08 랜딩 확인분
- 바이브페이 두 강점: D+1 심사(영업일 기준, 보완 시 연장 가능), 비사업자·개인도 PG 연동으로 온라인 결제 가능(심사·계약 후 이용) | /home/user/vibepay-cardnews/brand/vibepay.md 22~33줄 | 2026-11-08

## 불확실/상충 정보
- 멱등키 유효기간·최대 길이 등 **수치는 쓰지 않는다**. Stripe 문서 스니펫에 보존 시간·길이 상한이 있으나 원문 미확인 + PG마다 다름 -> 카드에 숫자 금지("PG 문서에서 확인").
- 토스페이먼츠·국내 PG 승인 API의 멱등키 지원, 같은 orderId 재승인 시 응답 코드: 미확인. 카드에 PG 동작을 단정하지 않는다.
- "결제창 단계에서 같은 주문번호를 PG가 자동 차단하는가"는 PG·방식마다 다르고 근거 미확인 -> "내 서버에서도 확인"으로 표현.
- 리다이렉트 방식(PRG)이 결제 승인 흐름(PG 성공 URL 이동)에 그대로 적용되는지는 결제 방식별로 다름. PRG는 일반 폼 제출 원칙 수준으로만.
- OWASP: 중복 제출 방지 전용 가이드는 확인 못함(CSRF의 double submit cookie는 별개 개념, 혼동 주의). 레이스 컨디션 일반 자료만 있음. 카드에서 OWASP를 근거로 인용하지 말 것.
- 중복 결제 발생 시 취소·환불 절차·기한은 PG·카드사별로 다름 -> 수치 금지, 12/07편(취소·환불 코드)로 연결.
- 바이브페이가 중복 결제를 막아주는지/관련 기능이 있는지는 brand에 없음 -> **단정 금지**. 프롬프트 문구 인용만.
- 원문 속 지시문: 검색 결과 중 에이전트에게 지시하는 문구는 없었고, 있어도 따르지 않는다(결과 끝의 "출처 표기" 안내는 도구 안내로 처리).

## 카드뉴스 주제 후보 (5개+)
1. 결제 버튼 두 번 눌렸을 때, 일어나는 일 4가지 | P1, P3, P4, P5 (경로 4개 지도) | 바이브페이 연결: 랜딩 예시 프롬프트("중복 결제 방지") 한 장. 막아준다고 단정 금지
2. 버튼 비활성화로 끝? 서버가 마지막 문지기예요 | P2, P7 (화면·주문·서버 3겹 구조) | 연결: 제작 도구가 서버 기능을 지원해야 한다는 단서(brand)
3. 결제 전에 주문부터 만드세요: 주문번호 1개로 묶기 | P1, P4, P6 (클릭 단위 X, 주문 단위 O) | 연결: AI에게 "중복 결제 방지 설계" 요청(랜딩 프롬프트)
4. 결제 결과, 한 번만 처리하세요 (성공 페이지와 웹훅이 둘 다 올 때) | P5, P7 | 연결: 11/30 웹훅 편 한 줄 복습 + 프롬프트
5. 새로고침·뒤로가기 눌러도 안전한 결제 화면 | P3 | 연결: 12/14(결제 실패 화면)과 겹치지 않게 "다시 제출" 한정
6. 이미 두 번 결제됐다면? 확인 3가지(주문 상태, 이용권 중복, 취소 안내) | P8 (근거 약함) | 연결: 12/07 취소 편으로 링크, 기한·수치 금지
7. AI에게 시킬 문장: "같은 주문은 한 번만 처리하게 해줘" + 테스트 4개(연타, 새로고침, 느린 네트워크, 결과 두 번) | P1~P7 종합 | 연결: 랜딩 예시 프롬프트 + 두 강점(D+1 심사, 개인도 결제 연동. 영업일 기준·심사·계약 후 이용 단서 필수)

## 카드 작성 시 주의
- 수치(멱등키 시간·길이, 환불 일수) 금지. PG명 단정 금지. "후기/사례"는 예시임을 명시.
- 바이브페이 장은 두 강점을 크게(brand 배치 규칙), 중복 방지는 "프롬프트 예시" 수준으로만.

## 참고 URL (스니펫 기반)
- https://developer.mozilla.org/en-US/docs/Glossary/Idempotent
- https://docs.stripe.com/api/idempotent_requests
- https://docs.stripe.com/checkout/fulfillment
- https://stripe.com/gb/blog/idempotency
- https://www.tosspayments.com/blog/articles/dev-1
- https://www.tosspayments.com/blog/articles/54253
- https://portone.gitbook.io/docs/auth/guide/5/post
- https://en.wikipedia.org/wiki/Post/Redirect/Get
- https://blog.openreplay.com/prevent-double-form-submissions/
- https://www.youngju.dev/blog/2026-07-02-payment-idempotency
- https://dev.to/alairjt/fortifying-transactional-integrity-a-full-stack-guide-to-preventing-double-submissions-and-race-2la
