# 06 시장 재편의 실증 — 2026년 7월, 가치는 어디서 빠지고 어디로 흐르는가

> Stage 1 — 분석 문서 (독자: 작성자 본인)
>
> **관련 문서**
> - 정본 브리프: [01 전략 브리프](./01-strategy-brief.md) · 선행: [02 모델 사업자 전략](./02-model-provider-strategy.md) · [03 포지셔닝](./03-positioning-options.md)
> - 반영처: [90 경영 브리프](./90-exec-brief.md) §3

2026년 7월 현재, AI 모델 서비스의 런칭 러시가 실제로 시장 가격을 움직이고 있다. 이 문서는 ① 전통 솔루션 기업의 가치 조정, ② 모델 서비스의 카테고리 흡수, ③ 빈자리를 메우는 신규 진입자, ④ 새로운 수요·공급 구조를 실증 데이터로 기록한다. 조사 방법: 축별 병렬 웹 리서치(12에이전트) → 통합 → 핵심 주장 16건 적대적 검증(confirmed 12 · plausible 1 · refuted 3 — 반증된 수치는 본문에서 교정치로 대체). 확인일 2026-07-19. 주가·시황 수치는 변동성이 크므로 인용 시점을 반드시 병기할 것.

**핵심 판단 네 줄:**

1. 전통 솔루션 기업의 가치 하락은 실재하며 대규모다 — 단 그 형태는 실적 붕괴가 아니라 **"실적이 견조한데도 시장이 미래 성장 서사를 철회하는 멀티플 디레이팅"**이고, 전면 붕괴가 아닌 극단적 양극화다.
2. 흡수는 시작됐지만 **대체 속도는 서사보다 느리다** — 재편 초입 + 미래 가치의 선반영으로 읽어야 한다.
3. 빈자리는 개발도구·버티컬 AI·AI 롤업의 세 경로로, '수년'이 아니라 '분기' 단위 속도로 채워지고 있다.
4. 인력 시장은 '수요 소멸'이 아니라 **'주니어 배제형 역량 재편'** — 국내 SI 단가는 오히려 3년 연속 상승 중이다.

---

## 1. 사스포칼립스 — 가치 조정의 실증

**셀오프.** 2026년 1월 28일~2월 4일, 6거래일 만에 글로벌 소프트웨어·서비스주 시가총액 약 1조 달러가 증발했다(WSJ의 1.6조 달러 집계는 2월 하순까지 약 1개월 누적치) [1][2]. 발단은 Anthropic Claude Cowork(1.12 출시)발 AI 대체 우려였고, 직접 트리거는 2월 2~3일의 역할별 엔터프라이즈 플러그인 발표였다 — 첫 세션에만 약 2,850억 달러가 빠졌다("SaaSpocalypse") [3][4].

**멀티플 압축 — 미래 가치 소진의 정량 증거.** 2026년 7월 중순 기준 상장 SaaS 중위 EV/NTM 매출 멀티플은 3.7배(저성장 2.9배)로 압축됐고, 고성장(+22%↑) 기업만 19.8배를 유지한다 [5]. 섹터는 2025년 11월 고점 대비 40% 하락(10년래 최대) 후 4월 10일 저점에서 38% 반등했지만, **회복 시총의 약 80%를 상위 10개사가 차지**했다 — 저성장 전통 SaaS의 미래 가치는 회복에서 배제됐다 [6].

**실적이 좋아도 빠진다 — 디레이팅의 결정적 증거.** 세일즈포스는 Q1 FY27에서 매출 111.3억 달러(+13%), Agentforce ARR 12억 달러(+205%), 가이던스 상향의 기록적 실적을 냈다. 그런데 주가는 2024년 12월 고점 대비 -53.7%(7/17 기준), 선행 PER 12.3배다 [7][8]. ServiceNow(+22%)·HubSpot(+21%)·Workday(+13%)도 두 자릿수 성장에도 각각 YTD -32%, 고점 대비 -60%, YTD -33%다 [9]. 하락의 실체는 매출 붕괴가 아니라 **"AI가 미래 성장을 잠식한다"는 서사에 의한 멀티플 압축**이다.

**시간과금형이 가장 심하게 맞았다 — 우리 업태와 가장 가까운 영역.** 액센츄어는 6월 18일 가이던스 소폭 하향(3~5%→3~4%)에 하루 -18% 폭락, 2017년 이래 최저, PER 11.5배를 기록했고, 다음날 인도 IT주 시총 약 2조 루피 증발로 전이됐다 [10]. 시간당 과금형 커스텀 개발사 EPAM(52주 -47%)·Globant(-62%)·Cognizant(PER 9.7배)가 최대 타격을 받았다 [10]. IBM도 7월 중순 메인프레임 프로핏 워닝에 하루 25% 이상 급락했다는 보도가 있다(개별 검증 미실시) [11].

**직접 대체 붕괴의 극단 사례.** Chegg 시총은 2021년 44.5억 달러에서 2026년 7월 9,100만 달러로 약 -98%, Stack Overflow 월간 신규 질문은 2009년 수준으로 붕괴했다 [12][13].

## 2. 모델 서비스의 카테고리 흡수 — 런칭 러시와 지출 이동

**공급 측 런칭 러시 (2025.7~2026.7).** OpenAI는 DevDay(2025.10)에서 AgentKit·Apps SDK·Codex GA를 동시 발표하고 2026.7 오피스 자동화 제품 "ChatGPT Work"(기본 무료)로 직진입했다. Anthropic은 Cowork(2026.1)를 모바일·웹으로 확장했고, Google은 Gemini Enterprise(2025.10)로 Salesforce·SAP 데이터 위에 노코드 에이전트 계층을 얹는 전략을 공식화했다. M365 Copilot 유료 좌석은 분기당 약 500만씩 늘어 2,000만에 도달했다 [14][15].

**수요 측 지출 이동.** 미국 기업 생성형 AI 지출은 2025년 370억 달러로 전년 대비 약 3배(Menlo 재조정 기준선 기준 3.2배, 원발표 기준선로는 약 2.7배), **활용 사례의 76%가 자체 구축이 아닌 외부 구매**다(2024년은 반반 → 1년 만에 역전) [16]. LLM API 지출은 2025년 상반기 6개월 만에 35억→84억 달러로 2배가 됐고 [17], AI 예산은 실험 예산(25%→7%)에서 정규 IT 예산으로 이관돼 기존 SW 항목과 직접 경쟁하기 시작했다 [18].

**우리 카테고리에 대한 공식 전망.** Gartner는 2030년까지 기업 애플리케이션 SW 지출의 약 20%, **최대 2,340억 달러가 에이전틱 AI에 노출(agentic arbitrage at risk)**됐다고 발표했다(2026.7.1) [19]. 주의: "대체"가 아니라 "재배분 위험 노출"이며, ERP·SCM은 이 범주에 속하지만 MES는 통상 제조운영 SW로 별도 분류라 직접 적용은 해석상 확장이다. 수요 감소의 내부 실증으로 Benioff는 AI 도입으로 자사 고객지원 인력을 9,000→5,000명으로 줄였다고 직접 밝혔다 [20].

## 3. 반대 증거 — 대체는 서사보다 느리다

- **침투율**: M365 상용 4.5억 좌석 중 Copilot 유료 전환은 약 4.4%(2,000만)에 불과하다 [15].
- **예산**: RBC CIO 서베이(2026.6, 117명)는 "SaaS 예산의 대규모 AI 이전은 관찰되지 않음 — AI 지출의 91~100%가 잠식이 아닌 신규 편성"이라고 결론냈고("no SaaSpocalypse"), Gartner도 2026년 SW 총지출을 +14.7% 성장한 1.43조 달러로 전망한다. **파이는 축소가 아니라 재배분 중이다** [21][22].
- **정정 사례**: Klarna의 "AI로 Salesforce·Workday 대체"는 실제로는 다른 SaaS로의 교체였고, 품질 저하로 인간 상담원을 재채용했다 [23].
- **인과 유의**: SaaS 성장률 중앙값은 AI 쇼크 전인 2021~2025년에 이미 30%→12%로 꺾여 있었다. AI는 폭락의 단독 원인이 아니라 촉매다 [24].
- **회복 진행**: 7월 중순 기준 IGV는 4월 저점 대비 +24% 회복했고, 2월 하순 Anthropic-Slack·Intuit 제휴 발표에 SW주가 반등하는 등 서사가 "종말"에서 "공생"으로 이동하는 조짐도 있다 [25].

### 3-1. 느린 이유의 해부 — 능력 곡선과 가치 실현 곡선의 비대칭

> 후속 수정 173에서 백포트. 분석 원문은 [13 세 가지 함정 §2](./13-three-pitfalls.md)이며, 아래 [58]~[61]은 **이 문서 자체의 각주 번호 체계**다(13의 번호와 무관 — 13에서는 같은 근거가 [13]~[19]·[24]·[48][49]에 해당). [58]~[60]은 13 §2에서 이미 검증된 근거이고, **[61]은 같은 수정에서 새로 확보한 근거**(뒤처짐의 대가 — 로봇·AI 도입 격차의 기업 단위 실증)다. story.html 3장 각주 `r6-59`~`r6-62`·`r6-64`와 동일 출처.

**능력 곡선은 가파르다.** AI가 50% 확률로 완수하는 과업의 인간 소요 시간은 2019년 이래 약 7개월마다 2배가 돼 왔고, 2024년 이후 가속 가능성까지 보고됐다(METR, NeurIPS 2025 채택 — 저자들이 외삽·외적 타당도 한계를 스스로 명시) [58]. **도입 속도도 역사상 가장 빠른 축이다** — 생성형 AI는 3년 만에 인구 53%가 도입해 PC·인터넷보다 빨랐고, 설문 조직의 88%가 도입했다(AI Index 2026) [59].

**즉 "활용 곡선이 완만하다"는 진술은 도입률 기준으로는 성립하지 않는다.** 완만한 것은 도입이 아니라 **가치 실현·업무 재설계**다 — 88% 도입에 EBIT 효과 보고 39%라는 대비가 그것이고([12 결정 4]가 이미 인용), 모델 능력의 실제 범위는 써봐야 드러나며("능력 과잉(capabilities overhang)"), Microsoft CEO Nadella는 지식노동 에이전트 도입의 병목을 묻는 질문에 "진짜 문제는 변화관리 또는 프로세스 변화"라고 답했다(AI 판매자 발언임을 감안) [60].

**"병목은 흡수다"라는 단정에는 반론을 병기한다** — 신뢰성 병목이 실명으로 존재한다. 같은 METR 측정에서 인간 4분 이하 과업의 성공률은 거의 100%이지만 4시간 초과 과업은 10% 미만이고, 80% 신뢰 기준 지평은 50% 기준의 1/4~1/6이다(2025-03 시점 — 같은 출처가 빠른 개선 추세도 함께 보고) [58]. CMU 시뮬레이션 회사 실험에서는 어떤 에이전트도 과업 과반을 완수하지 못했고, Karpathy는 "인지적으로 부족하고 아직 작동하지 않는다 — '에이전트의 해'가 아니라 에이전트의 10년"이라고 말했다 [60].

**우리 전략에는 어느 쪽이든 유리하다**: 흡수가 병목이면 정착 노하우가 팔리고, 신뢰성이 병목이면 검증 노하우가 팔린다. 둘 다 병목이라는 사실 자체가 [03] 수정 가설의 논거를 강화한다.

**뒤처짐의 대가 — 어디까지 확인됐는가.** 격차 바깥에 머무는 것의 대가는 앞선 기술 세대의 제조업 실증이 일부 알려준다. 스페인 제조업 27년 패널(1990~2016)에서 로봇을 도입한 기업은 4년 내 산출 +20~25%·노동비용 비중 -5~7%p·순고용 +10%를 기록한 반면, 미도입 기업에서는 상당한 고용 손실과 함께 미도입→도입 기업으로의 생산성 향상형 노동 재배치가 관측됐다(Economic Journal 2021) [61]. AI에서도 방향은 같다 — AI에 투자한 기업은 매출·고용·기업가치 성장이 높고 경로는 제품 혁신이며, 그 성장은 대기업에 집중되어 산업 집중도 상승과 연관된다(Journal of Financial Economics 2024) [61]. **단 이 둘로 "도태"를 말할 수는 없다** — 앞의 것은 로봇이라는 자본재 도입이고 뒤의 것은 성장 격차의 측정이며, AI 도입 지체가 실제 퇴출·폐업으로 이어졌다는 직접 실증은 확보되지 않았다. 현재 자료 세트에서 도태의 유일한 실증은 Chegg이고 그것은 B2C 한정이다([13 §4]).

## 4. 빈자리를 메우는 자들

**개발도구 — 사상 최고 속도.** Cursor는 ARR 100만→5억 달러(2025.6 공식) 사상 최고 속도 SaaS로, 2025.11 기업가치 293억 달러, 2026년 연환산 30억~40억 달러(출처별 편차), Fortune 500의 64%가 고객이며, 2026.6 SpaceX가 600억 달러 인수 계약을 발표했다(Q3 종결 예정) [26]. Lovable은 직원 146명으로 연환산 5억 달러(2026.6), Replit은 ARR 280만→1.5억 달러를 기록했다 [27].

**버티컬 AI — 전문서비스 영역 잠식.** 법률 Harvey(ARR 3억 달러, 기업가치 110억), 의료 OpenEvidence(120억), CX Sierra(성과 과금, ARR 1.5억, 기업가치 150억대 — ARR 대비 약 100배의 극단적 배수) [28]. 같은 날의 대비가 상징적이다: 2026.6.30 콜센터(BPO) 주식은 "AI가 이들을 투자 불가(uninvestible)로 만든다"는 애널리스트 발언과 함께 급락했다(Concentrix 종가 -11%, 장중 -25%) [29]. Palantir는 SI·컨설팅이 하던 데이터 통합·공정 최적화를 제품으로 팔아 1분기 매출 +85%를 기록했고 [30], 제조에선 Augury가 설비정비 용역을 구독형 SW로 대체하며 성장 중이다 [31].

**AI 롤업 — 서비스업 인수 후 재구축.** Thrive 후원 Crete는 5억 달러+로 회계법인들을 인수해 AI로 재구축 중이고, General Catalyst는 약 15억 달러로 롤업 비히클 12개를 세웠으며, Long Lake는 아멕스 GBT를 63억 달러에 인수하기로 했다 [32]. 자본은 극단적으로 집중되고 있다: 2025년 글로벌 벤처투자 4,250억 달러 중 AI가 약 50%(2,110억 달러) [33].

**한국 — 공모시장의 동조와 과열 경고.** 업스테이지는 국내 생성형 AI 최초 IPO로 기업가치 3.5조~5조 원을 추진하나 2025년 매출 248억 원·영업손실 305억 원으로 PSR 140~200배의 갭이 있다 [34]. 마키나락스는 상장 첫날 공모가(1만 5천 원) 4배("따따블", 6만 원) 후 고점(약 8만 3,600원) 대비 급락했으나, 6월 중순 기준 2만~2만 2천 원대로 **공모가의 1.3~1.5배 수준까지만** 되돌렸다(재확인 결과 "공모가 부근으로 회귀"는 과장 — 실제로는 공모가보다 여전히 30%대 높은 수준이었음을 확인해 정정) — 기대 선반영의 위험을 보여줬다 [35]. 뤼튼은 매출 471억 원(약 15배 성장)에 영업손실 588억 원이다 [36].

**신규 진입자의 취약점(반대 증거).** Cursor는 2026년 4월에야 소폭의 매출총이익 흑자, Bolt.new 마진율은 약 40%로 전통 SW(70~80%)에 미달한다 [37]. Windsurf 사례도 재확인 결과 애초 서술("해체")이 부정확했음이 드러났다 — 2025년 6월 Anthropic의 API 차단 직후 OpenAI 인수가 무산되고 독립 기업으로서는 쪼개졌지만, 제품 자체는 Cognition 아래 'Devin Desktop'으로 존속하며 2026년 2월 한때 실사용 랭킹 1위, 2026년 7월 기준으로는 신규 진입자 OpenCode·Cursor·Claude Code에 밀려 4위다([02 §4] 참고). 정확한 교훈은 "고속 ARR이 가치의 지속성을 보장하지 않는다"가 아니라 **"API 의존은 위기 국면의 협상력을 없애고, 이 시장의 순위 자체가 5개월 단위로 뒤집힐 만큼 유동적"**이라는 것이다. Thomson Reuters는 2월 CoCounsel 100만 사용자로 급등했다는 부분은 확인되나(주가 +11%, 2009년 이후 최대 상승폭) [38], "7월 현재 고점 대비 절반 이하로 하락"은 별도의 7월 시점 근거가 필요해 재확인 결과 기존 인용만으로는 뒷받침되지 않는다(다만 방향 자체는 별도 확인한 최근 주가 흐름과 대체로 일치 — YoY 약 -51%, 최근 1개월 약 -27% 하락). "AI 흡수 인컴번트" 패턴도 지속성은 검증 중이라는 결론은 유지한다.

## 5. 새로운 수요·공급 구조

**인력 시장 — 주니어 배제형 양극화.** 미국 SW 개발 구인 공고는 팬데믹 직전 대비 -25~27% 기저에 있으나, Claude Code 출시(2025.2) 시점 이후로는 +15~18% 반등했다(전체 공고 -7%와 대조; 시간적 서술이며 인과 입증은 아님). 문제는 회복의 구성이다 — **증가분의 71%가 시니어, 37%가 AI 명시 직함**이다 [39]. 스탠퍼드 연구는 AI 노출 직군의 22~25세 고용이 약 16% 상대 감소했음을 보였고 [40], 한국도 주요 상장 IT기업 11곳의 20대 신규채용이 2년 새 43% 급감했다 [41].

**단가는 붕괴가 아니라 상승(반대 증거).** KOSA SW기술자 일평균임금은 2024년 적용분 +8.25%, 2025년 적용분 +4.2%(396,307원), 2026년 적용분 +4.7%(414,762원)로 **3년 연속 상승** 중이다. 최고 인상률 직군은 IT품질관리자(+14.5%)·IT테스터(+14.1%)·IT감리(+14.0%)다(재확인 결과 기존 서술 "IT컨설턴트(+10.9%)·ITPM(+10.8%)이 최고 인상률"은 오류로 확인돼 정정 — 두 직군의 인상률 수치 자체는 맞지만 최고는 아니었다). 방향성(기획·관리 직무의 단가 부각)은 유지된다 [42]. 위시켓 분석도 시니어 단가 상승·미드급 정체를 보인다 [43].

**과금 구조 — 좌석에서 사용량·성과로, 단 아직 실험 단계.** Salesforce는 Agentforce 과금을 18개월간 3번 바꿨고(대화당→액션당→사용자당 병행), Intercom Fin은 해결 건당 $0.99, Sierra는 성과 과금으로 성장했다 [44]. 반면 a16z 조사에서 CIO들은 성과 귀속 불명확을 이유로 사용량 과금을 선호했고 [18], Gartner는 **에이전틱 AI 프로젝트의 40% 이상이 2027년 말까지 취소**될 것이며 진짜 에이전트 역량 보유 벤더는 수천 중 약 130개뿐이라고 경고했다 [45].

**한국 공공 조달의 재편.** 2026년 공공 SW·ICT 수요예보 6조 4,737억 원 중 AI 예산은 3,903억 원으로 전년 대비 +37% 급증했고, 조달청은 디지털서비스몰 생성AI 서비스 지정·MAS 개편·발주자용 AI 탐색 포털(코나비)로 구독형 AI 조달의 진입장벽을 낮췄다 [46].

**공급 재편 — 피라미드 해체와 역량 교체.** TCS는 1.2만 명 감원(중간·시니어 관리직 중심, CEO는 "AI가 아닌 스킬 미스매치" 부인), 액센츄어는 8.65억 달러 구조조정으로 3개월간 1.1만 명+ 감원하며 "AI 재교육 불가 인력 퇴출"을 공언했다 — 동시에 FY25 GenAI 수주 59억 달러(2배)·AI 매출 27억 달러(3배)를 기록했다(총수주 806억 달러는 전년 대비 -1%로, "사상 최대"는 FY24의 812억) [47]. FDE 기본급 중간값은 18.7만 달러(OpenAI 최대 38.5만)로 치솟았고 [48], 국내 대형 SI는 퇴출 대신 전 직원 AX 재교육 노선을 택했다 [49].

## 6. 국내 시장의 양면 — 글로벌과 반대 방향의 양극화

- **대형 SI는 'AI 피해자'가 아니라 'AI 인프라 수혜자'로 리레이팅됐다.** 현대오토에버는 5월 상한가와 함께 IT서비스 시총 1위에 올랐고(이후 고점 대비 -63% 조정), LG CNS는 1분기 영업익 942억 원(+19.4%)으로 삼성SDS를 사상 처음 추월했으며 AI·클라우드가 매출의 58%다 [50]. AX 수요가 SI 실적을 실제로 견인하고 있다.
- **전통 패키지 SW는 글로벌과 동일한 소진 패턴이다.** KOSPI 강세장에서 한글과컴퓨터·웹케시가 하락했다는 방향성은 확인되나, 정확한 하락폭("-31%"·"-76%")의 1차 출처는 재확인 결과 확보하지 못했다 — 다른 조사에서는 한컴 약 -30.65%(단, 2025년 영업이익은 -10%로 오히려 감소해 "역대 최대 실적"은 매출 기준일 가능성이 있음), 웹케시 52주 기준 약 -68.7%(다년 고점 대비로만 -76%대가 성립)로 나타나 완전히 다른 조건에서 도출된 수치일 수 있다 — 인용 전 재확인 필요 [51]. 더존비즈온은 AI 내재화로 2025년 매출 4,463억 원(+10.9%)·영업이익 1,277억 원(+45%)의 역대 최대 실적을 냈다(재확인 결과 "3분기 영업이익 +73%"는 분기 수치이고 연간 기준은 +45%임을 확인해 구분 표기). EQT의 인수 규모는 재확인 결과 지배지분 인수 약 1.3조 원 + 공개매수(주당 12만 원)로 확인되며, "총 3조 원 이상"이라는 기존 서술은 근거를 확보하지 못해 재확인 필요로 남긴다 — 상장시장 퇴장인 동시에 글로벌 PE가 ERP 자산 가치를 인정한 양면적 사례라는 결론 자체는 유지된다 [52].
- **관문은 열렸고 핵심 고객층은 공백이다.** 삼성전자는 2026.6 OpenAI·Google·Anthropic 기업용을 동시 도입했고(OpenAI 기준 최대 규모 고객), Anthropic 서울사무소 개소와 함께 삼성SDS·LG 도입이 이어졌다 [53]. 그러나 국내 제조기업의 82.3%는 여전히 AI 미활용이며 대기업(49.2%) 대 중소기업(4.2%) 격차가 극심하다 [54] — 대기업 관문이 열릴수록, 도입을 대행할 공급자가 없는 중견·중소 제조의 공백이 선명해진다.
- **리스크**: 7월 16일 코스피는 금리와 'AI 데이터센터 프로젝트 취소·지연' 보고서로 -6.37% 급락했다 [55]. AI 수혜 서사 자체가 거품론 국면에 있으므로, 이 문서의 증거를 쓸 때는 변동성 리스크를 반드시 병기한다.
- **그 거품론의 실체 — Capex 회수 논쟁**(후속 수정 173에서 1차 확인해 추가). 논쟁의 기준점은 Sequoia David Cahn(2024-06-20)의 추정이다: Capex를 정당화하는 데 필요한 연 매출이 2023-09 추정의 $200B에서 $600B로 올라갔고, 실제 매출과의 갭은 $125B에서 $500B가 된다 — 단 산식은 "엔비디아 런레이트 매출 예상치 ×2(데이터센터 총원가) ×2(50% 매출총이익)"의 봉투 뒷면 계산이며 저자가 AI 투자자다 [56]. 그 위에서 **회의론과 옹호론이 실명으로 병립한다** — 회의론은 Dalio("버블 초기 단계", 단 터지는 계기는 현금 압박이라며 임박은 부정)와 Deutsche Bank(2025-09, AI capex가 미국을 침체 밖으로 붙들고 있으나 지출이 포물선형으로 계속 가속해야만 지탱되므로 지속 불가), 옹호론은 Powell(2025-10-29 FOMC 기자회견, "고평가된 기업들이 실제로 이익을 낸다 — 닷컴 때는 기업이라기보다 아이디어였다")과 Goldman(하이퍼스케일러의 제약은 현금흐름·재무여력이 아니라 공급 병목·투자자 수용도)이다 [57]. **주의 — 흔한 오분류**: Dimon은 회의론자가 아니다. "AI 자체는 실재한다", "AI를 버블로 볼 수는 없다, 그중 일부가 버블일 수는 있어도"라고 명시하며 우려를 자산가격 일반으로 한정했다(2025-10-14) [57]. Morgan Stanley는 버블 경고와 대규모 capex 전망을 동시에 내놓아 어느 쪽에도 세울 수 없다. 개별 은행의 금액 전망치는 자체 추정이므로 확정 수치로 인용하지 않는다.
- **우리 전략에 주는 함의**: 이 논쟁의 결말은 우리가 통제할 수 없고, 우리 사업의 병목도 아니다. 공급 쪽 회수 여부와 무관하게 고객 쪽의 흡수 지체는 그대로 남고, 오히려 거품론 국면일수록 고객은 "큰 투자" 대신 "검증된 작은 범위"를 원한다 — 진단·동반 구축·운영 구독의 3단 구조가 그 요구에 맞는 형태라는 뜻이다([04 §4]).

## 7. 종합 — 우리 전략에 주는 함의

1. **시장은 '공수·판매형' 모델의 미래를 할인하고 있다.** 시간과금 커스텀 개발(EPAM·Globant·Cognizant)과 실적 좋은 좌석 과금 SaaS가 나란히 디레이팅됐다. 이것은 [03](./03-positioning-options.md)의 수정 가설("노하우 앞세운 동반 구축 + 자산 축적")의 시급성을 시장 가격이 확인해 준 것이다. R2(인력 선형성 리스크)의 방증이기도 하다.
2. **같은 업종 안에서도 포지셔닝이 프리미엄을 가른다.** AI 전환에 올라탄 기업(국내 대형 SI, Coforge PER 34배, SAP 클라우드 업셀)은 프리미엄을 받고, 판매형·시간과금형에 머문 기업은 실적이 좋아도 할인당한다. "무엇을 파는 회사로 보이는가"가 기업 가치를 결정하는 국면이다.
3. **대체 속도는 서사보다 느리다 — 전환 창구는 열려 있다.** Copilot 4.4%, AI 예산의 신규 편성 우세, SW 지출 +14.7% 성장. [03 §1]의 대체 장벽(기간계)과 결합하면, 지금은 "붕괴 직전"이 아니라 **재편 초입에 자리를 잡을 수 있는 창구**다. 단 Gartner의 40% 취소 전망이 경고하듯 과속도 실패한다 — 게이트 기반 실행 플레이북(별도 작성 예정)이 답이다.
4. **Gartner $234B 노출은 양날이다.** 우리 제품 카테고리(ERP·SCM 인접)의 장기 재배분 위험인 동시에, 고객사들이 에이전틱 전환 동반자를 찾게 될 수요의 근거다. 우리가 전환을 대행하는 쪽에 서면 위험이 시장이 된다.
5. **인력 전략 함의**: 주니어 대량 투입 모델의 수익성이 구조적으로 약화되고 시니어+AI 도구 조합의 가치가 상승 중이다. 내부 AI 도구 도입([05 §3-2])은 복지가 아니라 원가 구조 대응이다.

---

## 참고 자료

확인일 2026-07-19. 주가·시황은 이날 기준이며 변동성이 크다. 적대적 검증에서 반증된 수치(액센츄어 "사상 최대 수주", MIT "3배", KOSA 연도 귀속, WSJ "1주 1.6조")는 본문에서 교정치로 대체했다. 일부 항목은 뉴스 검색 경유 확인으로 1차 링크 재확인이 필요하다. **2026-07-22 전면 재검증(에이전트 factcheck-06, 55건 중 47건 개별 확인)**: [42] KOSA 최고 인상률 직군 오류 정정, [35] 마키나락스 "공모가 부근 회귀" 과장 정정, [51] 한글과컴퓨터·웹케시 하락폭 1차 출처 미확보로 재확인 필요 표시, [52] 더존 EQT 인수 규모("3조 원 이상")·분기/연간 영업이익 수치 혼동 정정, [38] Thomson Reuters 7월 하락 부분 별도 출처 필요 표시, Windsurf 관련 서술은 이미 앞서 교정됨. 나머지 8건([2][3][11][14][18][24][25][49])은 저위험으로 판단해 개별 검증 보류.

1. https://www.reuters.com/business/media-telecom/global-software-stocks-hit-by-anthropic-wake-up-call-ai-disruption-2026-02-04/
2. https://www.wsj.com/finance/stocks/the-1-6-trillion-meltdown-that-swept-through-software-stocks-86c8b3a2
3. https://www.bloomberg.com/news/articles/2026-02-04/what-s-behind-the-saaspocalypse-plunge-in-software-stocks
4. https://www.cnn.com/2026/02/04/investing/us-stocks-anthropic-software
5. https://cloudedjudgement.substack.com/p/clouded-judgement-71726-open-weights
6. https://meritech.substack.com/p/2026-saas-rebound
7. https://www.businesswire.com/news/home/20260527647903/en/Salesforce-Delivers-Record-First-Quarter-Fiscal-2027-Results
8. https://stockanalysis.com/stocks/crm/
9. https://stockanalysis.com/stocks/now/ · https://stockanalysis.com/stocks/hubs/ · https://stockanalysis.com/stocks/wday/
10. https://newsroom.accenture.com/news/2026/accenture-reports-third-quarter-fiscal-2026-results · https://stockanalysis.com/stocks/ACN/ · https://stockanalysis.com/stocks/EPAM/ · https://stockanalysis.com/stocks/GLOB/ · https://stockanalysis.com/stocks/CTSH/
11. https://stockanalysis.com/stocks/IBM/ (7월 급락 보도 — 개별 검증 미실시)
12. https://stockanalysis.com/stocks/chgg/market-cap/
13. https://blog.pragmaticengineer.com/stack-overflow-is-almost-dead/
14. https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise
15. https://www.nojitter.com/ai-automation/microsoft-365-copilot-hits-20-million-paid-seats
16. https://menlovc.com/perspective/2025-the-state-of-generative-ai-in-the-enterprise/
17. https://menlovc.com/perspective/2025-mid-year-llm-market-update/
18. https://a16z.com/ai-enterprise-2025/
19. https://www.gartner.com/en/newsroom/press-releases/2026-07-01-gartner-says-us-dollars-234-billion-in-enterprise-application-software-spend-is-at-risk-from-agentic-artificial-intelligence
20. https://fortune.com/2025/09/02/salesforce-ceo-billionaire-marc-benioff-ai-agents-jobs-layoffs-customer-service-sales/
21. https://www.businessinsider.com/enterprise-ai-spending-grows-openai-leads-rbc-reveals-2026-6
22. https://seekingalpha.com/news/4546811-gartner-forecasts-108-it-spending-growth-in-2026-software-trimmed-to-147
23. https://www.cxtoday.com/crm/klarna-didnt-replace-salesforce-it-replaced-them-with-alternative-saas-apps/
24. https://saassentinel.com/2026/07/03/saaspocalypse-2026-what-happened-to-saas-and-where-the-market-stands-now/ (블로그 — 지수·P/E 수치는 검증 실패, 성장률 추이만 참고)
25. https://www.cnn.com/2026/02/24/tech/anthropic-claude-plugins-office-jobs
26. https://cursor.com/blog/series-c · https://cursor.com/blog/series-d · https://news.crunchbase.com/venture/global-startup-exits-ipo-ma-soar-ai-q2-h1-2026/
27. https://techcrunch.com/tag/lovable/ · https://techcrunch.com/tag/replit/
28. https://www.cnbc.com/2026/03/25/legal-ai-startup-harvey-raises-200-million-at-11-billion-valuation.html · https://techcrunch.com/2026/01/21/openevidence-hits-12b-valuation-with-new-round-led-by-thrive-dst/ · https://techcrunch.com/2026/05/04/sierra-raises-950m-as-the-race-to-own-enterprise-ai-gets-serious/
29. https://finance.yahoo.com/technology/ai/articles/call-center-stocks-fall-worry-111631312.html
30. https://www.businesswire.com/news/home/20260503338048/en/
31. https://techcrunch.com/2025/02/19/augury-raises-73m-on-a-1b-valuation-for-ai-to-detect-malfunctions-in-factory-machines/
32. https://www.reuters.com/business/thrive-backed-accounting-firm-crete-spend-500-million-ai-roll-up-2025-06-04/ · https://www.cnbc.com/2026/06/08/silicon-valleys-new-buyout-playbook-is-hitting-wall-street.html · https://www.reuters.com/legal/transactional/long-lake-buy-amex-corporate-travel-platform-63-billion-2026-05-04/
33. https://news.crunchbase.com/venture/funding-data-third-largest-year-2025/
34. https://www.thebell.co.kr/front/newsview.asp?key=202601281610348400108466 · https://v.daum.net/v/20260715135507808
35. https://v.daum.net/v/20260520090708847
36. https://www.aitimes.com/news/articleView.html?idxno=209211
37. https://www.sacra.com/c/bolt-new/
38. https://www.marketwatch.com/story/thomson-reuters-climbs-as-cocounsel-hits-1-million-users-amid-ai-driven-fears-7cfc3647
39. https://www.hiringlab.org/2026/07/08/ai-and-job-postings-from-destruction-to-creation/
40. https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/
41. https://v.daum.net/v/20260716043319147
42. https://www.sw.or.kr/site/sw/ex/board/View.do?cbIdx=304&bcIdx=64717 · https://www.sw.or.kr/site/sw/ex/board/View.do?cbIdx=304&bcIdx=61152
43. https://yozm.wishket.com/magazine/detail/3328/
44. https://www.saastr.com/salesforce-now-has-3-pricing-models-for-agentforce-and-maybe-right-now-thats-the-way-to-do-it/ · https://fin.ai/pricing/
45. https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027
46. https://www.itdaily.kr/news/articleView.html?idxno=238683 · https://www.etnews.com/20251204000215 · https://www.etnews.com/20260709000246
47. https://www.sec.gov/Archives/edgar/data/1467373/000146737325000213/q4fy25earnings8-kexhibit.htm · https://www.cnbc.com/2025/09/26/accenture-plans-on-exiting-staff-who-cant-be-reskilled-on-ai.html · https://indianexpress.com/article/business/tcs-layoffs-tata-consultancy-services-to-cut-12000-jobs-fy26-ai-10153074/
48. https://fdepulse.com/salaries/
49. https://v.daum.net/v/20260612060211706
50. https://n.news.naver.com/mnews/article/030/0003427140 · https://n.news.naver.com/mnews/article/031/0001026304
51. https://n.news.naver.com/mnews/article/016/0002603992 · https://n.news.naver.com/mnews/article/421/0008871280
52. https://n.news.naver.com/mnews/article/008/0005349346 · https://stockanalysis.com/quote/krx/012510/financials/
53. https://www.hankookilbo.com/news/article/A2025111815050000007 (대한상의) · 삼성전자 3사 도입: 이데일리·한국경제 2026.06.22 보도 (1차 링크 재확인 필요)
54. https://www.yna.co.kr/view/AKR20251118022800003
55. https://n.news.naver.com/mnews/article/009/0005708633
56. https://www.sequoiacap.com/article/ais-600b-question/ (Sequoia David Cahn 2024-06-20 — "AI's $200B question is now AI's $600B question", "The $125B hole is now going to become a $500B hole". 1차 원문 대조 완료, 확인일 2026-07-25. 산식은 엔비디아 런레이트 예상치 ×2 ×2의 봉투 뒷면 추정이며 AI 투자자 이해관계·2024년 중반 수치)
57. https://finance.yahoo.com/news/ai-boom-early-bubble-phase-162430527.html (Dalio — AI 붐 "버블 초기 단계") · https://finance.yahoo.com/news/ai-boom-unsustainable-unless-tech-105907536.html (Deutsche Bank 2025-09 리서치 노트 — "포물선형" 지출 없이는 지속 불가. 같은 보도에 병기된 Bain & Co의 매출 부족 $800B 추정은 별개 기관 추정으로 별도 확인 대상) · https://www.cnbc.com/2025/10/29/powell-says-ai-different-from-dotcom-major-source-gdp-growth.html (Powell 2025-10-29 FOMC 기자회견) · https://www.fortune.com/2025/10/14/jamie-dimon-ai-bubble-territory-high-asset-prices-jpmorgan (Dimon 2025-10-14 Fortune MPW 서밋 — "AI itself is real", "You can't look at AI as a bubble") · https://www.goldmansachs.com/insights/articles/why-ai-companies-may-invest-more-than-500-billion-in-2026 (Goldman — 하이퍼스케일러 capex의 제약은 현금흐름이 아니라 공급 병목·투자자 수용도) (실명 스탠스 1차 확인, 확인일 2026-07-25 — 상세 판정은 [13 §2](./13-three-pitfalls.md))
58. https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/ · https://arxiv.org/abs/2503.14499 (METR — AI가 50% 확률로 완수하는 과업의 인간 소요 시간이 2019년 이래 약 7개월마다 2배(2024년 이후 가속 가능성 명시, NeurIPS 2025 채택). 같은 자료의 신뢰도 절벽: 인간 4분 이하 과업 성공률 ~100% vs 4시간 초과 10% 미만, 80% 신뢰 기준 지평은 50% 기준의 1/4~1/6. 외삽·외적 타당도 한계를 저자 스스로 명시)
59. https://hai.stanford.edu/ai-index/2026-ai-index-report (Stanford HAI AI Index 2026 — 생성형 AI 3년 만에 인구 53% 도입(PC·인터넷보다 빠름), 설문 조직 88% 도입(2025), SWE-bench Verified 1년 만에 60%→100% 부근·OSWorld 12%→약 66%(여전히 약 1/3 실패))
60. https://jack-clark.net/2022/11/28/import-ai-310-alphazero-learned-chess-like-humans-learn-chess-capability-emergence-in-language-models-demoscene-ai/ · https://www.dwarkesh.com/p/satya-nadella · https://www.dwarkesh.com/p/andrej-karpathy · https://arxiv.org/abs/2412.14161 (capabilities overhang(Jack Clark, Anthropic 공동창업자 — 모델 판매자 이해관계 유의); Nadella 2025-02-19 — "The real issue is change management or process change", AGI 이정표는 "nonsensical benchmark hacking to me"(AI 판매자 발언 감안); 신뢰성 병목 반론 — Karpathy 2025-10-17 "They're cognitively lacking and it's just not working"·"decade of agents", CMU TheAgentCompany 어떤 에이전트도 과업 과반 미완수)
61. https://www.ifo.de/en/cesifo/publications/2019/working-paper/robots-and-firms · https://ideas.repec.org/a/oup/econjl/v131y2021i638p2553-2584..html · https://ideas.repec.org/a/eee/jfinec/v151y2024ics0304405x2300185x.html (기술 도입 격차의 대가 — Koch·Manuylov·Smolka, The Economic Journal 131(638):2553–2584(2021), 스페인 제조업 패널 1990~2016: 도입 기업 산출 +20~25%(4년 내)·노동비용 비중 -5~7%p·순고용 +10%, 초록 결론부는 "미도입 기업의 상당한 고용 손실 + 미도입→도입 기업으로의 생산성 향상형 노동 재배치". 초록에는 exit·market share 표현이 없으나 워킹페이퍼 전문 대조로 본문에서 확인했다(후속 수정 178) — "significantly higher exit rates among non-adopters due to an increase in the industry's robot density"는 생존 확률 추정 결과이며, "forces the least productive firms to exit"도 본문 서술이다. Babina·Fedyk·He·Hodson, Journal of Financial Economics 151(C)(2024), 이력서 기반 기업별 AI 투자 측정: AI 투자 기업의 매출·고용·기업가치 성장이 높고 경로는 제품 혁신, 성장은 대기업 집중·산업 집중도 상승과 연관 — 퇴출은 측정 대상이 아님. 둘 다 초록 1차 확인, 확인일 2026-07-25)
