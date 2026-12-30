# AI가 채운 예시 상품이 남아 있진 않나요: 심사 전 '실제 살 수 있는 상품' 점검

> 조사일(확인일) 2026-12-30. 축: PG심사(릴스). 법률 자문 아님.
> 출처 신뢰성: 이번 세션에서 원문 열람을 시도한 5곳(www.tosspayments.com, help.makeshop.co.kr, imweb.me, dev.to, www.ixc.co.kr)이 네트워크 허용 범위 밖이라 접속 불가였다. 아래 근거는 **전부 웹 검색 스니펫·검색 요약 기준**이며 원문 대조를 하지 못했다. 인용부호 안의 문구도 원문 그대로라고 보장할 수 없다. 영문 자료는 번역 요약이다.
> 겹침 방지: 11/11(심사 전 사이트 체크리스트), 12/02(신청 전날 밤), 12/05(샘플 사이트 교체), 12/26(판매 상품 설명)과 달리 "AI·템플릿이 남긴 흔적 찾기"에만 한정. 11/11·12/02는 research/에 파일이 없어 내용 대조는 하지 못했다.

## 핵심 요약 (3줄)
1. AI·노코드로 만든 사이트는 완성돼 보여도 Lorem ipsum, 임시 상품명, example.com, 가짜 후기 같은 흔적이 남을 수 있다(해외 개발 블로그·점검 도구 설명).
2. PG 업체 블로그는 품절·샘플 상품을 뺀 "지금 바로 구매할 수 있는 상품", 표시 금액과 결제 금액 일치, 이미지 누락·반복 점검을 안내한다. 흔적 자체가 반려 사유라는 공식 근거는 확인하지 못했다.
3. 콘텐츠는 "검색어로 찾기 -> 실제 상품·가격으로 바꾸기 -> 없는 후기·기능 지우기" 순서로, "반려된다"는 단정 없이 구성한다.

## 흔적 찾기 체크 (콘텐츠 소재)
| 흔적 | 찾는 검색어(예) | 처리 | 근거 수준 |
|---|---|---|---|
| 더미 문구 | lorem, ipsum, Your text here, TODO, 여기에 | 실제 문구로 | 점검 도구·블로그 |
| 임시 상품명 | Product 1, 상품 1, test, 테스트, sample, 샘플 | 실제 상품명 또는 삭제 | PG 블로그(샘플 상품 제외) / 검색어는 편집 제안 |
| 임시 가격 | 0원, 100원, 99,000 | 실제 판매가, 결제창 금액과 대조. 실제 가격이 99,000원이면 문제 아님 | 금액 일치는 PG 블로그 / 특정 숫자는 불확실 |
| 가짜 후기·평점·숫자 | 후기, ★, John Doe, 만족도 | 실제 근거 없으면 삭제(빈 칸이 낫다) | 해외 블로그 / 법 적용은 확인 필요 |
| 없는 기능 | 기능 소개 섹션 전체 읽기 | 지금 제공하는 것만 | 일반 원칙(직접 근거 약함) |
| 예시 회사명·연락처 | [Your Company], example.com, 010-0000, 123-45 | 실제 정보로 | 점검 도구 / 010·123은 편집 제안 |
| 품절·준비중 | 품절, 준비중, Coming soon, 오픈 예정 | 숨기거나 구매 가능 상품을 확보 | PG 블로그(품절 상품 제외) / '준비중'은 추정 |
| 링크·이미지 | href="#", 깨진·반복 이미지 | 눌러서 확인 | PG 블로그(이미지), 점검 도구(링크) |

## 페인포인트 TOP N
- [P1] 완성돼 보여서 AI가 넣은 더미 문구를 놓친다 | 빈도 중(추정) / 강도 상 | 검색 요약: 한 식당 사이트는 공개 4개월 뒤에도 메뉴 자리에 "cuisine description here"가 남아 있었다는 사례(개별 문서 귀속 미확인) | https://dev.to/riona_he_211b12cf8ae69e74/lorem-ipsum-shipped-to-production-finding-placeholder-text-your-ai-builder-left-behind-2k4j (귀속 추정)
- [P2] AI가 이름·직함까지 갖춘 가짜 후기와 "99% 만족" 같은 숫자를 지어낸다 | 빈도 중 / 강도 상 | 요약: 랜딩에서 지어낸 후기 6개를 발견했다는 개발자 글 | https://dev.to/0x41414141/the-illusion-of-the-one-day-build-why-i-deleted-half-my-ai-generated-landing-page-5dfp (귀속 추정), https://www.whyiq.ai/blog/vibe-coded-landing-page-not-converting
- [P3] 샘플·품절만 있고 지금 살 수 있는 상품이 없다 | 빈도 중 / 강도 상 | 요약: "품절/샘플 상품을 제외하고, 지금 바로 구매할 수 있는 상품이 최소 1개 이상" | https://www.tosspayments.com/blog/articles/53711
- [P4] 임의로 넣은 가격이 그대로 남는다 | 빈도 중 / 강도 상 | 요약: "심사 전에 임의로 상품 가격을 입력하셨다면 최종 판매 가격이 맞는지 확인" | https://www.tosspayments.com/blog/articles/53711
- [P5] 푸터·메타에 [Your Company], example.com, "My Website"가 남는다 | 빈도 중 / 강도 중 | https://github.com/holger1411/vibe2prod , https://dev.to/riona_he_211b12cf8ae69e74/lorem-ipsum-shipped-to-production-finding-placeholder-text-your-ai-builder-left-behind-2k4j
- [P6] 이미지가 비었거나 반복·깨짐 | 빈도 중 / 강도 중 | https://www.tosspayments.com/blog/articles/53711
- 목소리(Voice) 한계: Reddit·OKKY·GeekNews 등에서 "예시 상품 때문에 PG 심사 반려"를 겪었다는 원문은 찾지 못했다. P1·P2는 해외 블로그 요약이고, P3·P4·P6은 업체 안내다. 빈도·강도는 조사자 추정이다.

## 확인된 사실
("확인"은 검색 스니펫 수준)
- PG 업체 블로그는 품절·샘플 상품을 제외한 구매 가능 상품 1개 이상, 상품 금액과 결제 금액 일치, 이미지 누락·반복·깨짐 점검, 배송 안내·환불 정책 기재를 안내한다 | https://www.tosspayments.com/blog/articles/53711 | 2026-12-30
- 해외 점검 도구 설명에는 Lorem ipsum, "Your text here", TODO, "#" 링크, example.com, 임시 이미지, "John Doe" 후기가 점검 항목으로 있다 | https://github.com/holger1411/vibe2prod | 2026-12-30
- 해외 결제대행사 Paddle은 도메인 심사에서 상품 설명과 가격 정보를 쉽게 찾을 수 있는지 본다(참고용, 국내 PG 기준 아님) | https://www.paddle.com/help/start/account-verification/what-is-domain-approval | 2026-12-30
- 전자상거래법 제21조는 거짓·과장된 사실을 알리거나 기만적 방법으로 소비자를 유인하는 행위를 금지한다 | https://www.law.go.kr/법령/전자상거래등에서의소비자보호에관한법률 | 2026-12-30 (조문 원문 대조 필요)
- 생활법령정보 안내는 사업자에게 고용되거나 사이버몰이 후원하는 소비자가 거짓으로 유리한 이용후기를 쓰게 하는 것 등을 금지 행위 예로 든다 | https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=25&ccfNo=3&cciNo=3&cnpClsNo=4 | 2026-12-30 (원문 대조 필요)
- 바이브페이: 신청 시 운영 URL과 판매 상품 설명을 입력하고, 판매 상품·운영 방식·업종 확인 후 이용 가능 여부를 안내한다. 모든 서비스가 자동 승인되지는 않는다. 샘플 홈페이지 41종은 가상 브랜드 디자인 예시다. 심사는 접수 후 D+1일(영업일 기준), 보완 시 연장될 수 있다 | /home/user/vibepay-cardnews/brand/vibepay.md | 2026-12-30

## 불확실/상충 정보
- **바이브페이의 심사 기준·반려 사유(더미 문구, 임시 가격, 후기, 품절 상품 처리 포함): 확인 불가.** brand/vibepay.md에 없음. 콘텐츠에서 "바이브페이 심사에서 걸린다/통과한다" 금지.
- Lorem ipsum 등 흔적 자체가 PG 반려 사유라고 명시한 공식 자료는 찾지 못했다.
- "테스트 가격은 가장 흔한 반려 사유", "100원·99,999원은 판매 의사 없다고 판단" 같은 문구가 검색 요약에 있었으나 어느 문서의 문장인지 귀속 불가 -> 사용 금지.
- 0원 상품(무료 체험·무료 상품 포함)의 심사 처리: 근거 없음. 99,000원은 실제 판매가일 수 있으므로 숫자만으로 문제 삼지 말 것.
- '준비중' 상품이 심사에서 어떻게 보이는지: 직접 근거 없음.
- 가짜 후기의 법 적용(전자상거래법·표시광고법 중 어느 조항, 비사업자 적용, 제재 수준): **확인 필요**. 공정위 원문 미열람. 콘텐츠에는 "실제 근거 없는 후기·평점은 지우세요. 표시광고 관련 문제가 될 수 있어 확인이 필요해요" 수준만. "불법", "과태료", 금액·수치 금지.
- PG 블로그는 해당 업체 기준이며 작성일·현행 여부 미확인. PG·업종마다 다를 수 있다.

## 카드뉴스 주제 후보 (릴스 겸용)
| 제목 후보 | 해결 페인포인트 | 바이브페이 연결(과장 없이) |
|---|---|---|
| AI가 채운 'Product 1', 아직 있나요? | P1, P3 | 신청 시 판매 상품 설명 입력. D+1 심사(영업일 기준) |
| 심사 전 Ctrl+F 5번: lorem, test, example, 샘플, 준비중 | P1, P5 | 운영 URL 입력 전 점검 |
| AI가 써 준 후기, 진짜 손님 말인가요? | P2 | 연결 최소화. CTA에서 두 강점만 |
| 지금 당장 살 수 있는 상품이 하나라도 있나요? | P3, P4 | 판매 상품·운영 방식·업종 확인 후 이용 가능 여부 안내 |
| 화면 가격과 결제창 가격, 같은가요? | P4 | 개인도 PG 연동(심사·계약 후 이용) |
| 푸터의 [Your Company], 누구 회사예요? | P5 | 개인 유형 신청 가능(심사·계약 후 이용) |

## 릴스 구성 제안
1. 훅: "AI가 채운 예시 상품, 지우셨나요?"
2. 검색 1: lorem / Your text here
3. 검색 2: Product 1 / test / 샘플 + 임시 가격
4. 직접 읽기: 근거 없는 후기·평점, 없는 기능
5. 마지막 확인: 지금 살 수 있는 상품이 실제 URL에서 보이는지
6. 바이브페이 stat: "D+1 빠른 심사" / "개인도 온라인 결제 받기"
7. CTA

필수 단서: "PG·업종별 기준이 달라요. 공식 안내를 확인하세요." / "영업일 기준, 보완 필요 시 연장될 수 있어요" / "(심사·계약 후 이용)" / '사업자등록 없이' 강조 시 "사업자등록·신고 의무는 판매 상황에 따라 별도 확인". 샘플 41종을 언급하면 "가상 브랜드 디자인 예시"로만.

AI에게 시킬 프롬프트 예(편집 제안): "lorem, test, sample, example.com, Your, 준비중, 후기·평점 데이터를 전체 검색해 파일과 위치를 목록으로만 알려줘. 아직 고치지 마." 배포된 화면은 시드 데이터·DB에도 예시가 남을 수 있으므로 직접 눌러 확인(일반 원칙).

## 출처 (모두 2026-12-30 검색 스니펫 기준)
- 업체 블로그: https://www.tosspayments.com/blog/articles/53711
- 점검 도구·해외 블로그: https://github.com/holger1411/vibe2prod , https://dev.to/riona_he_211b12cf8ae69e74/lorem-ipsum-shipped-to-production-finding-placeholder-text-your-ai-builder-left-behind-2k4j , https://dev.to/0x41414141/the-illusion-of-the-one-day-build-why-i-deleted-half-my-ai-generated-landing-page-5dfp , https://www.whyiq.ai/blog/vibe-coded-landing-page-not-converting
- 해외 결제대행사: https://www.paddle.com/help/start/account-verification/what-is-domain-approval
- 공식: https://www.law.go.kr/법령/전자상거래등에서의소비자보호에관한법률 , https://easylaw.go.kr/CSP/CnpClsMain.laf?popMenu=ov&csmSeq=25&ccfNo=3&cciNo=3&cnpClsNo=4
