# AI가 짜준 결제 코드, 다른 AI에게 리뷰시키는 프롬프트 (목요일 바이브코딩 실전 축, 카드뉴스)
확인일: 2026-12-17 · 근거는 검색 스니펫 기준(docs.tosspayments.com, docs.anthropic.com은 이 환경에서 접속 불가, 직접 열람 못함) — 제작 전 공식 원문 재확인 권장
중복 회피: 12/10편(배포 전 보안: DB 행 권한·관리자 API·입력 검증·에러 노출·의존성)은 다시 다루지 않음. 11/26(키), 11/23(테스트/라이브 키), 12/03(로그인-결제 순서), 12/07(취소 코드)도 한 줄 참조만. 이번은 '리뷰 프롬프트의 구조와 결제 코드 전용 체크리스트'.

## 핵심 요약 (3줄)
1. AI가 만든 코드는 같은 AI가 리뷰하면 같은 맹점을 공유하기 쉬워서, 새 대화나 다른 모델로 교차 리뷰하는 편이 낫다는 실무 글이 많다(단, 효과를 정량 비교한 1차 연구는 못 찾음). 리뷰 AI도 틀릴 수 있으니 결제 시나리오 테스트와 사람 확인을 같이 한다.
2. 결제 코드 리뷰 체크리스트 6축: 금액 서버 검증 / 비밀키 노출 / 승인·결과 서버 재확인 / 중복 처리(멱등성) / 에러 처리 / 로그에 카드·토큰 남김. 각각 PG 공식 문서·OWASP에 근거가 있다.
3. 프롬프트는 역할 -> 맥락 -> 체크리스트 -> 출력 형식 -> "모르면 모른다고" 5단 구조. 출력은 "항목별 통과/실패/확인불가 + 근거 코드 줄 + 고치는 방법".

## 페인포인트 TOP 5
- [P1] AI가 만든 코드를 만든 AI에게 "괜찮아?"라고 물으면 표면 문제만 잡고 구조 문제를 놓침 | 중 | "It generated the code, so it has the same blind spots." | https://dev.to/solobillions/what-a-1000-code-review-actually-finds-in-lovable-and-claude-code-apps-3247 (스니펫 요약 기준, 2차)
- [P2] 금액·할인·플랜 변경 조합 같은 결제 로직 버그를 배포 후에야 발견 | 중 | 할인 코드 적용 후 플랜 변경 시 잘못된 기준 금액으로 재계산되어 6일간 0달러 구독 가능했다는 후기(요지) | https://www.producthunt.com/p/vibecoding/a-vibecoded-pricing-bug-let-people-subscribe-for-0-for-six-days-before-anyone-noticed
- [P3] AI가 만든 환불/결제 코드가 동시 요청(중복 처리)을 못 막음 | 중 | "two concurrent partials can both pass the check." (합계 확인 쿼리가 삽입과 같은 트랜잭션에 없음) | https://dev.to/guo_king/vibe-coding-vs-spec-coding-same-refund-feature-built-twice-62o
- [P4] 결제 로직은 AI 설명을 읽는 것만으로 이해가 안 되고, 웹훅 페이로드를 직접 보는 게 더 도움이 됨 | 하~중 | "Reading the webhook payloads myself, by hand, taught me more than any amount of 'explain this code' ever did." | https://www.producthunt.com/p/vibecoding/the-scariest-thing-i-vibe-coded-was-the-billing-logic-how-do-you-sleep-at-night
- [P5] 막연히 "보안 검토해줘"라고 하면 무엇을 봤는지 알 수 없는 답이 옴(체크리스트·출력 형식 부재) | 추정(원문 미확보, 구조 문제로 분류) | 인용 없음 | 없음 -> 불확실로 취급
- 참고: 한국어 커뮤니티(OKKY, 커리어리 등)의 직접 후기는 이번 검색에서 확보 못함. 카드 훅은 가정형 공감 톤 권장.

## 확인된 사실
### 결제 코드 점검 항목의 근거
- 리다이렉트로 오는 paymentKey·orderId·amount는 클라이언트 경유 값이므로 서버에 저장해 둔 주문 정보(amount, orderId 등)와 대조한 뒤 승인 API를 호출하는 흐름 | https://www.tosspayments.com/blog/articles/54253 (토스페이먼츠 공식 블로그, 스니펫) | 2026-12-17
- 승인 응답의 totalAmount를 서버에 저장한 주문 금액과 비교하는 것이 권장됨 | https://www.tosspayments.com/blog/articles/54519 (공식 블로그, 스니펫; 구체 문구는 공식 개발자 문서 재확인 필요) | 2026-12-17
- 시크릿 키는 서버용이며 클라이언트에 노출되면 안 됨. 코어 API는 시크릿 키+콜론을 Base64 인코딩한 Basic 인증 | https://www.tosspayments.com/blog/articles/54511 (공식 블로그, 스니펫) | 2026-12-17
- 멱등키(Idempotency-Key) 헤더: 같은 키의 요청은 반복해도 같은 응답, 최대 300자 고유 랜덤 값, 15일 유효 | https://docs.tosspayments.com/en/api-guide (공식, 스니펫으로만 확인; 수치는 카드에 쓰기 전 원문 확인) | 2026-12-17
- Stripe 웹훅: Stripe-Signature 헤더로 서명 검증, 이미 처리한 이벤트면 건너뛰고 200 응답 | https://docs.stripe.com/events/manage-webhook-endpoints (공식, 스니펫) | 2026-12-17
- 서명 검증에는 파싱 전 원본(raw) 본문이 필요하다는 설명(커뮤니티 글) | https://dev.to/whoffagents/stripe-webhook-security-signature-verification-idempotency-and-local-testing-1lk3 (2차) | 2026-12-17
- 로그: OWASP ASVS 7.1.1은 자격 증명·결제 정보를 로그에 남기지 않도록 요구, 세션 토큰은 해시 형태로만. Logging Cheat Sheet는 결제 카드 소지자 데이터 접근을 '기록할 이벤트'로 분류(데이터 자체를 기록하라는 뜻 아님) | https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html , https://github.com/OWASP/ASVS/blob/master/4.0/en/0x15-V7-Error-Logging.md (스니펫) | 2026-12-17
- 에러: 상세 에러(스택 트레이스)는 사용자에게 노출하지 않고 서버 로그에만(12/10편과 같은 근거이므로 카드에선 한 줄만) | https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/ | 2026-12-17

### 리뷰 프롬프트 구조의 근거
- 역할 지정: 시스템 프롬프트에서 역할을 주면 행동·어조가 집중되며 한 문장이어도 차이가 있음(Anthropic 문서 스니펫) | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags | 2026-12-17
- 구조화(XML 태그 등): 지시·맥락·예시·입력이 섞인 프롬프트에서 모델이 혼동 없이 구분하도록 도움. 특정 '정답 태그'는 없고 내용에 맞게 이름 붙이면 됨 | 위와 동일 URL | 2026-12-17
- LLM은 보안 코드 리뷰에 쓸 수 있으나 모델별 편차가 있고, 연구들은 AI 도구 과의존을 경고(2024 보안 코드 리뷰 연구, 2026 Springer 연구 요약) | https://arxiv.org/pdf/2401.16310 , https://link.springer.com/article/10.1007/s10664-026-10812-8 (스니펫) | 2026-12-17
- OWASP LLM Top 10에는 '과의존(Overreliance)' 위험이 있음. 코드 생성 전용 체크리스트는 아님(Sonar/Veracode는 벤더 해설) | https://owasp.org/www-project-top-10-for-large-language-model-applications/ (검색 결과 기준; 2025/2026 판 번호는 미확인) | 2026-12-17

### 바이브페이 (brand/vibepay.md 범위만)
- 접수 후 D+1일(영업일 기준) 심사, 보완 시 연장될 수 있음
- 사업자등록 없는 개인도 '개인' 유형으로 신청 가능, 개인·비사업자도 PG 연동으로 고객에게 온라인 결제 가능(심사·계약 후 이용). 모든 서비스가 자동 승인되는 것은 아님
- 심사 완료 시 이메일로 연동문서 발송. 제작 환경·결제 방식 선택 -> AI 명령문(프롬프트) 생성, 공식 연동문서와 함께 AI에게 전달. 제작 도구가 외부 API·서버 기능을 지원해야 함
- 랜딩 예시 프롬프트(원문): "승인·취소·결과 확인과 중복 결제 방지를 설계해줘. 실제 연동 전에 테스트할 항목도 알려줘."
- 바이브페이에 코드 리뷰·보안 점검·교차 검증 기능은 없음 -> 언급 금지

## 제안: 리뷰 프롬프트 뼈대 (일반 프롬프트 예시, 바이브페이 기능 아님)
1. 역할: "너는 결제 연동 코드만 보는 보안 리뷰어야. 이 코드를 만든 사람이 아니라 처음 보는 사람이야."
2. 맥락: 사용 PG(또는 결제 방식), 프레임워크, 일반결제/정기결제 여부, 서버 코드 위치. 연동문서 해당 부분을 함께 붙임(문서 기준으로 비교하게 함)
3. 체크리스트: 금액을 서버에 저장된 주문 값과 비교하는가 / 시크릿 키가 브라우저 코드·공개 저장소에 있는가 / 승인·결과를 서버에서 다시 확인하는가(리다이렉트 값만 믿지 않는가) / 같은 주문·웹훅이 두 번 와도 한 번만 처리되는가(멱등키·주문 상태) / 실패·타임아웃 시 처리와 사용자 메시지 / 로그에 카드번호·키·토큰이 남는가
4. 출력 형식: 표로 "항목 | 통과/실패/확인불가 | 근거(파일·줄) | 고치는 방법", 심각도 순, 마지막에 "배포 전 직접 테스트할 시나리오 3개"
5. 모르면: "코드에서 확인되지 않거나 문서에 없으면 추측하지 말고 '확인불가'로 쓰고, 무엇을 더 보여주면 되는지 말해줘."
- 운영 팁(일반 조언): 새 대화 또는 다른 모델 사용, 코드 수정 대신 먼저 '진단만' 요청, 리뷰 결과는 테스트로 재현(금액 변조·같은 요청 2번·웹훅 재전송)

## 불확실/상충 정보
- "다른 AI로 교차 리뷰하면 더 잘 잡는다"를 직접 비교한 1차 연구는 못 찾음. 근거는 실무 글(2차) 수준 -> "맹점을 공유할 수 있어요" 정도로 완곡하게. 효과 수치 금지
- "모르면 모른다고" 지시가 환각을 줄인다는 Anthropic 'Reduce hallucinations' 페이지는 접속 불가로 미확인. 카드에서는 '권장 습관'으로 쓰고 문서 인용은 피함
- 토스페이먼츠 웹훅 중복 처리·재전송 정책의 공식 가이드는 못 찾음. Stripe 재시도 기간도 글마다 72시간/3일로 표기 -> 수치 금지, "중복 수신 가능"만
- 멱등키 15일·300자 수치는 스니펫 기준
- OWASP LLM Top 10 최신판(2026판 주장)은 날짜 미검증. 카드에 판 번호 쓰지 말 것
- 사례 글(Product Hunt, dev.to)은 개인 주장·2차 요약. 인용은 의역·익명으로, 특정 서비스·작성자 식별 금지
- 한국 PG별(포트원, 나이스 등) 문서는 미조사 -> '사용 중인 PG 문서를 함께 붙여라'로 일반화

## 카드뉴스 주제 후보 (6개)
- "AI가 짠 결제 코드, 다른 AI에게 한 번 더 보여주세요" | P1 같은 AI 자가 리뷰의 맹점 | 마지막 장에 연동문서+AI 명령문 제공(심사 후 이메일 발송), D+1 심사(영업일 기준)
- "결제 코드 리뷰 프롬프트, 이 5칸만 채우세요 (역할·맥락·체크리스트·출력·모른다고)" | P5 막연한 요청 | 개인·비사업자도 PG 연동(심사·계약 후 이용)
- "리뷰 AI에게 시킬 결제 체크 6가지" | P2·P3 금액·중복·로그 | 랜딩 예시 프롬프트(중복 결제 방지, 테스트 항목) 연결
- "'통과' 말고 '확인불가'도 말하게 하세요" | 리뷰 AI의 과신 | D+1 심사(영업일 기준, 보완 시 연장 가능)
- "리뷰 결과는 테스트로 확인: 금액 바꿔 보내기·같은 요청 두 번" | P3·P4 | 연동 전 테스트 항목을 묻는 습관(랜딩 예시 프롬프트)
- "복붙용: 결제 코드 교차 리뷰 프롬프트 템플릿" | 저장·공유형 | 개인도 온라인 결제 받기(심사·계약 후 이용) + 연동문서와 함께 AI에게 전달

## 주의 단서 (컴플라이언스)
- "AI 리뷰만 통과하면 안전", "해킹 방지 보장" 금지. 사람 확인·테스트 병행 톤. 겁주기 말고 "순서대로 점검"
- PG·서비스명(토스페이먼츠, Stripe, OWASP 등)은 화면·캡션 금지 권장(출처 메모만), 일반명 사용
- 통계·사고 사례 수치(6일, $0 등) 카드 사용 금지(2차, 미검증)
- '사업자등록 없이' 강조 시 캡션에 "사업자등록·신고 의무는 판매 상황에 따라 별도 확인"

## 출처 (검색 스니펫 기준, 2026-12-17)
- https://www.tosspayments.com/blog/articles/54253 · /54519 · /54511
- https://docs.tosspayments.com/en/api-guide
- https://docs.stripe.com/events/manage-webhook-endpoints
- https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
- https://github.com/OWASP/ASVS/blob/master/4.0/en/0x15-V7-Error-Logging.md
- https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/
- https://owasp.org/www-project-top-10-for-large-language-model-applications/
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags
- https://arxiv.org/pdf/2401.16310 · https://link.springer.com/article/10.1007/s10664-026-10812-8
- Voice: https://www.producthunt.com/p/vibecoding/the-scariest-thing-i-vibe-coded-was-the-billing-logic-how-do-you-sleep-at-night · https://www.producthunt.com/p/vibecoding/a-vibecoded-pricing-bug-let-people-subscribe-for-0-for-six-days-before-anyone-noticed · https://dev.to/guo_king/vibe-coding-vs-spec-coding-same-refund-feature-built-twice-62o · https://dev.to/solobillions/what-a-1000-code-review-actually-finds-in-lovable-and-claude-code-apps-3247
- 내부: /home/user/vibepay-cardnews/brand/vibepay.md, research/2026-12-10-predeploy-security.md
