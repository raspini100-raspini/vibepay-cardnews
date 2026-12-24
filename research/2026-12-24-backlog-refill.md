# 백로그 보충 리서치 (신규 주제 12개)

확인일: 2026-12-24. 아래 근거는 대부분 검색 결과 스니펫·요약이며 원문 전체를 확인하지 않았습니다. 게시 편 제작 때 원문 재확인이 필요합니다.

## 핵심 요약 (3줄)
- 결제 후 권한 미반영, DB 접근 권한 허점, AI 수정으로 인한 결제 파손은 영문 블로그·커뮤니티에서 근거가 확인됩니다.
- 업종 제한·예시 상품·정기결제 실패는 PG사 블로그 근거가 있고, 사업자등록 절차는 국세청 자료가 있습니다.
- 수기결제·판매 상품 설명 편은 사용자 목소리 근거가 약해 `brand/vibepay.md`를 주 근거로 삼습니다.

## 주제별 근거 (강도는 근거의 직접성 기준, 상중하)

### 월 · 결제연동
1. 결제는 됐는데 서비스가 안 열림 (상): Stripe에는 구독이 활성인데 앱은 무료 등급으로 남는 사례를 다룬 개발 글. 해외 PG 사례이므로 일반 원리만 사용.
   - https://dev.to/riff9045/stripe-shows-an-active-subscription-but-my-app-didnt-unlock-debugging-webhooks-in-nextjs-28kh
2. 유료 권한 DB 접근 점검 (상): Lovable 생성 앱의 Row Level Security 설정 문제(CVE-2025-48757). 결제 상태 값 조작 언급은 보안 벤더·블로그 수준이며 현재 패치 상태는 불확실.
   - https://www.sentinelone.com/vulnerability-database/cve-2025-48757/
   - https://securityonline.info/cve-2025-48757-lovables-row-level-security-breakdown-exposes-sensitive-data-across-hundreds-of-projects/
3. 정기결제 실패 처리 (중): 한도 초과·잔액 부족·카드 정지·유효기간 만료 등 실패 원인과 재시도 안내. 바이브페이의 자동 재시도 기능은 문서에 없으므로 언급 금지.
   - https://www.tosspayments.com/blog/articles/34411
   - https://blog.portone.io/opi_subscription-billing-feature/

### 화 · 비사업자·세무
4. 간이·일반과세 확인 순서 (중): 고객 유형·매입 규모·배제 업종에 따라 판단이 갈립니다. 검색 근거가 대부분 블로그이므로 기준 금액·세율은 카드에 쓰지 않습니다.
   - https://nts.go.kr/nts/na/ntt/selectNttInfo.do?nttSn=1350285 (국세청, 본문 미확인)
   - https://imweb.me/blog?idx=512
5. 사업자등록 신청 전 확인 (중): 업종코드 선택, 자택·임차 구분, 인허가 업종 서류가 확인 항목입니다. 사용자 목소리는 이번에 수집하지 않았습니다.
   - https://www.nts.go.kr/nts/cm/cntnts/cntntsView.do?mi=2444&cntntsId=7777
6. 해외 결제 도구 검토 (중): 한국 개인·사업자의 Stripe 직접 이용 제약과 판매 주체 대행(MoR) 대안이 언급됩니다. 서비스 상태·수수료는 출처 간 상충하므로 확인 순서만 다루고 타사 비교는 하지 않습니다.
   - https://inblog.ai/kr/blog/stripe-in-korea
   - https://news.hada.io/topic?id=22699

### 수 · PG심사
7. 업종 확인 순서 (중): 유의 업종 판단이 PG사마다 다르다는 PG 중계사 설명. 바이브페이의 업종 목록은 미공개([TODO])이므로 문의 안내까지만.
   - https://blog.portone.io/opi_high-risk-industry/
8. 예시 상품 점검 (중): 지금 구매 가능한 상품, 표시 금액과 결제 금액 일치, 이미지 반복 금지 등의 체크리스트. 타 PG·카드사 심사 기준이므로 "일반적으로 확인하는 항목"으로 표현.
   - https://www.tosspayments.com/blog/articles/53711

### 목 · 바이브코딩 실전
9. AI 수정 후 결제 파손 (상): AI에게 고치게 했더니 다른 기능이 깨진다는 반복 호소, 결제 흐름이 깨진 외주 사례(업체 홍보 글).
   - https://dev.to/anatolysilko/why-your-vibe-coded-app-keeps-breaking-every-time-you-fix-something-48p0
   - https://getdevdone.com/blog/the-vibe-coding-tax-a-payment-integration-broken-by-ai-restored-by-engineering.html

### 금 · 수익화·런칭
10. 사전예약 (중, 목소리 근거 없음): 선지급식 통신판매의 공급 조치 의무(전자상거래법 제15조)와 사전예약 취소 위약금 고지에 대한 공정위 제재 사례. 기한·금액은 카드에 단정하지 않고 최신 조문 확인 필요. 비사업자 적용 범위는 불확실.
    - https://www.law.go.kr/LSW/ftcInfoP.do?ftcSeq=907 (검색 결과에 함께 나온 공정위 결정문 묶음 중 하나, 사례별 대응 문서 재확인 필요)

### 토 · 바이브페이 활용
11. 판매 상품 설명 쓰기 (하): 신청 항목에 판매 상품 설명·운영 URL이 있고 업종·운영 방식 확인 후 이용 가능 여부를 안내합니다. 심사 때 결제·제공 흐름을 본다는 설명은 타사 자료입니다.
    - https://vibepay-makers.copperlime.chatgpt.site/ (`brand/vibepay.md` 2026-11-08 확인 기준)
    - https://blog.portone.io/opi-pg-guide_fortune/
12. 수기결제 신청 전 확인 (하): 고객 동의 후 입력, 허용 업종·절차 선확인이 필요합니다. 업종 조건을 밝힌 외부 자료는 찾지 못했습니다.
    - https://vibepay-makers.copperlime.chatgpt.site/ (`brand/vibepay.md` 기준)

## 불확실/상충 정보
- 국내 커뮤니티(OKKY 등)의 직접 원문은 이번에 거의 확보하지 못했습니다.
- Lemon Squeezy의 신규 가입·운영 상태는 출처 간 상충합니다.
- "가짜 가격 버그" Product Hunt 글은 접속이 차단되어 확인하지 못했고 근거로 쓰지 않았습니다.

## 중복 점검 메모
- 11번은 미사용 주제 "개인으로 신청할 때 준비물"과 운영 URL이 겹칩니다. 상품 설명 작성에만 집중합니다.
- 기존 미사용 "개인으로 신청할 때 준비물"은 게시 폴더 `2026-11-12-individual-apply-3-items`와 중복일 수 있습니다(이번에 수정하지 않음).
- 1번은 웹훅 편(11-30), 2번은 보안 체크 편(12-10)과 가까우므로 각각 "장애 시 대조 순서", "결제 상태 DB 권한"으로 한정합니다.
