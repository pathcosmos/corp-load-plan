# 12 조직 전체 AI 도입 — 네 가지 결정

> Stage 1 — 분석 문서 (독자: 작성자 본인)
>
> **관련 문서**
> - 정본 브리프: [01 전략 브리프](./01-strategy-brief.md)
> - 선행: [05 사내 전파](./05-internal-adoption.md) · [10 개인의 AI 실무 규율에서 조직 역량으로](./10-individual-to-org-capability.md)

질문 5(사내 전파)를 완성한다. 확인일 2026-07-25.

**개정 이력**: 초판(2026-07-22)은 CoE·챔피언 네트워크의 실행 규격(겸직 리더 1~2명·부서별 운영위·자원 챔피언 주 30~60분·월간 체크인·등대 팀·3단 기구·지원-기록 동의 체계)을 중심으로 설계했다. 그러나 그 규격의 근거 대부분이 성과 데이터 없는 벤더 실무 가이드였고, 100인 회사 운영자 눈높이에서 신뢰를 얻기 어렵다고 판정해 2026-07-25 전면 개정했다. 개정판은 실명 사례 리서치(국내외 20건, 리서치 4각도 병렬 + 발견별 검증 에이전트 교차 확인)를 바탕으로 "도입 프로그램 설계"가 아니라 **"경영 결정 네 가지 + 하지 않기로 한 것들"** 프레임으로 재구성한 것이다. 리서치 채택 기준: 실명 조직 + 1차 출처(당사자 회고·발표) 우선 + 조직 규모의 독립 출처 교차 확인 + 익명·합성 케이스("aggregated patterns"·"composite" 류, 벤더 블로그의 "실패 원인 N가지" 류 포함) 전량 배척. 초판 근거는 §8에 조사 기록으로 보존한다. 초판에서 유지한 이론·조사 근거(HBR·McKinsey 2건·BCG·Rogers·DORA·Wenger·Gartner·SPI)의 확인 등급은 초판 검증(2026-07-22 작성·2026-07-24 재확인)을 승계한다 — 이번 리서치의 재검증 대상은 신규 사례 출처였다.

---

## 0. 프레임 — 프로그램이 아니라 결정

조직 전체로 AI를 넓히는 일은 흔히 전담 조직·교육 커리큘럼·지표 대시보드를 갖춘 "도입 프로그램"의 설계 문제로 다뤄진다. 그러나 2025~2026년에 실명으로 공개된 도입 기록들을 모아 보면 성패를 가른 것은 프로그램의 정교함이 아니라 몇 개의 경영 결정이었고, 그 절반은 무엇을 하지 않을 것인가에 대한 결정이었다.

국내 정량 근거(**confirmed**, 2개 독립 보도 교차): 대한상공회의소 경제연구원이 임금근로자 약 3,000명을 조사한 결과(2026-06-10 발표), 대기업 근로자의 생성형 AI 활용률 66.5% vs 중소기업 52.7% — 격차 13.8%p는 개인 역량과 조직 환경을 같은 조건으로 두면 4%p로 축소되고, 조직이 사용을 권장하는 분위기(+15.5%p)와 구독료 지원(+8.1%p)의 효과가 따로 측정됐다[1]. 격차를 만드는 것은 개인의 태도가 아니라 회사의 결정이라는 뜻이다. 주의: 이 수치는 근로자 개인 사용률이며, 기업 단위 도입률(§7의 수치 편차 경고 참조)과 혼용하면 안 된다.

## 1. 결정 1 — 이 일의 주인을 정한다, 새 조직은 만들지 않는다

AI 스케일에 성공한 기업은 동종 기업보다 전사 공통 AI 조직(허브)을 두고 있을 가능성이 3배, 모델 구축·인사이트 해석·신규 AI 역량 배포에 대한 명확한 방법론을 갖췄을 가능성은 2.5배 높다 — 원출처(HBR 2019, Fountaine 외) 원문을 직접 확인한 결과이며, 자주 인용되는 "3배"는 허브-스포크 전체 구조가 아니라 정확히는 "허브 보유" 자체에 대한 확률이다[2] (**confirmed**).

관건은 허브의 역할 정의다. 실명 사례 둘이 갈림길을 보여준다.

- **대행형의 실패** (**confirmed**): 마이리얼트립(여행 플랫폼, 약 280~290명)은 처음에 AI 전담 조직이 각 팀의 의뢰를 받아 솔루션을 구현해 주는 방식으로 접근했다가 "팀 전체의 속도가 오히려 느려지는 역효과"를 겪고 철회, 전 구성원이 직접 쓰며 동료끼리 학습하는 구조로 전환했다. 대표 본인 명의의 글을 인용한 보도로 확인[3][4].
- **방치형의 정체** (**confirmed**): Plaid(미국 핀테크, 전사 약 1,500명)는 계정만 열어 두면 알아서 쓰게 되리라는 기대("Enable it in Okta, and they will come")가 틀렸음을 확인하고 도입의 주인을 명시했다 — 전담 오너가 사용률·팀별 지속 사용 데이터를 보고, 쓰다 만 사용자 전원에게 개별 메시지로 접촉해 이유를 듣고, 매니저가 이미 보는 팀 리포트에 도입 분석을 통합했다[5].

**결론**: 주인은 있어야 하지만 역할은 "대행"이 아니라 "지원"(정책·교육·비용 관리)이다. 100명 규모에서 이것은 부서 신설이 아니라, AI 기술을 이미 다루고 있는 기존 조직에 그 역할과 다른 부서에 요구할 수 있는 권한을 명시해 주는 결재 한 장의 문제다. 강남언니의 "AI Foundation"(권한·보안 가드레일과 비용 가시화를 맡는 조직)은 지원형 전담 조직의 실명 성공 사례로, 마이리얼트립의 대행형 실패와 정확히 대비된다[9] — 전담 조직 자체가 아니라 역할 정의가 갈림길이다.

## 2. 결정 2 — 이미 일어나고 있는 학습을 회사의 일로 만든다

**왜 지금인가**: 직원의 70% 이상은 이미 유튜브 등으로 AI를 독학하고 있고 공식 교육에 접근 가능한 인원은 3분의 1뿐이다[6] (**plausible** — 원문 접속 제한으로 정확한 조합은 재확인 못함). 회사가 결정하지 않아도 학습은 일어난다 — 흩어진 채로.

**실행 1 — 시간의 공식 인정** (**confirmed**): 교육에 5시간 이상을 쓴 직원은 79%가 정기 사용자가 되고, 그 미만은 67%에 그친다(BCG 2025-06)[7].

**실행 2 — 잘 쓰는 사람을 지명하지 말고 찾아낸다**:
- Carta(지분관리 플랫폼, 약 2,000명 — 규모 보정 필요): 도구 사용 데이터로 파워유저를 발견해 앞세우고, 주간 오피스 아워·동료 시연·도구별 채널을 운영. Tyler McConnell(Staff Software Engineer): "원하게 만들려면 말로는 안 되고 보여줘야 한다. 그리고 보여주는 사람은 이미 신뢰받는 동료여야 한다"[8] (**confirmed**, 원문 축어 대조).
- 강남언니(힐링페이퍼, 약 250명 — 기업정보 DB 기준, 플랫폼별 130~254명 편차): 각 팀에서 가장 호기심 많은 사람을 "에이블러(A.I.bler)"로 선발, 일정 기간 협업 후 팀의 준전문가로 복귀. 임직원 80% 활용·광고 심사 리소스 52% 절감·개발 리드타임 30% 단축은 공동 개최 행사(AX Day 2026-06-05, 원티드랩·힐링페이퍼 공동 주최)에서의 자사 발표 기준[9] (**confirmed** — 단 수치는 회사 발표).

**이론과 실측**: 로저스 확산 이론의 15~16% 임계점(혁신가 2.5%+초기채택자 13.5%)[10]과, Microsoft가 자사 엔지니어 수만 명의 코딩 에이전트 확산을 4개월 추적한 실증(확산은 공식 공지가 아니라 동료 사회연결망으로 전파, 도입자 PR 병합 약 24% 증가 — 동료심사 전 프리프린트, 저자들이 조사 대상 조직 소속)[11]이 같은 방향을 가리킨다.

**실행 형태는 저비용으로 충분하다**:
- 아임웹(국내 노코드 SaaS, 약 100명 — 우리와 같은 규모): 인프라팀 5명이 규약(CLAUDE.md·가이드라인) 정립→실전 예제 사내 공유→5일 만에 팀 전원 사용→정책 템플릿 저장소로 타 팀 확산 중. 수치는 자가 보고·체감 기준이며 글 자체가 Claude Code로 작성됐음을 명시[12] (**confirmed** — 원문 전문 대조, 규모 잡코리아 112명·사람인 98명 교차).
- Zapier(자동화 SaaS, 약 800명 안팎 — 비상장, 출처별 730~1,480명 편차): 전사 코드 레드 선언(2023-03)→전 부서 참여 해커톤→법무 주도 가이드라인→전담 교육자→사내 서베이 측정: 일일 사용률 63%→77%→97%[13] (**confirmed** — 단 자사 서베이).
- 삼쩜삼(자비스앤빌런즈, 약 212명): 이틀짜리 전사 "AI 위크"(사례 세션 10개 + 임직원 80여 명·40개 팀 해커톤, 우수안 실적용) — 행사형 확산의 국내 사례. 단 참여는 전 직원의 약 38%였고 측정 요소는 없다[14] (**confirmed** — 기업 발표 기반 보도).

**배포만으로는 정착하지 않는다** (**confirmed**): 영국 기업통상부(DBT) 공식 평가 — 라이선스 1,000개를 배포만 하자 일평균 활성 21%(근무일 30%), 만족·추천 의향을 가른 것은 공식 교육 세션이 아니라 2시간 이상의 자기주도 사용(99% 유의 — 자기선택 가능성 미통제)[36]. 미국 대표 표본에서도 업무에서 매 근무일 사용은 취업자의 9%로 사용 강도는 소수에 집중된다[36]. 단 구분 표기: "지속 사용→숙련·정착"은 실증이나 "지속 과금→성과"는 미입증 추론이다 — 상세 검증은 [13 세 가지 함정](./13-three-pitfalls.md) §3.

**지원의 대가** (저자 원칙): 회사가 시간과 구독료를 지원하는 대가로 요구할 것은 하나 — 쓰면서 알게 된 것을 기록으로 남기는 것. [10 §4-4]의 "도구 사용 규율 자체를 자산으로 남긴다"와 같은 원리다. 초판의 "지원-기록 동의 체계"(동의 문서 서명·분기 평가)는 §7의 사유로 계획에서 제외했다.

## 3. 결정 3 — 도구는 통일하지 않고, 방침과 기록 형식을 통일한다

가장 단단한 외부 근거는 Google/DORA 2025다: 사일로를 막는 핵심 역량은 "명확하고 공유된 AI 방침"과 "양질의 내부 플랫폼"이며, "가장 큰 수익은 AI 도구 자체가 아니라 내부 플랫폼 품질·워크플로 명확성·팀 정렬에 대한 투자에서 나온다"[15] (**confirmed**).

실명 사례의 실행:
- Plaid: 새 도구를 기존 개발 환경의 대체가 아니라 병행("dual wielding")으로 포지셔닝. 규제 산업답게 도구를 입력(어떤 데이터가 어디로 가는가)·출력(결과물의 법적 함의) 2축으로 분류해 법무·보안 검토 수준을 정하는 틀을 먼저 세움[5] — 고객사 제조 데이터를 다루는 우리에게 그대로 필요한 구분이다.
- 아임웹: 자동 실행 가능(조회·분석·보고서)과 승인 필수(생성·삭제·변경·외부 발신)를 가른 승인 정책을 문서화하고, 정책 자체를 템플릿 저장소로 만들어 팀 밖으로 확산[12].

**하한선 — 방침은 문서가 아니라 시스템이다** (**confirmed**, 반대 근거): 아임웹의 실패 기록. 정책 문서에 "절대 사용 금지"라고 적어 둔 API를, AI 에이전트는 석 달 뒤 긴 세션에서 그 정책이 컨텍스트 밖으로 밀려나자 다시 호출해 전사 알림을 두 번째로 끊었다(서비스 장애가 아니라 알림 채널 중단; 같은 기간 가용성은 99.963%→99.981%로 오히려 개선 — 실패의 시스템화 기록)[16]. 방침은 선언이 아니라 승인 절차·가드레일로 심는다.

부서·개인마다 도구가 달라도 한 사람의 발견이 전체 자산이 되려면(Wenger의 실천공동체(Community of Practice) 구조[17]) 기록 형식이 통일돼 있어야 한다 — [10]의 산출물 검수 체크리스트가 그 형식의 첫 항목이다.

## 4. 결정 4 — 성패는 이미 보고 있는 숫자로 판단하고, 사용량을 목표로 삼지 않는다

**측정의 첫 원칙**: "몇 명이 로그인했는가"가 아니라 "AI가 업무 흐름의 기본 경로가 됐는가"(맥킨지 — 88%가 쓰지만 EBIT 효과 보고는 39%)[18]. 일하는 방식을 재설계한 부서는 매출 목표 초과 달성 확률 2배(가트너)[19]. 국내 실증은 더 건조하다 — 통계청 기업활동조사(2017~2023, 상용근로자 50인 이상·자본금 3억 이상 대상 — 소기업 과소 대표) 패널 분석에서 **중소기업은 자체개발이든 구매든 조달 방식과 무관하게 AI 활용 성과가 관찰되지 않았다**(KIET)[20] (**confirmed** — 이 문서 전체의 조건부: 도구를 사는 결정만으로는 아무것도 보장되지 않으며, 네 가지 결정이 채우려는 것이 그 빈칸이다).

**측정 대상은 새로 만들지 않는다**: SI 사업모델은 AI 효과를 손익 단일 라인으로 분리하기 어려우므로, 경영진이 이미 매달 보는 세 숫자 — 프로젝트 총이익률(업계 기준 35~50%)·가동률(중견기업 65~75%)·직원당 매출 — 에 도입 전후 변화를 겹쳐 본다(기준선은 SPI Research 벤치마크[21]; 이 매핑 자체는 SPI 원문에 없는 저자 해석 — §7). 개발 현장의 속도-안정성 지표는 [10 §4]의 다섯 번째 실천(팀 단위 안정성·정체 지표 리뷰)이 담당한다.

**사용량을 목표로 만들면 무너진다** (전부 **confirmed**):
- Duolingo(에듀테크, 900명+ — SEC 10-K): 2025-04 CEO 전사 메모로 AI 사용을 성과평가에 반영 → "AI를 위한 AI" 반발 → 2026-04 팟캐스트에서 해당 조항 공식 철회: "결국 우리는 물러섰다. 성과에서 가장 중요한 것은 자기 일을 최대한 잘하는 것이다." 철회된 것은 평가 조항이지 AI-first 전략 전체가 아니며, 교육·도구 지원 조항은 유지[22].
- Shopify(약 7,600명 — SEC 10-K): 같은 성과평가 문항 조항이 2026-07 현재까지 철회 보도 없이 이어지고 있다[23] — 같은 설계의 결과가 조직에 따라 갈렸다는 사실 자체가 이 조항의 리스크다.
- Amazon: 사내 토큰 사용량 순위표가 무의미한 작업으로 점수를 부풀리는 "토큰맥싱(tokenmaxxing)"을 낳자 폐지. 담당 SVP: "AI를 위한 AI 사용은 하지 말아 달라." Walmart는 사내 AI 에이전트 사용에, Uber는 에이전트형 코딩 도구 지출(1인당 도구별 월 $1,500)에 상한을 재도입[24].
- 대칭 사례: incident.io(약 100~200명)는 같은 사용량 순위표를 초기 확산의 부트스트랩 신호로 써서 효과를 봤다[27] — 소규모·고신뢰 맥락의 진단 도구와 대규모·평가 결합 맥락의 목표 지표는 같은 장치라도 결과가 정반대다. 측정 인프라를 직접 만든 사례로는 iubenda(약 150~177명, 창업자 본인이 측정 플러그인 공개 — 단 +70% 수치는 자기 측정이고 LOC 계열 지표라는 방법론 비판이 병존)[28].

**결론**: 사용량·사용률은 초기 확산 확인용 진단 신호로만 쓰고, 평가·보상과 결합하지 않는다.

## 5. 하지 않기로 한 것들

| 하지 않는 것 | 이유 | 근거 |
| --- | --- | --- |
| 대행형 전담팀 (각 팀의 일을 대신해 주는 조직) | 실명 사례에서 병목 — 지원형 조직 신설 성공 사례는 있으나 우리 규모에선 신설 없이 기존 조직에 지원 역할을 맡기면 충분 | [2][3][4][9] |
| 전사 동시 시행 | 확산은 먼저 움직이는 소수와 동료 신뢰를 타고 일어난다 | [10][11][12] |
| 도구 통일 강제 | 사일로를 막는 것은 도구가 아니라 방침·기록 형식 | [5][15] |
| 개인별 AI 사용량 평가·사용 의무화 | 평가지표화는 1년 만에 철회됐고, 사용량 지표는 조작을 낳았다 | [22][24] |
| 금전 인센티브 제도 신설 | 정착을 만든 것은 보상이 아니라 시간의 공식 인정과 공개적 인정 | [7][8][9] |

## 6. 사례 대장 (조사 기록, 2026-07-25 확인)

리서치 4각도(국내 실명 / 글로벌 소형 / 연구·조사 / 원칙·반대 근거) 병렬 수행, Track A·B·반대사례 후보 전건을 별도 검증 에이전트가 규모·1차 출처·합성 여부로 교차 확인. 등급: ① 1차 실명 ② 2차 실명 보도 ③ 학술/기관 ④ 벤더 ⑤ 일화.

| 조직 (규모) | 업태 | 등급·트랙 | 핵심 요소 | 캐비앗 | 근거 |
| --- | --- | --- | --- | --- | --- |
| 아임웹 (약 100명: 98~112) | 노코드 SaaS | ①·A | 5인 팀→규약→공유→5일 확산→정책 템플릿화 | 수치 자가 보고·체감, 글 자체 AI 작성 명시, 전사 완료 아닌 확산 중 | [12][16] |
| 강남언니/힐링페이퍼 (약 250명: 130~254) | 메디컬뷰티 플랫폼 | ①+②·A | 에이블러 선발·복귀, AI Foundation, 80% 활용 | 수치는 공동 개최 행사(AX Day)에서의 자사 발표 기준 | [9] |
| 마이리얼트립 (약 280~290명) | 여행 플랫폼 | ①+②·A/반대 | 대행형 전담조직 철회, CEO·CTO 솔선, 인당 매출(RPE) 지표 | CEO 셀프 서사·채용 브랜딩, 이탈 규모 미공개 | [3][4] |
| 삼쩜삼/자비스앤빌런즈 (약 212명) | 세무 핀테크 | ②·A | 전사 AI 위크(세션+해커톤+실적용) | 참여 38%, 측정 요소 없음, 지속성 미확인 | [14] |
| incident.io (약 100~200명) | 인시던트 SaaS | ①·A | 경영진 비용 신호, 사용량 순위표(부트스트랩), 관행 표준화 | 자기보고, 성과는 단일 파이프라인 사례 | [27] |
| Lullabot (약 60~68명) | 웹 에이전시(전문서비스 — 업태 최근접) | ①·A | 도구 4종 비교→팀 1개 파일럿→원칙 명문화→점진 확대 | 코드리뷰 한 영역 한정, 절약치는 가정 계산 | [26] |
| iubenda (약 150~177명) | 컴플라이언스 SaaS | ①(창업자)·A | 1년 도입 이니셔티브 + 자체 측정 플러그인 공개 | +70%는 자기 측정·LOC 계열 지표 비판 병존 | [28] |
| Zapier (약 730~1,240명) | 자동화 SaaS | ①·B | 선언→해커톤→가이드라인→전담 교육자→서베이 63→77→97% | 자사 블로그·자기보고 서베이, AI가 본업 | [13] |
| Plaid (약 1,500명) | 핀테크 | ①·B | 도입 오너, 이탈자 전원 접촉, 입력·출력 2축 검토, 병행 허용 | 생산성 정량화는 스스로 미완 인정 | [5] |
| Shopify (약 7,600명) | 커머스 플랫폼 | ①·B | 기대치 선언 메모, 지출 상한 제거, 비개발 부서 최고 성장 사용 | 성과 지표 미공개, 평가 조항은 Duolingo 철회 유형과 동일 | [23] |
| Carta (약 2,000명) | 지분관리 플랫폼 | ②·B | 사용 데이터로 파워유저 발견, 오피스 아워·동료 시연 | 정량 성과 없음, 실패·비용 미보도 | [8] |
| Duolingo (900명+) | 에듀테크 | ①+②·반대 | 평가 반영 조항 1년 만에 공식 철회 | 철회 발언은 팟캐스트의 Fortune 전재 | [22] |
| Amazon·Walmart·Uber (대기업) | — | ②·반대 | 순위표 조작(tokenmaxxing)→폐지, 지출·사용 상한 재도입 | "철회"가 아니라 과열 조정 — 투자 자체는 지속 | [24] |
| 신세계아이앤씨 (약 1,330~1,422명) | 국내 그룹 SI(동종) | ②·기타 | 스파로스 DevX — 개발 전 과정 AI 전사 적용 | "30% 향상"은 목표치(달성 실적 아님), 보도자료 기반 | [29] |
| 무신사 (약 1,600명) | 커머스 | ②·기타 | 전사 AI 리터러시 의무화, 사내 해커톤 | 자사 보도자료 발, 정량 성과 없음 | [30] |
| 원티드랩 (약 167~215명) | HR 플랫폼 | ④(벤더)·A | 사내 데이터 셀프서비스 도구, "분석 활용량 10배" | AX 컨설팅 판매사 — 자사 사례가 곧 상품 데모 | [31] |
| IBM·Kilo·Twitch (규모 각각) | — | ②·기타 | "준비된 팀 우선"·상시 공유 문화 등 원칙 단위 | 초대형·벤더 이해관계, 원칙만 추출 | [8] |
| SIROC (16~18명) | 벤처 스튜디오 | ①·기타 | "작은 조직도 도입은 밀어야 한다", 이득의 원천은 시니어의 스펙·검증 | HN 댓글 단문, 수치 일화 | [32] |

**국내 리서치의 부정적 발견** (그 자체가 데이터): 채널코퍼레이션·인프랩·레몬베이스·뱅크샐러드·리디 등 100~300인 국내 기업에서 "조직적 도입 프로그램"을 다룬 실명 글은 발견하지 못했다(개인 활용기·제품 AI 글은 존재). 발견된 Track A 사례는 전부 자사 서비스 기업이며, 고객사 프로젝트 중심 업태(SI·에이전시)의 전사 수준 도입 기록은 국내외 모두 공백 — Lullabot의 단일 영역 기록이 최근접이다. 이 공백은 우리가 첫 기록자가 될 수 있는 자리다.

## 7. 균형과 한계

- **업태 편중**: 실명 사례 대부분이 자사 서비스 SaaS·플랫폼 기업이다. 프로젝트 단위로 일하는 조직(우리)에는 별도 번역이 필요하다 — 아임웹의 "인프라 정책 레포"는 "프로젝트 단위 정책·CLAUDE.md"로, Plaid의 "규제 산업 입출력 검토"는 "고객사 데이터 반출 검토"로.
- **자기 보고 편향**: Zapier 97%(자사 서베이), 강남언니 80%(공동 개최 행사에서의 자사 발표), 아임웹 단축률(체감·AI 작성 글), 신세계 30%(목표치). 외부 감사를 거친 수치는 없다. 인용 시 반드시 성격을 병기한다.
- **도입≠성과의 실증**: KIET(중소기업은 조달 방식 무관 성과 미관찰)[20]와 OECD(도입 기업의 생산성 프리미엄은 역량 요인 통제 시 크게 축소되는 선택효과이며, 보완 투자·조직 변화 없이는 J커브(일시적 생산성 하락))[25]. 네 가지 결정은 이 조건부를 채우기 위한 장치이지 보장이 아니다.
- **도입률 수치의 편차 경고**: 국내 중소기업 AI 도입률은 조사마다 2.9%(KOSI 보도 — 원출처 미확정)[33]·4.5~6.4%(KIET, 기업활동조사 50인+)[20]·37.0%(노민선 외 2025)[34]·52.7%(대한상의 — 근로자 개인 사용률)[1]로 극단적으로 다르다. 정의(기업 도입률 vs 개인 사용률)·표본 하한·연도를 명시하지 않고 단일 수치를 인용하면 반박당한다.
- **로저스 15~16%는 임계점 이론이지 달성 보장이 아니다**[10].
- **SPI 세 지표 매핑은 저자 해석**: 지표 자체는 업계 표준이나 "AI 영향의 판단 기준" 매핑은 SPI 원문에 없다. 경기·수주 믹스와 분리되지 않으므로 판단 기준이지 증명 장치가 아니다[21].
- **초판 "지원-기록 동의 체계"의 철회**: 저자 설계였던 "지원을 받는 직원은 사용 기록이 자산으로 등록되는 데 동의하는 문서에 서명하고 분기 리뷰에서 평가받는다"는 체계는, AI 사용 자체를 평가·기록 대상으로 만드는 설계가 실명 사례에서 역효과("AI를 위한 AI")로 실증됨에 따라(Duolingo 철회[22]·Amazon 조작[24]) 계획에서 제외한다. "지원의 대가는 기록 하나"라는 원칙(§2)만 남기고, 기록의 평가 결합은 하지 않는다.
- **국내 학술·기관 연구의 합치**: KOSI·KCI(TOE 사례연구)·OECD 모두 조직 요인(CEO 인식·교육·데이터 역량)을 도입 성패의 1순위로 지목한다[25][33][35] — 단 KCI 사례 4개사는 익명이라 실명 근거로는 못 쓴다.

---

## 참고 자료 (확인일 2026-07-25; 초판 확인분은 개별 표기)

- [1] https://www.khan.co.kr/article/202606102111005 · https://view.asiae.co.kr/article/2026061013504799715 (대한상의 경제연구원 2026-06-10 발표 — 원 보고서 PDF 미확보, 2개 독립 보도 교차 확인)
- [2] https://hbr.org/2019/07/building-the-ai-powered-organization (HBR 2019 — 유료 장벽 우회해 원문 직접 확인: 허브 3배·방법론 2.5배, 2026-07-24 확인)
- [3] https://medium.com/myrealtrip-product/2025년-마이리얼트립의-ai-전환-그-고통스럽고도-짜릿했던-기록-98f40c0eb4f1 (이동건 대표 본인 명의, 2025-12-31 — 채용 브랜딩 성격, 성과 서술은 회사 측 주장)
- [4] https://www.businesspost.co.kr/BP?command=article_view&num=402024 (비즈니스포스트 2025-07-04 — 대표의 자사 블로그 글을 인용한 보도: 전담 조직 대행 모델 역효과·철회)
- [5] https://plaid.com/blog/ai-coding-adoption-plaid/ · 아카이브 https://web.archive.org/web/20250619003732/https://plaid.com/blog/ai-coding-adoption-plaid/ (Clay Allsopp·Joshua Carroll 2025-05-08 — 라이브 URL은 로그인 월, 아카이브 병기)
- [6] https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work (맥킨지 2025-01 — "70%·1/3" 조합은 접속 제한으로 재확인 못함, 2026-07-24 확인)
- [7] https://www.bcg.com/publications/2025/ai-at-work-momentum-builds-but-gaps-remain (BCG 2025-06 — 5시간+ 교육 79% vs 미만 67%, 2026-07-24 확인)
- [8] https://leaddev.com/ai/ai-champions-are-the-key-to-engineering-adoption (LeadDev, Sage Lazzaro 2026-02-09 — Carta·IBM·Kilo·Twitch 실명 인용; Kilo는 2026-07-15 Anaconda 인수로 "현 Anaconda 산하" 표기 필요)
- [9] https://blog.gangnamunni.com/post/ax-voyage-2026 · https://www.venturesquare.net/1089946 (김윤혁 CCO 2026-05-07 + AX Day 수치 보도 2026-06-09 — 수치는 회사 발표 기준)
- [10] https://www.ebsco.com/research-starters/technology/diffusion-innovations (로저스 확산이론 개관, 2026-07-24 확인)
- [11] https://arxiv.org/abs/2607.01418 (Murphy-Hill 외 2026-07-01 — Microsoft 수만 명 4개월 관찰. 동료심사 전 프리프린트, 저자들이 조사 대상 조직 소속)
- [12] https://medium.com/imweb-tech/ai와-함께하는-devops-claude-code로-생산성-10배-높이기-629a2ce68d62 (1편 2025-11-15) · https://medium.com/imweb-tech/하나의-프롬프트-세-개의-두뇌-multi-agent-cli로-인프라-운영-속도를-3배로-끌어올린-이야기-ec0a3cfab49f (4편 2026-03-21) (아임웹 — Medium 크롤링 차단으로 브라우저 직접 확인; URL이 향후 깨질 수 있어 아카이브 확보 권장. 수치 자가 보고·체감, 글 자체 Claude Code 작성 명시. 규모 잡코리아 112명(2025-12-31)·사람인 98명 교차)
- [13] https://zapier.com/blog/how-zapier-rolled-out-ai/ (Wade Foster 명의, 초판 2025-04·갱신 2026-01 — 자사 서베이 기준)
- [14] https://www.venturesquare.net/1094477 (자비스앤빌런즈 AI 위크 2026 — 기업 발표 기반 보도, 2026-06-29)
- [15] https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report · https://services.google.com/fh/files/misc/2025_dora_ai_capabilities_model.pdf (DORA 2025, 2026-07-24 확인)
- [16] https://medium.com/imweb-tech/ai-에이전트가-전사-알림을-두-번-죽였다-120일간의-실수-카탈로그와-99-981-의-가용성-3a0b70c45e4e (아임웹 3편 2026-03-01 — 사고 15건 실명 카탈로그)
- [17] https://hbr.org/2000/01/communities-of-practice-the-organizational-frontier (Wenger & Snyder, HBR 2000 — 세부 메커니즘 페이월 미확인, 2026-07-24 확인)
- [18] https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai (맥킨지 2025-11-05 — 88%/39%, 2026-07-24 확인)
- [19] https://www.gartner.com/en/newsroom/press-releases/2025-10-27-gartner-says-chros-must-become-an-enterprise-leader-of-how-work-should-change-in-the-ai-era (가트너 2025-10-27 — 재설계 부서 2배, 2026-07-24 확인)
- [20] https://kocham.org/wp-content/uploads/2026/01/산업연구원-04.pdf (KIET ISSUE PAPER, 송단비·차민영 — 기업활동조사(상용근로자 50인 이상·자본금 3억 이상, 소기업 과소 대표) 2017~2023 패널 실증. kocham.org 재게시본 — KIET 원게시처 URL 재확인 필요)
- [21] https://spiresearch.com/ps-maturity-benchmark/ (SPI Research 벤치마크 — 원문 PDF 접근 제한, 2차 요약·교차 검색 확인, 2026-07-24 확인)
- [22] https://www.theverge.com/news/657594/duolingo-ai-first-replace-contract-workers (메모 전문 전재) · https://fortune.com/2026/04/13/duolingo-ceo-luis-von-ahn-ai-usage-requirement-employee-performance-evaluations/ (철회 — Silicon Valley Girl 팟캐스트 발언의 Fortune 전재) · https://www.sec.gov/Archives/edgar/data/1562088/000162828026012494/duol-20251231.htm (규모 900명+, 10-K FY2025)
- [23] https://betakit.com/shopify-ceo-tobi-lutke-tells-employees-to-prove-ai-cant-do-the-job-before-asking-for-resources/ (메모 전재 — X 원문 2025-04-07은 로그인 월) · https://www.firstround.com/ai/shopify (Farhan Thawar 인터뷰 2025-07-15)
- [24] https://www.bloomberg.com/news/articles/2026-06-02/walmart-uber-balance-blown-ai-budgets-with-embracing-new-tech (Matthew Boyle 2026-06-02 — 페이월) · 전재 https://www.ttnews.com/articles/companies-dial-back-ai-use
- [25] https://www.oecd.org/content/dam/oecd/en/publications/reports/2025/12/ai-adoption-by-small-and-medium-sized-enterprises_9c48eae6/426399c1-en.pdf (OECD 2025-12, 62쪽 — 원문 PDF 전문 정독. 보고서 내 SME 케이스 박스 7건은 전부 익명이라 실명 근거로는 불사용)
- [26] https://www.lullabot.com/articles/how-automated-code-review-tools-reduce-pull-request-bottlenecks (David Burns 2025-09-03 — 절약치는 가정 계산임을 원문 명시)
- [27] https://incident.io/blog/shipping-faster-with-claude-code-and-git-worktrees (Rory Bain 2025-06-27 — CTO "Pete"는 원문에 성 없이 등장, Pete Hamilton(공동창업자·CTO)은 외부 확인)
- [28] https://news.ycombinator.com/item?id=47730857 (HN 2026-04-11, 작성자 Facens = iubenda 창업자 Andrea Giannangelo(GitHub 프로필로 확인) — 플러그인 https://github.com/Facens/coding-productivity 실존. +70%는 자기 측정, 스레드 내 LOC 지표 비판 병존)
- [29] https://biz.heraldcorp.com/article/10575291 (헤럴드경제 2025-09-15 — 신세계아이앤씨 스파로스 DevX; "30% 향상"은 목표치) · https://www.comworld.co.kr/news/articleView.html?idxno=51864 (컴퓨터월드 2025-11-30 기획특집 — 중견 SI 6개사 AI 전략 조망)
- [30] https://newsroom.musinsa.com/newsroom-menu/2025-1119 (무신사 자사 뉴스룸 2025-11-19) · https://www.digitaltoday.co.kr/news/articleView.html?idxno=606012
- [31] https://www.venturesquare.net/1089946 (원티드랩 데이터 볼트 — AX 상품 판매사의 자기보고 사례로 벤더 등급; "AX Day"는 사내 프로그램이 아니라 외부 대상 행사임에 유의)
- [32] https://news.ycombinator.com/item?id=46901435 (SIROC, Stefan Klumpp — HN 프로필→LinkedIn으로 신원·소속 교차 확인)
- [33] https://db.kosi.re.kr/kosbiDB/front/subjectResearchDetail?dataSequence=J240909K11&issueID=3cfaf400f2124b28b568cc66ca3876bb (KOSI 권준화, 자율연구 24-11 — 원문 PDF 확보 실패. "2.9%/9.2%" 수치는 2025-04~05 언론 보도 기준으로만 인용 가능, 원출처 조사·연도·표본 미확정)
- [34] https://kosi.re.kr/kosbiWar/front/functionDisplay?menuFrontNo=127956631713646511747837657835075316725&menuFrontURL=front/basicResearchDetail?dataSequence%3DJ260312K01 (KOSI 지역 중소기업 AI 전환 지원정책 연구, 2025-11-30 — 노민선 외(2025) 37.0%·수도권 40.4% vs 비수도권 17.9% 인용 출처, 본문 PDF 미열람)
- [35] https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003320779 (KCI, 권준화 2026 — TOE 사례연구 4개사(익명). KOSI 24-11과 동일 저자의 후속 학술화로 추정 — 독립 근거 2개로 세지 않는다)
- [36] https://www.gov.uk/government/publications/microsoft-365-copilot-pilot-dbt-evaluation-report (영국 DBT M365 Copilot 파일럿 공식 평가(2025-08-28) — 일평균 활성 21%·자기주도 2h+만 유의·"시간 절약→생산성 향상 증거 못 찾음"(참가자 체감 절약 보고는 병존 — 증거 부재이지 효과 부재의 증거 아님)) · https://www.nber.org/papers/w32966 (NBER Bick·Blandin·Deming — 업무 매일 사용 9%, 절약은 고강도 소수 집중, 2026-07-25 확인)

**초판 조사 기록 (2026-07-22 확인, 개정판 본문에서 강등·제외된 출처)**: 다음은 초판이 실행 규격의 근거로 썼으나, 성과 데이터 없는 벤더 실무 가이드이거나 미확인 수치라 개정판 본문에서 뺀 출처들이다. 조사 이력 보존을 위해 남긴다 — Dataiku 5단계 운영모델 https://www.dataiku.com/stories/blog/5-ai-operating-models-that-enable-scalable-success (벤더) · IBM IBV·두바이미래재단 ROI 36% https://www.intelligentcio.com/me/2025/07/15/caios-deliver-upto-36-higher-roi-on-enterprise-ai-ibm-dff-study/ · https://www.ibm.com/think/news/rise-chief-ai-officer (표본 미공개, plausible 처리였음) · articsledge "500인 미만 중앙집중형" https://www.articsledge.com/post/ai-center-of-excellence-coe (벤더) · aiassemblylines "가상 CoE 4~8명" https://aiassemblylines.com/post/ai-center-of-excellence (벤더) · aiassemblylines "챔피언 2.1배" https://aiassemblylines.com/post/ai-champions-program-enterprise-adoption (벤더, 방법론 비공개·미확인) · biztechmagazine 중소조직 유리론 https://biztechmagazine.com/article/2026/02/how-small-businesses-can-build-ai-centers-excellence (벤더) · GitHub 챔피언 활성화 가이드(자원 선발·주 30~60분·월간 체크인) https://github.com/resources/insights/activating-internal-ai-champions (벤더 실무 가이드 — 성과 검증 없음) · amitkoth 3단 구조·등대 팀 https://amitkoth.com/ai-champions-network-guide/ (개인 블로그) · infed 실천공동체 개관 https://infed.org/dir/welcome/jean-lave-etienne-wenger-and-communities-of-practice/ · QA 길드 적용 https://medium.com/@dneprokos/breaking-silos-with-qa-guilds-as-a-community-of-practice-9f4d85ebc6a4 (신생 관행·미검증) · 가트너 2026-04-16 데이터 투자 4배 https://www.gartner.com/en/newsroom/press-releases/2026-04-16-gartner-says-organizations-with-successful-ai-initiatives-invest-up-to-four-times-more-in-data-and-analytics-foundations (개정판 본문 미사용)
