# 한국 시장 현지화 계획 (1단계: 구조 분석)

- 작성일: 2026-12-14
- 기준 원본: `coreyhaines31/marketingskills` 커밋 `64d38bd` (repo 2.14.59, 스킬 53개)
- 포크: `dj037-droid/marketingskills`
- 상태: 초안. 법령·플랫폼 정책은 실제 수정 작업 때 최신 원문으로 다시 확인해야 합니다.

## 1. 저장소 구조 요약

| 항목 | 내용 |
|---|---|
| 스킬 | `skills/<이름>/SKILL.md` 53개 (116~491줄), 대부분 `references/` 하위 문서 보유 |
| 형식 | Agent Skills 규격. frontmatter의 `name`(영문 소문자·하이픈, 폴더명과 동일), `description`(500자 이하) |
| 공통 맥락 | `product-marketing` 스킬이 만드는 `.agents/product-marketing.md`를 다른 스킬이 먼저 읽음 |
| 도구 | `tools/integrations/` 152개 가이드, `tools/clis/` Node CLI. **한국 서비스(네이버·카카오 등)는 0개** |
| 검증 | `node scripts/check-versions.mjs` — 스킬 버전, description 길이(개당 500자, 전체 24,000자) 검사 |
| 기존 한국 관련 내용 | 사실상 없음 (`aso`의 Apple 사양 문서, `video`에 언급 1건) |

**중요한 제약:** 현재 description 합계가 18,772자라 남은 예산은 약 5,200자입니다. 53개 스킬 description을 모두 한국어로 늘리면 한도를 넘고, 넘으면 Claude Code가 일부 스킬 설명을 잘라냅니다. description은 짧게 한국어 트리거만 덧붙이거나 영어+한국어 요약으로 다시 써야 합니다.

## 2. 수정 방식 제안

원본 업데이트를 계속 받으려면(`Sync fork`) 원본 파일을 많이 고칠수록 충돌이 늘어납니다. 그래서 다음 방식을 권합니다.

1. **기존 스킬:** 본문은 최대한 그대로 두고, 각 스킬에 `references/korea.md`를 새로 추가합니다. `SKILL.md`에는 "한국 시장이면 `references/korea.md`를 먼저 읽는다"는 한 줄과 한국어 트리거만 넣습니다.
2. **신규 스킬:** 한국 전용 스킬은 `skills/` 아래 새 폴더로 만듭니다(예: `naver-seo`). 원본에 없는 파일이라 충돌이 생기지 않습니다.
3. **공통 법령·채널 정보:** 한 곳(`docs/ko/` 또는 신규 스킬 `korea-marketing-compliance`)에 모으고, 각 `korea.md`는 그곳을 링크합니다. 법이 바뀌면 한 군데만 고치면 됩니다.

완전 한국어 번역판이 필요하면, 이 구조가 자리 잡은 뒤 별도 브랜치에서 진행하는 편이 낫습니다.

## 3. 스킬 53개 분류

판단 근거: 각 스킬 본문에서 미국·글로벌 전용 요소(Google, LinkedIn, Reddit, G2, Product Hunt, CAN-SPAM, TCPA, FTC, 달러 가격 등)가 얼마나 나오는지 세고, 한국에서 그대로 통하는지 판단했습니다.

### A. 거의 그대로 사용 (예시·통화만 바꾸면 됨) — 18개

원리·프레임워크 중심이라 국가 차이가 작습니다.

| 스킬 | 메모 |
|---|---|
| ab-testing | 통계 원리, 차이 없음 |
| cro | 원리 동일. 예시 사이트만 국내 사례로 |
| onboarding | 원리 동일 |
| paywalls | 원리 동일. 원화 예시 |
| free-tools | 원리 동일 |
| lead-magnets | 원리 동일. 개인정보 수집 동의 문구만 추가 |
| marketing-psychology | 원리 동일. 국내 사례 추가하면 좋음 |
| marketing-council | 해외 마케터 가상 자문단. 국내 인물 추가는 선택 |
| marketing-loops | 자동화 원리 동일 |
| product-marketing | 맥락 문서 틀. 한국어 항목(타깃 채널: 네이버/카카오 등) 추가 |
| competitor-profiling | 조사 방법 동일. 출처만 국내로(DART 공시, 잡플래닛 등) |
| co-marketing | 원리 동일 |
| events | 원리 동일. 국내 행사 예시 |
| image | 원리 동일 |
| video | 원리 동일 |
| site-architecture | 원리 동일 |
| sales-enablement / revops | B2B 영업 원리 동일 (2개로 셈) |

### B. 부분 수정 필요 (`references/korea.md` 추가) — 25개

뼈대는 쓸 수 있지만 채널·규정·관습이 다릅니다.

| 스킬 | 한국에서 바꿀 점 |
|---|---|
| copywriting | 한국어 카피 관습(존댓말 수준, 짧은 헤드라인, 숫자 표기), 과장광고 금지 표현 |
| copy-editing | 한국어 맞춤법·띄어쓰기·외래어 표기 점검 규칙 |
| ad-creative | 네이버 검색광고·카카오모먼트 소재 규격과 글자 수 |
| conversion-tracking | 네이버 프리미엄 로그분석·전환 스크립트, 카카오 픽셀 추가 |
| analytics | GA4 외 네이버 애널리틱스, 개인정보보호법상 동의 |
| attribution | 네이버·카카오 광고 데이터 포함, 국내 매체 기준 |
| ai-seo | 국내 AI 검색(네이버 AI 브리핑 등) 반영 — 서비스명·현황 최신 확인 필요 |
| programmatic-seo | 네이버의 대량 생성 페이지 처리 방식 반영 |
| link-building | 네이버 블로그·카페 언급 중심 전략, 백링크 비중은 검증 필요 |
| schema | 네이버 서치어드바이저가 지원하는 구조화 데이터 범위 |
| aso | 원스토어, 한국 앱스토어 키워드·리뷰 관행 |
| pricing | 원화, 부가세 포함 표시, 국내 결제(PG·간편결제) |
| offers | 원화 예시, 표시광고법상 할인·한정 표현 주의 |
| churn-prevention | Stripe 대신 국내 PG, 전자상거래법상 정기결제 해지 안내 |
| signup | 카카오·네이버 소셜 로그인, 휴대폰 본인인증 관행 |
| popups | 개인정보 수집·마케팅 수신 동의 분리 표시 |
| competitors | 비교광고 규정(표시광고법) 반영 |
| customer-research | G2·Reddit 대신 네이버 카페, 앱 리뷰, 블라인드, 스토어 리뷰 |
| content-strategy | 네이버 블로그·브런치·유튜브 중심 채널 구성 |
| community-marketing | 카카오톡 오픈채팅, 네이버 카페, 디스코드 |
| public-relations | 국내 보도자료 관행, 뉴스와이어 배포, 엠바고 문화 |
| referrals | 원화 보상 예시, 다단계(방문판매법) 오인 주의 |
| reverse-engineer-marketing | FTC·TCPA 등 미국 규제 언급을 국내 기준으로 |
| marketing-ideas / marketing-plan | 국내 채널 우선순위로 재구성 (2개로 셈) |

### C. 대폭 재작성 필요 — 10개

미국 전용 플랫폼·법률에 기대고 있어 한국에서는 결과가 틀리거나 위법이 될 수 있습니다. **우선순위가 가장 높습니다.**

| 스킬 | 문제 | 한국 대안 |
|---|---|---|
| seo-audit | Google 중심(106회) | 네이버 서치어드바이저, 네이버 검색 노출 구조, Google 병행 |
| ads | Google·Meta·LinkedIn 중심 | 네이버 검색광고·GFA, 카카오모먼트, 메타, 구글, 당근 광고 |
| social | LinkedIn(64회)·Reddit 중심 | 인스타그램, 유튜브(쇼츠), 네이버 블로그, 스레드, 카카오톡 채널 |
| emails | CAN-SPAM 기준 | 정보통신망법: 사전 수신동의, 제목 `(광고)` 표시, 수신거부 방법, 야간(21~08시) 별도 동의, 2년마다 수신동의 확인 |
| sms | 미국 10DLC·TCPA, WhatsApp | 카카오 알림톡·브랜드메시지, 문자 `(광고)` 표시와 무료 수신거부, 야간 전송 제한 |
| cold-email | B2B 콜드메일 전제 | 국내는 광고성 이메일에 사전 동의가 원칙이라 전략 자체를 바꿔야 함 |
| prospecting | LinkedIn(79회) 중심, GDPR | 리멤버 등 국내 B2B 채널, 개인정보보호법 |
| influencer-marketing | FTC 기준 | 공정위 추천·보증 심사지침(이른바 '뒷광고' 규정), 블로그 체험단 관행 |
| launch | Product Hunt 중심 | 디스콰이엇, 와디즈·텀블벅 크라우드펀딩, 국내 IT 매체 |
| directory-submissions | G2·Capterra 등 해외 디렉토리 | 국내 대응 목록 새로 작성(네이버 스마트플레이스, 디스콰이엇, 앱 마켓 등) |

> conversion-tracking은 B로 분류했지만, 국내 매체 코드를 새로 넣어야 해서 작업량은 C 수준입니다.

합계: A 18 + B 25 + C 10 = 53개.

### D. 새로 만들 한국 전용 스킬 (제안) — 6개

| 신규 스킬(가칭) | 내용 |
|---|---|
| `naver-seo` | 네이버 검색 노출 구조, 서치어드바이저, 블로그·카페·스마트블록 노출 |
| `naver-blog` | 네이버 블로그 운영, 체험단, 키워드 선정 |
| `kakao-channel` | 카카오톡 채널 친구 모으기, 알림톡·브랜드메시지, 챗봇 |
| `korea-marketing-compliance` | 정보통신망법·개인정보보호법·표시광고법·추천보증 심사지침·전자상거래법 체크리스트 |
| `korea-commerce` | 스마트스토어·쿠팡 등 오픈마켓 상세페이지, 리뷰, 프로모션 |
| `local-place` | 네이버 플레이스·카카오맵 등 지역 매장 마케팅 |

선택 후보: `crowdfunding`(와디즈·텀블벅), `korean-copywriting`(copywriting의 한국어 전용판).

## 4. 권장 진행 순서

1. **공통 기반:** `korea-marketing-compliance` 신규 스킬, `product-marketing`에 한국 채널 항목 추가. 다른 스킬이 모두 이것을 참조합니다.
2. **법적 위험이 큰 C 그룹:** emails, sms, cold-email, influencer-marketing.
3. **매출 직결 채널:** naver-seo, ads, seo-audit, social, kakao-channel.
4. **나머지 C, D 그룹.**
5. **B 그룹** `references/korea.md` 일괄 추가.
6. **description 한국어 트리거** 정리 (남은 예산 약 5,200자 안에서), `check-versions.mjs`로 검증.

## 5. 결정이 필요한 사항

- 주요 대상: B2C(쇼핑몰·로컬 매장) 중심인지, B2B·SaaS 중심인지. 원본은 B2B SaaS에 치우쳐 있어 우선순위가 달라집니다.
- 본문 언어: 한국어 보강(권장) vs 전체 번역.
- 원본 업데이트를 계속 받을지 여부 (받는다면 2장 방식 유지가 중요).
- 공개 저장소 유지 여부 (회사 내부 정보가 들어가면 비공개 저장소로 옮겨야 함).
