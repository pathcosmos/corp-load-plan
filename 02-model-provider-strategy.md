# 02 모델 사업자의 "레고 블록" 전략 — 왜 그들은 솔루션을 팔지 않는가

> Stage 1 — 분석 문서 (독자: 작성자 본인)
>
> **관련 문서**
> - 정본 브리프: [01 전략 브리프](./01-strategy-brief.md) · 인덱스: [00 README](./00-README.md)
> - 후속: [03 포지셔닝 대안](./03-positioning-options.md)

전략 질문 1에 답한다: **Anthropic·OpenAI·Cursor 같은 회사들은 왜 모델을 닫고 버티컬 솔루션을 만들어 시장을 대체하는 대신, 모델을 열고 도구와 API를 레고 블록처럼(누구나 가져다 조합해 쓰도록 개방한 모델·도구·API 단위) 공급하는가.** 조사 방법과 검증 절차는 [01 §5](./01-strategy-brief.md) 참조. 본문 사실 주장은 별도 표기가 없으면 적대적 검증에서 confirmed 판정을 받았다 (확인일 2026-07-19).

---

## 1. 사실관계: 그들은 실제로 무엇으로 돈을 버는가

- **Anthropic 매출의 약 70~75%는 API 토큰 종량제**다. 30만 개 이상 기업 고객이 매출의 약 80%를 차지한다 [1][2]. 특정 업종용 완성 앱이 아니라, 기업이 모델을 "재료"로 소비하는 수요가 성장 동력이다.
- **범용 도구 하나가 역대급 스케일을 입증했다.** Claude Code는 GA 6개월 만에 연환산 10억, 9개월 만에 25억 달러(절반 이상 기업 사용)에 도달했다 [3]. Anthropic은 이 도구를 만들며 축적한 에이전트 하네스를 Agent SDK로 재포장해 "에이전트를 만드는 능력" 자체를 팔고 [4], 같은 하네스를 비개발자용 Cowork로 확장했다 [5]. OpenAI도 Codex GA·AgentKit·Apps SDK로 API를 에이전트 운영 플랫폼으로 확장했다 [6].
- **연결 표준은 개방하고 기부했다.** Anthropic은 MCP(Model Context Protocol)를 개방 표준으로 공개했고, OpenAI·Google이 채택한 뒤 Linux Foundation 산하 재단에 기부했다 [7][8].

## 2. 경제 논리: 세 가지로 수렴한다

**(a) 범용 블록은 모든 버티컬 수요를 동시에 흡수한다.** 버티컬 완성 앱 하나는 한 업종의 수요만 담지만, 모델·API·범용 도구는 모든 업종의 수요를 동시에 빨아들인다. Claude Code의 9개월 25억 달러가 그 증거다 [3]. Amodei는 자사 매출의 약 80%가 이미 엔터프라이즈이며, 신뢰·안정성을 중시하는 기업 고객과의 장기 관계가 자사의 안전 중심 전략과 정합적이라고 밝혔다 [9] — 다만 "엔터프라이즈 시장 자체가 소비자 시장보다 크다"는 시장 규모 비교까지 이 발언이 뒷받침하는 것은 아니다(재확인 결과 과잉 귀속으로 판단해 삭제).

**(b) 특정 시점의 모델 성능에 고정된 가치는 빠르게 침식된다.** GPT-3.5급 추론 비용은 2년 만에 280분의 1로 떨어졌고, DeepSeek-R1은 o1급 성능을 약 27분의 1 가격에 MIT 라이선스로 공개했다 [10][11]. 서튼(Sutton)의 쓴 교훈(bitter lesson)의 응용 버전 — 모델이 똑똑해질수록 워크플로를 하드코딩한 스캐폴딩(scaffolding)의 가치는 소멸한다 — 도 같은 방향을 가리킨다 [12][13]. 그래서 모델 사업자는 가치를 특정 솔루션에 고정하는 대신 **소비량과 수요 접점을 극대화**한다 [14].
  - *뉘앙스(상충 증거)*: "모델은 이미 커머디티"는 과장이다. 2025년 상반기 기업 LLM 지출은 35억→84억 달러로 급증했지만 오픈소스 워크로드 비중은 19%→13%로 오히려 하락했다 [15]. 정확한 명제는 "프런티어 프리미엄은 존속하되, 고정 성능의 가격은 붕괴한다"이다.

**(c) 보완재를 커머디티화하면 본체가 팔린다.** 연결 계층(MCP)을 공짜로 만들면 모델 소비가 늘어난다 — 고전적 "보완재 커머디티화" 전략이다 [16]. Meta는 반대 방향에서 같은 원리를 쓴다: "모델 접근권 판매는 우리 사업모델이 아니다"라며 Llama를 무료화해 모델 판매자의 가격결정력을 침식한다 [17].

## 3. 핵심 발견: 병목은 "배치·정착"이고, 그들은 그것을 채우지 못한다

레고 블록 전략의 이면은 **블록과 도입 사이의 간극을 스스로 다 메울 수 없다**는 것이다. 2025~2026년 모델 사업자들의 행보가 이를 직접 보여준다:

- Anthropic 사상 최대 엔터프라이즈 계약(Deloitte, 47만 명 배포)의 핵심 구성은 Claude Center of Excellence 설립과 1만 5천 명 인증 프로그램 — 즉 **역량 이전**이다 [18].
- OpenAI는 전방 배치 엔지니어(forward-deployed engineer, FDE) 파견 사업을 TPG 주도 PE 컨소시엄과 합작한 별도 법인 The Deployment Company로 분리했다 — "프리머니 약 100억 달러"는 재확인 결과 오기로, 실제로는 5년간 총 약 100억 달러의 약정 자본(OpenAI 약 15억 달러 + PE 컨소시엄 약 40억 달러) 규모다 [19], Anthropic도 Blackstone·Goldman 등과 15억 달러 규모 기업용 AI 서비스 회사를 세웠으며, AWS는 10억 달러로 자체 FDE 조직을 신설했다 [20][21]. 업계 FDE 채용 공고는 9개월 만에 800% 이상 급증했다 [22].
- OpenAI는 맥킨지·BCG·액센츄어·캡제미니와 인증 파트너망("프론티어 얼라이언스")을 구축해 확산을 파트너에게 맡겼다 [23].

즉 **모델 사업자들이 돈으로 증명하고 있는 병목은 모델 성능이 아니라 배치·정착 역량이다.** 그리고 그들의 직접 조직(Deployment Company, FDE)과 파트너망(Deloitte, 액센츄어)은 글로벌 대기업을 향한다. 한국 중견 제조업의 현장은 그 망이 닿지 않는 자리다.

## 4. 반례와 경계 조건

가설(01 §4)에 불리한 증거도 명확히 기록한다:

1. **벤더 자신이 버티컬로 올라오고 있다.** Anthropic은 Claude for Financial Services·Life Sciences 등 버티컬 패키지를 직접 출시한다 [24]. 블록만 팔겠다는 약속은 없다 — 반증 조건 R3(01 §4)의 감시 대상.
2. **모범 FDE는 컨설팅이 아니다.** OpenAI FDE 총괄 콜린 자비스(Colin Jarvis)는 FDE의 임무를 "컨설팅이 아니라 재사용 가능한 제품 구축"으로 규정했다 [25]. 순수 노하우 판매가 아니라 **노하우의 자산화**가 모범 사례다.
3. **앱 레이어의 명암은 종속성이 가른다 — 단, 결말은 처음 알려진 것보다 복잡하다.** Windsurf는 2025년 6월 Anthropic의 5일 미만 예고 API 차단 직후 OpenAI의 30억 달러 인수가 무산됐고, 리더십·핵심 연구진은 구글에 라이선싱형으로 흡수되고 나머지 팀·기술·브랜드는 Cognition(Devin 개발사)에 매각되며 독립 기업으로서는 쪼개졌다 [26]. 반면 개발자 워크플로를 장악한 Cursor는 연환산 매출 약 40억 달러에 도달한 뒤 스스로 협상력을 쥔 채 600억 달러에 인수 합의됐다 [27]. **재확인 결과 수정**: 애초 이 사례를 "Windsurf 해체"로 단정한 것은 부정확하다 — Windsurf 제품 자체는 사라지지 않고 Cognition 아래 'Devin Desktop'으로 재출시돼 지금도 운영 중이다. 게다가 그 이후 순위도 안정적이지 않았다 — 2026년 2월 한때 실사용 랭킹(LogRocket)에서 Cursor·Copilot을 제치고 1위에 올랐다는 보도가 있었으나(2차 출처 기반, 원 데이터는 갱신되어 직접 확인 불가), 2026년 7월 기준 같은 랭킹에서는 신규 진입자 OpenCode가 1위, Cursor 2위, Claude Code 3위, Windsurf는 다시 4위로 밀렸다 [30]. 즉 API 의존이 실제로 부순 것은 "제품의 생존"이 아니라 "위기 국면에서 스스로 조건을 정할 협상력과 소유권"이며, 이 시장 자체가 5개월 만에 선두가 세 번 바뀔 만큼 유동적이라는 것이 더 정확한 교훈이다 — Cursor의 순위도 결코 안전하지 않다.
4. **락인은 계약이 아니라 습관이고, 습관은 스스로 깨질 수 있다.** Cursor 자신이 이 위험을 보여줬다 — 2025년 6월 사용량 한도를 명확히 고지하지 않은 채 과금 방식을 바꿔 사용자에게 예상치 못한 청구서를 안겼고, 반발이 커지자 CEO가 공개 사과·환불을 약속했다 [28]. 이 사건과 시기가 겹쳐 Claude Code의 업무 채택률은 9개월 만에 약 3%→18%로 뛰었고, 재정착한 사용자층에서 CSAT 91%·NPS 54로 조사 대상 도구 중 최고 고착도를 새로 기록했다(JetBrains 1만 명 이상 설문, 2026-01) [29]. 워크플로 장악이 만드는 락인은 현상유지 편향(status quo bias) 위에 선다 — 성능이 조금 나은 대안이 나온다고 흔들리지 않지만, 신뢰를 깨는 사건(과금·정책 변경) 앞에서는 급격히 무너진다(학술 근거·상세는 [03 §1] 참고). 우리가 파는 '신뢰 관계'([01] 서두)도 같은 성질이다: 강력한 자산이지만 경쟁의 점진적 침식이 아니라 우리 스스로 만든 사건에 취약하다.

## 5. 질문 1에 대한 답

모델 사업자들이 개방 + 도구 + API 전략을 취하는 이유는: **(a)** 범용 블록이 모든 버티컬 수요를 동시에 흡수해 완성 앱보다 훨씬 빠르게 스케일하고, **(b)** 모델 성능의 가치가 급속히 침식되므로 특정 솔루션에 가치를 고정하는 대신 소비량을 극대화하며, **(c)** 실제 병목인 배치·정착은 직접 조직과 파트너 생태계에 맡기는 것이 자본 효율적이기 때문이다.

**우리에게 주는 함의**: 이 구도는 "조립·정착 계층"을 의도적으로 파트너에게 남겨 두는 전략이다. 모델·도구 레이어는 거인들의 전장이고, 그들의 파트너망이 닿지 않는 **중견 제조업 도메인 + 현장 배치·정착 역량**이 우리에게 열린 자리다. 단, 모범 사례는 순수 컨설팅이 아니라 노하우를 재사용 가능한 자산(하네스·커넥터·플레이북)으로 축적하는 결합형이다. 이 함의는 [03 포지셔닝 대안](./03-positioning-options.md)에서 전략으로 구체화한다.

---

## 참고 자료

확인일 2026-07-19(1~27) · 2026-07-22(28~30 신규 + 전체 재검증: [9] Amodei 발언 과잉귀속 삭제, [19] "프리머니" 오기를 5년 약정자본 구조로 정정, [26][27] Windsurf/Cursor 재검증·교정 — 나머지 22건은 confirmed). AI 업계 수치·전략은 변동성이 크므로 인용 전 재확인할 것. 벤더 매출 수치는 자기보고 기반이 다수다.

1. https://sacra.com/c/anthropic/
2. https://www.pymnts.com/artificial-intelligence-2/2026/anthropic-hits-30-billion-run-rate-as-enterprise-demand-accelerates/
3. https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation
4. https://claude.com/blog/building-agents-with-the-claude-agent-sdk
5. https://www.anthropic.com/product/claude-cowork
6. https://openai.com/index/introducing-agentkit/
7. https://www.anthropic.com/news/model-context-protocol
8. https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation
9. https://www.cnbc.com/2026/01/21/openai-anthropic-enterprise-davos.html
10. https://hai.stanford.edu/ai-index/2025-ai-index-report
11. https://api-docs.deepseek.com/news/news250120/
12. http://www.incompleteideas.net/IncIdeas/BitterLesson.html
13. https://lukaspetersson.com/blog/2025/bitter-vertical/
14. https://stratechery.com/2025/the-openai-critique-comparative-advantage-and-infrastructure-aggregation-theory-and-cheap-ai/
15. https://menlovc.com/perspective/2025-mid-year-llm-market-update/
16. https://www.joelonsoftware.com/2002/06/12/strategy-letter-v/
17. https://about.fb.com/news/2024/07/open-source-ai-is-the-path-forward/
18. https://www.anthropic.com/news/deloitte-anthropic-partnership
19. https://openai.com/index/openai-launches-the-deployment-company/
20. https://www.anthropic.com/news/enterprise-ai-services-company
21. https://www.cnbc.com/2026/06/30/aws-amazon-ai-forward-deployed-engineers.html
22. https://thenewstack.io/forward-deployed-engineers-ai/
23. https://www.aitimes.com/news/articleView.html?idxno=207143
24. https://www.anthropic.com/news/claude-for-financial-services
25. https://www.aitimes.com/news/articleView.html?idxno=204374
26. https://techcrunch.com/2025/06/03/windsurf-says-anthropic-is-limiting-its-direct-access-to-claude-ai-models/
27. https://www.cnbc.com/2026/06/16/spacex-spcx-cursor-acquisition-ipo.html
28. https://techcrunch.com/2025/07/07/cursor-apologizes-for-unclear-pricing-changes-that-upset-users/
29. https://blog.jetbrains.com/research/2026/04/which-ai-coding-tools-do-developers-actually-use-at-work/
30. https://blog.logrocket.com/ai-dev-tool-power-rankings/ (실시간 갱신 페이지. 확인일 2026-07-22 기준 랭킹을 인용했으며, 이 페이지는 계속 갱신되므로 재인용 시 반드시 재확인할 것 — 2026-02 시점 "Windsurf 1위" 보도는 2차 출처로만 확인, 원문 스냅샷은 이미 덮어써져 직접 확인 불가)
