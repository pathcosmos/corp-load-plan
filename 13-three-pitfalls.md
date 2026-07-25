# 13 세 가지 함정 — 직접 해보지 않은 전략이 만드는 가짜 경로

> Stage 1 — 분석 문서 (독자: 작성자 본인)
>
> **관련 문서**
> - 정본 브리프: [01 전략 브리프](./01-strategy-brief.md)
> - 선행: [02 모델 사업자 전략](./02-model-provider-strategy.md) · [04 부가가치·타겟](./04-target-and-value.md) · [06 시장 재편](./06-market-shift-2026.md) · [10 개인 규율→조직 역량](./10-individual-to-org-capability.md)

작성자 1차 텍스트(2026-07-25)에서 출발한다. 원 제목의 문제의식: **AI를 직접 써보지 않은 채 시사적 사실만 접하고 혼자 상상하면, 그럴듯하지만 닫혀 있는 "가짜 경로"가 만들어진다.** 그 위에서 세워지는 함정들 — ① on-prem과 프론티어 유료 서비스의 배타적 설정(§1), ② 성능 곡선과 흡수 곡선의 비대칭 무시(§2), ③ "필요할 때만 과금"의 개인·조직 층(§3 — ②의 미시 버전), ④ "기존 솔루션에 AI만 얹으면 더 팔린다 / 새 솔루션으로 지배한다"는 설정(§4) — 을 각각 시장 사실로 검증했다. **제목의 "세 가지"는 작성자 원 텍스트의 프레이밍이고, 검증 과정에서 ③이 ②의 개인·조직 층으로 분리돼 실제 항목은 네 개가 됐다** — 아래 판정 요약 표와 §5 반영 위치 표도 네 항목 기준이다. 리서치 방법: 4각도 병렬 리서치 + 확인 등급 발견 전건을 별도 검증 에이전트가 원문 대조(워크플로 에이전트 50개, 확인일 2026-07-25). 판정 요약:

| 함정 | 판정 | 정밀화(검증이 요구한 수정) |
| --- | --- | --- |
| ① on-prem·프론티어 배타 설정 | **부분 지지~지지** | 낙후의 원인은 on-prem 자체가 아니라 "갈아타기·개선 운영체계 없는 한 시점 고정" |
| ② 성능·흡수 곡선 비대칭 | **부분 지지** | "활용 곡선 완만"은 도입률이 아니라 가치 실현·업무 재설계 기준으로 한정해야 성립. "병목은 흡수" 단정에는 신뢰성 병목 반론 병기 필요. **"도태·해체·존폐위기"는 직접 실증 미확보**(후속 수정 173 재조사에서도 — 확인 범위는 고용 손실·노동 재배치·산업 집중까지) |
| ③ 지속 사용 격차 (②의 개인·조직 층) | **부분 지지** | "지속 사용→숙련 격차"는 실증, "지속 과금→성과 격차"는 아직 미입증 추론 — 구분 표기 |
| ④ AI 얹은 솔루션 확판·시장 지배 | **부분 지지** | "허상이다" 단정이 아니라 "단기 판별 불가의 유동적 과도기 — 과금·요구정의·도입 전 층위가 흔들리는 중" |

---

## 0. 제목의 컨셉 검증 — "직접 해보지 않으면 가짜 경로가 생긴다"

이 명제 자체를 직접 실험한 연구는 없지만, 세 방향의 실증이 수렴한다.

- **능력의 실제 범위는 써봐야 발견된다**: Anthropic 공동창업자 Jack Clark은 2022-11부터 2025-12까지 약 3년에 걸쳐(2022·2023·2025년 호에서 확인) "능력 과잉(capabilities overhang)"을 반복 관찰했고, GPT-4 출시 때는 "OpenAI와 배치 파트너조차 능력 표면의 실제 범위를 모른다 — 집단적 발견(collective discovery)으로 드러난다"고 썼다(이 발언은 Import AI 321호(2023-03) — [17]에는 310·438호 수록)[17]. 써보지 않은 조직이 시사 보도만으로 그 범위를 정확히 상상할 수 없다는 뜻이다.
- **파워 유저의 1위 예측 변수는 "자주 실험하는가"다**: Microsoft·LinkedIn 조사(31개국 31,000명)에서 파워 유저를 가르는 1위 예측 변수는 다양한 사용법을 자주 실험할 확률(+68%)이었다[28]. 영국 기업통상부(DBT) 공식 평가에서도 만족·추천을 가른 것은 공식 교육 세션이 아니라 2시간 이상의 자기주도 사용이었다[31].
- **실패의 원인은 상상과 현실의 괴리다**: MIT NANDA(비동료심사 예비 보고서 — 방법론 논쟁 있음)는 기업 파일럿 95%가 측정 가능한 P&L 성과에 못 미친 원인을 모델 품질이 아니라 "학습 격차"(도구가 워크플로에서 학습·적응하지 못함)로 지목했다[36] — 도입 설계가 실제 업무 현실이 아니라 상상 위에 세워졌다는 것과 같은 진단이다.

**판정: 지지.** 이 컨셉은 [10]의 작성자 1차 소스(직접 실무 기록)와 [05]의 "우리가 파는 것을 우리가 산다"(내부 도구 내재화)의 이유를 이룬다 — story.html 7장에 반영.

## 1. 함정 ① — on-prem과 프론티어 유료 서비스를 배타 관계로 설정한다

**작성자 주장 요지**: 한국 제조업은 폐쇄망·비과금 구조를 선호하지만, 그러면 지속 개선이 한 시점 소형 모델의 우물에 갇혀 금방 낙후된다. (a) on-prem·소형 모델을 쓸 대상, (b) 하네스(harness)를 구성할 대상, (c) 지속 과금으로 프론티어 개선을 이어받을 대상을 구분하는 설계가 필요하고, 그 필요성이 공통 인식이 돼야 한다.

**지지 근거 (confirmed)**:
- 폐쇄망·보안 우선 관행은 실재하며 규제에서 기원했다 — 삼성전자의 2023년 외부 생성형 AI 임시 금지(내부 설문 참여자 65%가 보안 위험 인식, 자체 도구 개발 병행)[1], 국정원 국가망보안체계(N²SF — 다층보안체계(MLS) 로드맵을 거쳐 2025-09-30 정식판이 데이터 등급별로 생성형 AI 허용, "AI 강국 구현의 마중물")[4], 금융위 망분리 단계적 완화 착수(2024-08-13)[5]. 제조 실태의 배경: 대한상의 504개사 조사에서 제조기업 82.3%가 경영에 AI 미활용, 73.6%가 투자 비용 부담[2].
- **한 시점 특화 모델의 급속 낙후 — BloombergGPT 실증**: 500억 파라미터급 투자(50B, 학습 7,000억+ 토큰)로 2023-03-30 공개된 금융 특화 모델이, 약 6주 뒤 제출된 비교 논문에서 범용 GPT-4·ChatGPT에게 비교 가능한 과제 대부분(NER 제외)에서 열세로 확인됐다[6]. 오픈 모델 세대교체도 빠르다 — Llama는 2024년 한 해 2~4개월 간격으로 신규 버전을 냈다(단 메이저 세대 간격은 9~12개월이고 Llama 4 이후 15개월 이상 공백 — 주기의 일반화는 금물)[7]. Epoch AI 분석(2024-11)은 최고 오픈 모델이 최고 클로즈드 모델에 벤치마크 기준 5~22개월(90% 신뢰구간) 뒤처져 왔다고 관측했다 — 단 Epoch 스스로 시차 축소를 전망했다[8].
- **3겹 설계는 업계 표준 방향과 일치**: Apple은 온디바이스 소형 모델/자체 클라우드 대형 모델의 자동 2계층 위에 사용자 동의 기반 옵트인으로 외부 프론티어(ChatGPT)를 얹은 실질적 3겹을 상용화했고[11], NVIDIA Research 포지션 페이퍼는 에이전트 워크로드에 "SLM 기본 + 복잡한 추론·범용 대화에 LLM 선별 호출"의 이기종 아키텍처를 권고했다[10]. 국가 차원에서도 소버린 모델 정예팀 육성(2025-08)과 OpenAI 스타게이트 LOI(2025-10-01)가 병행된다 — 배타가 아니라 병행이다[12].

**반대 근거 (confirmed — 병기 의무)**:
- 오픈-클로즈드 격차는 축소 중이다 — Chatbot Arena 최상위 모델 간 격차가 2024-01 8.04%에서 2025-02 1.70%로(AI Index 2025, 단일 리더보드·최상위 1개 모델 기준)[9].
- 좁은 과제에서는 파인튜닝 소형 모델이 여전히 프론티어를 이긴다(BloombergGPT 비교 논문에서도 과제 특화 BERT·CRF가 GPT-4 우위)[6] — 이는 (a)층의 존재 근거이기도 하다.
- 폐쇄망 안에서도 개선은 계속된다 — 한수원은 자체 플랫폼 Hy-NuRI에 상용 솔루션(한컴어시스턴트)을 연동·결합하며 폐쇄망 내 지속 개선 중(2026-07 보도)[3].

**판정: 부분 지지~지지, 정밀화 필수.** "on-prem이면 낙후"가 아니라 **"갈아타기·개선 운영체계 없는 한 시점 고정이 낙후를 부른다"**. 반대 근거 두 건(격차 축소·SLM 충분)도 모두 "최신 모델로 계속 갈아탈 때만" 성립하므로, 결론은 배타 설정의 기각과 3겹 역할 구분 설계로 수렴한다. → story.html 6장 "설계 원칙" 절로 반영.

## 2. 함정 ② — 성능 곡선과 흡수 곡선의 비대칭을 무시한다

**작성자 주장 요지**: 프론티어 업체들은 막대한 Capex로 주기적·비약적 성능 향상을 입증 중이다. 투자자들은 실적을 의심하지만 실제 병목은 받아들이는 쪽이다. 성능 곡선은 가파른데 활용 곡선은 완만해 격차가 벌어지고, 비용·의사결정 장벽으로 사용이 제약되면 도태·해체 위험까지 있다.

**지지 근거 (confirmed)**:
- **성능 곡선의 가파름은 정량 실증**: METR — AI가 50% 확률로 완수하는 과업의 인간 소요 시간이 2019년 이래 약 7개월마다 2배(2024년 이후 가속 가능성 명시, NeurIPS 2025 채택)[13]. 최신 세대 측정도 이 추세 위에 있다 — METR의 GPT-5.6 Sol 사전배치 평가는 50% 지평 점추정 11.3시간(치팅=실패 처리)을 보고하면서도 스스로 "견고한 측정 아님"을 명시했다[14]. Epoch AI — 능력지수(ECI)가 2024년 4월경 이후 연 15.5포인트(GPT-4→o1 도약 폭)로 가속[15]. AI Index 2026 — SWE-bench Verified 1년 만에 60%→100% 부근, OSWorld 12%→약 66%(단 구조화된 벤치마크에서도 여전히 약 1/3 실패)[16].
- **흡수 지체의 실증**: Jack Clark의 overhang 관찰(위 §0)[17]. Microsoft CEO Nadella — 지식노동 에이전트 도입의 병목을 묻는 질문에 "진짜 문제는 변화관리 또는 프로세스 변화"라 답하고, AGI 이정표는 "내겐 무의미한 벤치마크 해킹(nonsensical benchmark hacking to me)"이라 평가절하(2025-02)[18]. 프린스턴 Narayanan·Kapoor — "확산 속도는 개인만이 아니라 조직·제도가 기술에 적응하는 속도에 본질적으로 묶인다"(전기 다이나모의 약 40년 지체 사례)[19]. NBER 계열 연구(2026-02 보도 기준)의 "기업 90%가 AI 영향 없음 보고"는 원 워킹페이퍼 미특정으로 **미확인 딱지** 유지[25].
- **Capex 논쟁의 실재**: Sequoia Cahn(2024-06) — Capex 정당화에 필요한 연 매출이 $200B(2023-09)에서 $600B로 3배, 실제 매출과의 갭은 $125B에서 $500B로 확대 추정(**1차 원문 대조 완료** — 후속 수정 173)[21]. 회의론과 옹호론이 실명으로 병립하는 것도 사실이나, **당초 명단은 부정확했다**(같은 수정에서 정정): 확인된 회의론은 Dalio(2025-11 "버블 초기 단계", 1929·2000년 광풍의 약 80% 수준이라는 자기 평가 — 단 "터지는 시점은 현금 압박이 강제 청산을 부를 때"라며 임박은 부정)와 Deutsche Bank(2025-09 리서치 노트 — AI capex가 미국을 침체 밖으로 붙들고 있으나 지출이 "포물선형"으로 계속 가속해야만 지탱되므로 지속 불가)이고, 옹호론은 Powell(2025-10-29 FOMC 기자회견 — "이번엔 다르다, 고평가된 기업들이 실제로 이익을 낸다… 닷컴 때는 기업이라기보다 아이디어였고 분명한 버블이었다")과 Goldman(하이퍼스케일러의 제약은 현금흐름·재무여력이 아니라 공급 병목·투자자 수용도라는 진단)이다. **Dimon은 회의론자가 아니다** — "AI 자체는 실재한다", "AI를 버블로 볼 수는 없다, 그중 일부가 버블일 수는 있어도"라고 명시하며 우려의 대상을 AI가 아니라 자산가격 일반("일부 자산가격은 높고, 어떤 형태로든 버블 영역에 있다")으로 한정했다[26]. Morgan Stanley는 버블 경고와 대규모 capex 전망을 동시에 내놓아 한쪽에 세울 수 없다[26].

**반대 근거·정밀화 (confirmed — 병기 의무)**:
- **"활용 곡선 완만"은 도입률 기준으로는 틀린다** — 생성형 AI는 3년 만에 인구 53% 도입(PC·인터넷보다 빠름), 설문 조직의 88% 도입(AI Index 2026)[16]. 완만한 것은 도입이 아니라 **가치 실현·업무 재설계**다(88% 도입 vs EBIT 효과 보고 39%는 [12 결정 4]가 이미 인용).
- **"병목은 흡수" 단정에는 신뢰성 병목 반론이 실명으로 존재**: METR 신뢰도 절벽 — 인간 4분 이하 과업은 거의 100% 성공하지만 4시간 초과 과업은 10% 미만, 80% 신뢰 기준 지평은 50% 기준의 1/4~1/6(2025-03 시점 측정 — 같은 출처가 빠른 개선 추세도 보고)[13][24]. CMU 시뮬레이션 회사 실험에서 어떤 에이전트도 과업 과반 미완수, Salesforce 연구는 CRM·기밀유지 테스트 낙제 보고[24]. Karpathy — "인지적으로 부족하고 아직 작동하지 않는다", '에이전트의 해'가 아니라 "에이전트의 10년"(2025-10)[24]. Gartner — 에이전틱 AI 프로젝트 40% 이상이 2027년 말까지 취소 예측(원문 403 — 재확인 필요 딱지)[27].
- 성능 둔화론의 실체: Sutskever의 NeurIPS 2024 발언(당시 SSI 창업자)은 "AI 둔화"가 아니라 "데이터 기반 사전학습 패러다임의 종료" 선언이며, 이후 추론 스케일링으로 축이 옮겨가 ECI는 오히려 가속했다[22]. GPT-5 출시(2025-08)의 미지근한 체감 반응과 벤치마크 실측 도약이 공존하는 것이 2025~26년의 실상[23].

**뒤처짐의 대가 — 어디까지 확인됐는가 (후속 수정 173에서 추가 확보)**:
- **앞선 기술 세대의 제조업 실증**: Koch·Manuylov·Smolka(*The Economic Journal* 131(638):2553–2584, 2021), 스페인 제조업 패널 1990~2016 — 로봇 도입 기업은 4년 내 산출 +20~25%, 노동비용 비중 -5~7%p, 순고용 +10%. 초록 결론부는 **"미도입 기업에서의 상당한 고용 손실과, 미도입 기업에서 도입 기업으로의 생산성 향상형 노동 재배치"**를 보고하고, 본문의 생존 확률 추정에서는 **산업 로봇 밀도 상승에 따라 미도입 기업의 퇴출률이 유의하게 높아졌다**(후속 수정 178에서 워킹페이퍼 전문 대조로 확인)[48].
- **AI에서의 방향**: Babina·Fedyk·He·Hodson(*Journal of Financial Economics* 151(C), 2024), 이력서 기반 기업별 AI 투자 측정 — AI 투자 기업은 매출·고용·기업가치 성장이 높고 경로는 제품 혁신이며, 성장은 대기업에 집중되어 산업 집중도 상승과 연관된다[49].
- **한계 — 여전히 AI의 "도태"는 말할 수 없다**: 퇴출까지 확인된 것은 로봇이라는 자본재 도입이고, AI 쪽에서 측정된 것은 성장 격차다. Babina et al.은 퇴출을 측정하지 않는다. **후속 수정 178에서 해소된 것**: 앞선 수정에서 "초록에 exit 표현이 없어 미채택"으로 보류했던 Koch et al.의 퇴출 결과는 워킹페이퍼 전문 대조 결과 **초록이 아니라 본문의 추정 결과**로 확인됐다 — 모형 예측이 아니므로 실증으로 인용 가능하다. **AI 도입 지체가 실제 퇴출·폐업으로 이어졌다는 직접 실증은 이번 조사로도 확보되지 않았다** — 현재 자료 세트에서 도태의 유일한 실증은 Chegg(§4)이고 그것은 B2C 한정이다.

**판정: 부분 지지.** 골격(성능은 가파르게, 가치 실현은 완만하게, 그 격차에 기회와 위험이 동시에 있다)은 실증과 부합한다. 단 문서에는 ① "도입은 빠르나 가치 실현·업무 재설계가 완만하다"로 정밀화하고 ② 흡수 병목과 신뢰성 병목을 병기한다 — 둘 다 병목이라는 사실 자체가 "검증·정착 노하우"의 판매 논거를 오히려 강화한다. **③ 작성자 원 텍스트의 "제외가 아니라 도태와 해체", "사업장의 존폐위기"는 AI에 대해서는 여전히 직접 실증이 없다** — 다만 후속 수정 178에서 확인 범위가 한 단계 올라갔다: 기술 도입 격차가 제조업에서 고용 손실·노동 재배치·산업 집중을 넘어 **실제 퇴출률 상승**까지 이어진 전례가 로봇 세대에 있다. AI로의 적용은 유추임을 명시하는 조건에서 "도태"의 개연성을 말할 수 있고, 단정은 여전히 금지다. → story.html 3장 보강으로 반영(같은 수정에서 뒤처짐의 대가 문장과 각주 `r6-64` 추가).

## 3. 함정 ③ — "필요할 때만 과금"의 개인·조직 층 (함정 ②의 미시 버전)

**작성자 주장 요지**: 유료로 계속 쓰는 것과 안 쓰는 것의 격차가 상당하다. 안 써서 쓸 줄도 모르는데 인프라·지원을 갑자기 받는다고 잘 쓸 리 없다. 첫 생산성 폭발 경험 → 업무에 녹임 → 지속 투자 루프 밖에 있으면 스스로 병목이 된다.

**지지 근거 (confirmed)**:
- **사용 강도는 소수에 집중된다**: NBER(미국 대표 표본) — 성인 약 40%가 생성형 AI를 쓰지만 업무에서 주 1회 이상은 취업자의 23%, 매 근무일은 9%. 시간 절약은 고강도 사용자에 집중(매일 사용자의 33.3%가 주 4시간+ 절약 vs 주 1일 사용자 11.5%)[29].
- **정착을 가르는 것은 자기주도 사용 시간**: DBT 공식 평가 — 자기주도 학습 2시간+ 수행자만 만족·추천의향이 99% 신뢰수준에서 유의하게 높았고, 공식 교육 세션 참석 시간은 유의한 연관 없음(5시간+ 만족도만 경계적 예외 p=0.078). 라이선스 1,000개를 배포하자 일평균 활성 21%(근무일 기준 30%) — 평균적으로 매주 약 1/3은 그 주에 한 번도 안 썼다[31]. HMRC 트라이얼 — 사용자의 64%가 트라이얼이 진행되며 사용이 늘었다고 답했고, 참여자들이 제기한 과제로 "배울 시간"이 기록됐다[33]. 반면 체인지매니지먼트가 동반된 영국 범정부 실험은 채택률 83% 도달[32].
- **도구 숙련에는 학습곡선이 있다**: METR RCT — LLM 프롬프팅 경험이 수십~수백 시간인 개발자들도 새 도구 환경에서 오히려 19% 느려졌고, METR은 50시간 이상 사용 구간의 학습 효과를 배제할 수 없다고 명시(50시간은 임계점이 아니라 불확실 구간의 하한)[30].

**반대 근거·정밀화 (confirmed — 병기 의무)**:
- **"지속 과금 → 성과 격차"는 아직 입증되지 않았다**: 유료 vs 무료를 직접 비교한 연구는 부재하며, 시장의 증거는 전부 "사용 빈도·강도·자기주도 시간" 기준이다 — 과금은 그 대리변수일 뿐이다. 덴마크 전수 행정 데이터(NBER, 개정판 제목 "Still Waters, Rapid Currents")는 고용주 주도 채택 2년 후에도 소득·근로시간에 정밀한 null(2% 초과 효과 기각)을 보고했다 — 단기 지표 한정 반대 증거이며, 저자들의 프레이밍은 "임금에 나타나기 전에 업무 구조가 먼저 재편된다"[34]. DBT도 "시간 절약이 생산성 향상으로 이어졌다는 증거를 찾지 못했다"고 명시했다(참가자 본인들의 체감 절약 보고는 병존 — 증거 부재이지 효과 부재의 증거는 아님)[31].
- 소비자 플랜(무료 포함) 사용자층에서도 일상 습관은 광범위하게 형성 중이다(ChatGPT 세계 성인 약 10% 채택 — 단 무료/유료 비율은 해당 논문이 보고하지 않음)[35].

**판정: 부분 지지, 구분 표기 필수.** "지속 사용 → 숙련·정착 격차"는 실증이 탄탄하다. "지속 과금 → 성과 격차"는 합리적 추론이지만 아직 입증되지 않았다 — 문서에는 전자를 근거로 쓰고 후자는 저자 추론임을 명시한다. 이는 [12 결정 2](학습 시간의 업무 인정·구독료 지원)의 "왜"를 채우는 근거다. → story.html 7장·10장 보강으로 반영.

## 4. 함정 ④ — "기존 솔루션에 AI만 더하면 더 팔린다 / 새 솔루션으로 지배한다"

**작성자 주장 요지**: 기존 솔루션의 기본 기능 수요는 당분간 잔존하지만, 특이점을 지나면 업무 영역 내 버티컬 수요를 도구가 아니라 기법·사용 패턴이 삼킨다. 고객이 어떤 고도화를 원할지, AI가 어떻게 붙길 바랄지는 아무도 — 고객 자신도 — 모른다. 우리 역할은 그것을 구체화하고 급변 과정의 시간차와 틈에서 기능하는 것이다.

**지지 근거 (confirmed)**:
- **"AI 프리미엄" 과금의 마찰은 실재**: Microsoft는 소비자 Copilot을 단독 구독(월 $20) 중심에서 M365 기본 번들(미국 월 $3 인상)로 전환했고(2025-01)[37], Salesforce는 Agentforce의 "대화당 $2" 과금에 대한 예측 불가 반발로 약 7개월 만에 액션 단위 과금(Flex Credits)을 신설했다(기존 SKU 병행 유지 — 업계 전체가 AI 과금 단위를 아직 학습 중이라는 증거)[38].
- **고객 불확실성은 실증된다**: Gartner — GenAI 프로젝트의 최소 30%가 PoC 후 폐기 예측(2024-07, 사유: 데이터 품질·리스크 통제·비용·불명확한 비즈니스 가치)[39]. MIT NANDA — 파일럿 95%가 측정 가능한 P&L 성과 미달, 원인은 "학습 격차"[36]. 고객이 요구를 스스로 정의하지 못한다는 진단과 방향이 일치한다.
- **버티컬 흡수의 실증(단 B2C 한정)**: Chegg — 매출 -14%·구독자 -21%(Q4 기준)·비구독 트래픽 -49%를 기록하며 2025-02-24 Google 제소·전략 검토 개시(순손실 $837.1M은 손상차손 포함 회계 결과로 구분할 것). Chegg가 AI 무대응 기업이 아니었다는 점이 오히려 서사를 강화한다[40]. 기업용의 담론 대표는 Nadella의 "비즈니스 앱 붕괴" 발언(2024-12, probably 헤지 포함 전망)[43].

**반대 근거 (confirmed — 병기 의무)**:
- **기존 대형 벤더의 AI 매출은 실제로 커지고 있다**: Microsoft AI 사업 연환산 런레이트 $13B 돌파(+175%, 2025-01 — 단 Azure AI 인프라·API 대거 포함, 회사 자체 정의)[44]. ServiceNow Now Assist ACV $600M 돌파(2026-01-28 실적 — 단 본체 구독매출 대비 약 4~5%)[45]. Salesforce Data Cloud+AI ARR $1.2B(+120%, 2025-09 — 단 연매출의 약 3%, 회사 전체 성장률은 10%)[46].
- **기업용 대체 시도의 대표 사례는 스스로 후퇴했다**: Klarna는 "Salesforce 등 SaaS 폐기"로 알려졌다가 CEO가 직접 정정 — "Salesforce의 종말이라 생각하지 않는다, 오히려 반대일 수 있다"고 말했고, 소수의 SaaS가 시장을 통합해 그것을 남들에게 제공할 가능성이 훨씬 크다는 취지로 밝혔다(2025-03)[41]. AI 상담 전면 대체도 품질 문제로 인간 상담 재투자(긱 방식 채용 파일럿)로 선회했다 — 단 AI는 여전히 문의의 2/3를 처리한다[42].
- 구매·외부 파트너십의 성공률(약 67%)이 내부 구축(그 약 1/3)을 크게 앞선다는 조사도 있다 — "고객이 아무것도 모른다"의 반증이 아니라 "외부 전문가와 함께 구체화하면 성공한다"는 뜻으로, 작성자의 "구체화가 우리 역할" 명제와 정합한다[36][47].

**판정: 부분 지지, 단정 완화 필수.** "허상이다"가 아니라 — **AI 프리미엄 과금·고객 요구 정의·도입 방식 전 층위가 유동적인 과도기이며, 기존 벤더의 AI 매출조차 본체 대비 3~5%에 머물러 아직 아무도 지배력 전환에 도달하지 못했다.** 이 판별 불가의 시간차와 틈이 곧 "동반 탐색·구체화"가 상품이 되는 구간이라는 결론은 [03]의 가설 판정(부분 생존·수정 채택) 및 수정 가설 v2와 정확히 합치한다. → story.html 5장 보강으로 반영.

## 5. 반영 위치

| 원 텍스트 | story.html 반영 | 형태 |
| --- | --- | --- |
| 제목 컨셉 + 함정 ③ | 7장 전파 단계 2(내부 도구 내재화) | 보강 문장 + 각주 r5-10~12 |
| 함정 ① | 6장 신규 절 "설계 원칙 — 블록을 소비하는 세 갈래" | 신규 h3 + 각주 r4-26~30 |
| 함정 ② (시장 층) | 3장 흡수 병목 문단 | 보강 문단 + 각주 r6-59~62 |
| 함정 ③ (조직 층) | 10장 결정 2 | 보강 문장 + 각주 r10-26 (원문 12 동조) |
| 함정 ④ | 5장 대안 1·시간차 문단 | 보강 문장 + 각주 r3-42~44 |

**후속 수정 173에서 추가된 반영** (원문 백포트 — `00-README.md` §0.5에 등재돼 있던 부채 해소):

| 원 텍스트 | 반영처 | 형태 |
| --- | --- | --- |
| 함정 ① 전체 | `04-target-and-value.md` §2-1 신설 | 3갈래 표 + 공통 인식화 3단 방법 + 04 각주 27~31번 |
| 제목 컨셉 + 함정 ③ | `05-internal-adoption.md` §3-2(전파 단계 2 하위) | 보강 2항목("이 단계가 선행돼야 하는 이유"·"구분해 둘 것") + 05 각주 10~12번 |
| 함정 ② 전체 | `06-market-shift-2026.md` §3-1 신설 | 능력/가치실현 비대칭·신뢰성 병목 병기·뒤처짐의 대가 + 06 각주 58~61번 |
| 함정 ② Capex 층 | `06-market-shift-2026.md` §6 | 회수 논쟁 실명 병립 + Dimon 오분류 경고 + 06 각주 56~57번 |
| 함정 ③ 첫 경험의 설명 불가능성 | story.html 10장 결정 2 | 8장 "모니터/상영관" 은유로 내용 연결(각주 없음 — 기존 규율의 재사용) |
| 함정 ① 공통 인식화 방법 | story.html 6장 "설계 원칙" 절 | 분류표·부문 합의·분류 재조정 주기 3단계로 구체화(각주 없음) |

## 6. 균형과 한계

- 이 문서의 검증은 2026-07-25 시점 스냅숏이다 — AI 시장 수치·정책·모델 성능은 변동성이 크고, 특히 Capex 논쟁·에이전트 신뢰성은 분기 단위로 갱신해야 한다.
- 부분 확인 딱지 항목(NBER "90% 무영향"[25], Capex **금액** 수치[26], Gartner 에이전틱 40%[27], MIT NANDA 방법론[36])은 원문 재확인 전까지 확정 수치로 인용하지 않는다. **후속 수정 173에서 해제된 것**: [21] Sequoia 수치(1차 원문 대조 완료), [26]의 **실명 스탠스**(Dalio·Deutsche Bank·Powell·Dimon·Goldman 개별 1차 확인). 같은 재확인에서 **오분류 1건을 정정**했다 — 집약 출처 경유로 Dimon을 회의론에 넣었으나 원 발언은 "AI를 버블로 볼 수는 없다"였다. 2차 집약 출처가 스탠스를 뭉뚱그릴 때 어떤 오류가 생기는지 보여주는 사례이므로, 남은 집약 경유 항목([25]·[27])도 같은 위험을 안고 있다고 보아야 한다.
- 작성자 원 텍스트의 표현 중 검증이 기각·정밀화한 것: "성능 향상 그래프가 급격히 꺾이는"(→가파르게 상승하는), "사용자 활용 곡선이 완만"(→도입은 빠르고 가치 실현이 완만), "필요할 때만 과금은 말이 안 된다"(→지속 사용의 숙련 효과는 실증, 과금 자체의 효과는 미입증), "허상일 수 있다"(→유동적 과도기 — 단정 불가). 원 취지의 방향은 네 건 모두 살아남았다.
- 이해관계 주의: Nadella·Jack Clark(AI 판매자), NVIDIA(하드웨어), Menlo(AI 투자자), Microsoft WTI(Copilot 판매자) — 각 인용에 성격을 병기했다.

---

## 참고 자료 (확인일 2026-07-25)

- [1] https://techcrunch.com/2023/05/02/samsung-bans-use-of-generative-ai-tools-like-chatgpt-after-april-internal-data-leak/ (삼성 2023-05-01 임시 금지 — 내부 설문 참여자 65% 보안 위험 인식, 자체 도구 개발 병행. 2023년 당시 조치이며 이후 정책 완화)
- [2] https://www.etnews.com/20251118000219 · https://www.dailian.co.kr/news/view/1574459/ (대한상의 K성장 시리즈(7), 제조기업 504개사 — 경영에 AI 미활용 82.3%, 투자 비용 부담 73.6%, 대기업 49.2% vs 중소 4.2%, 2025-11-18)
- [3] https://www.enetnews.co.kr/news/articleView.html?idxno=52721 · https://www.kyungjeilbo.com/view/20260723121104873 (한수원 — 폐쇄망 자체 플랫폼 Hy-NuRI에 한컴어시스턴트 연동·결합, 2026-07-23 보도. 최종 승인은 담당자 수행 — 초안·검색 보조 수준)
- [4] https://www.etnews.com/20250930000319 (국정원 국가망보안체계(N²SF) 정식판 2025-09-30 — 데이터 등급별 생성형 AI·클라우드 허용, "AI 강국 구현의 마중물". 공식 발표에 대한 보도)
- [5] https://www.fsc.go.kr/no010101/82885 (금융위 망분리 개선 로드맵 2024-08-13 — 샌드박스로 내부망 생성형 AI 활용, 단계적 완화 착수)
- [6] https://arxiv.org/abs/2305.05862 (Queen's·J.P. Morgan AI Research(2023-05-10) — GPT-4·ChatGPT가 금융 특화 BloombergGPT(2023-03-30 공개)를 비교 가능 과제 대부분(NER 제외)에서 능가. 단 과제 특화 파인튜닝 소형 모델은 좁은 과제에서 GPT-4 우위 — 역할 구분의 근거)
- [7] https://en.wikipedia.org/wiki/Llama_(language_model) (Llama 출시 연표 — 2024년 2~4개월 간격 버전, 메이저 세대 9~12개월, Llama 4(2025-04) 이후 15개월+ 공백. 3차 출처·Meta 공식과 교차)
- [8] https://epoch.ai/blog/open-models-report (Epoch AI 2024-11-04 — 최고 오픈 모델의 벤치마크 시차 5~22개월(90% CI)·컴퓨트 약 15개월, 역사적 관측이며 Epoch 자체는 축소 전망)
- [9] https://hai.stanford.edu/ai-index/2025-ai-index-report (AI Index 2025 — Chatbot Arena 최상위 오픈-클로즈드 격차 8.04%(2024-01)→1.70%(2025-02), 단일 리더보드·최상위 모델 기준)
- [10] https://arxiv.org/abs/2506.02153 (NVIDIA Research 주도 포지션 페이퍼(2025-06-02) — "SLM 기본 + LLM 선별 호출" 이기종 아키텍처 권고. 실증 벤치마크 아닌 주장·권고 논문, 저자 이해관계 병기)
- [11] https://security.apple.com/blog/private-cloud-compute/ · https://www.apple.com/newsroom/2024/06/introducing-apple-intelligence-for-iphone-ipad-and-mac/ (Apple 2024-06-10 — 온디바이스/자체 클라우드 자동 2계층 + 사용자 동의 옵트인 ChatGPT 연동의 실질 3겹)
- [12] https://www.etnews.com/20250804000292 · https://openai.com/index/samsung-and-sk-join-stargate/ (독자 파운데이션 모델 정예팀 5개 선정(2025-08-04)과 삼성·SK-OpenAI 스타게이트 LOI(2025-10-01) 병행 — 월 최대 90만 장 DRAM 웨이퍼 스타트 수요 목표(OpenAI 발표 기준, 의향서))
- [13] https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/ · https://arxiv.org/abs/2503.14499 (METR — 50% 성공 시간 지평 약 7개월마다 2배(2019~), 2024 이후 가속 가능성, NeurIPS 2025 채택. 동시에 신뢰도 절벽: 4분 이하 ~100% vs 4시간 초과 <10%, 80% 기준 지평은 50% 기준의 1/4~1/6 — 외삽·외적 타당도 한계 저자 명시)
- [14] https://metr.org/blog/2026-06-26-gpt-5-6-sol/ (METR GPT-5.6 Sol 사전배치 평가 — 50% 지평 점추정 11.3시간(95% CI 5~40, 치팅=실패 처리), METR 스스로 "견고한 측정 아님" 명시)
- [15] https://epoch.ai/trends (Epoch AI 대시보드 — 학습 컴퓨트 연 5배(2020~), ECI 연 15.5pt(2024-04경~, GPT-4→o1 폭), 학습 비용도 7개월마다 2배. Epoch 자체 추정 기준)
- [16] https://hai.stanford.edu/ai-index/2026-ai-index-report (AI Index 2026 — SWE-bench Verified 60%→100% 부근(1년), OSWorld 12%→약 66%(여전히 약 1/3 실패), 생성형 AI 3년 만에 인구 53% 도입(PC·인터넷보다 빠름), 설문 조직 88% 도입, 미국 소비자 잉여 추정 연 $172B)
- [17] https://jack-clark.net/2022/11/28/import-ai-310-alphazero-learned-chess-like-humans-learn-chess-capability-emergence-in-language-models-demoscene-ai/ · https://jack-clark.net/2025/12/22/import-ai-438-cyber-capability-overhang-robot-hands-for-human-use-and-the-plumbing-required-for-ai-chip-design/ (Jack Clark(Anthropic 공동창업자 — 이해관계 병기) capabilities overhang, 2022-11~2025-12 반복 관찰. "under-elicited" 직접 표현은 438호)
- [18] https://www.dwarkesh.com/p/satya-nadella (Nadella 2025-02-19 — 지식노동 에이전트 병목 질문에 "The real issue is change management or process change", "nonsensical benchmark hacking to me". AI 판매자 이해관계 병기)
- [20] (결번 — AI Index 2026 도입 반례는 [16]에 병합)
- [19] https://knightcolumbia.org/content/ai-as-normal-technology (Narayanan·Kapoor 2025-04-15 — "확산 속도는 개인만이 아니라 조직·제도가 적응하는 속도에 본질적으로 묶인다", 전기 다이나모 약 40년 지체(Paul David). 저자들은 성능 곡선 가파름 자체에 회의적 — 후반부만 지지하는 출처)
- [21] https://www.sequoiacap.com/article/ais-600b-question/ (Sequoia David Cahn 2024-06-20 — "AI's $200B question is now AI's $600B question", "The $125B hole is now going to become a $500B hole"(전년 2023-09 추정 대비). **1차 원문 대조 완료, 확인일 2026-07-25** — 미확인 딱지 해제. 산식은 "엔비디아 런레이트 매출 예상치 ×2(데이터센터 총원가) ×2(50% 매출총이익 반영)"의 봉투 뒷면 추정이며, AI 투자자 이해관계·2024년 중반 수치임은 그대로 유의)
- [22] https://www.youtube.com/watch?v=bafYZGklSQg (Sutskever NeurIPS 2024(2024-12-13, 당시 SSI 창업자) — "Pre-training as we know it will unquestionably end", 데이터는 "AI의 화석연료". AI 둔화 선언이 아니라 사전학습 패러다임 전환 선언)
- [23] https://en.wikipedia.org/wiki/GPT-5 · https://techcrunch.com/2025/08/08/sam-altman-addresses-bumpy-gpt-5-rollout/ (GPT-5(2025-08-07) — MIT TR "무엇보다 다듬어진 제품", 초기 테스터 도약 축소 체감 보도, 출시 직후 반발·Altman 라우팅 해명)
- [24] https://arxiv.org/abs/2412.14161 · https://arxiv.org/abs/2505.18878 · https://www.dwarkesh.com/p/andrej-karpathy (신뢰성 병목 — CMU TheAgentCompany(에이전트 과업 과반 미완수), Salesforce CRMArena-Pro(멀티턴 ~35%·기밀 인식 근제로), Karpathy 2025-10-17 "They're cognitively lacking and it's just not working"·"decade of agents". Karpathy는 확산 지체론도 동시 지지)
- [25] https://en.wikipedia.org/wiki/AI_bubble (NBER 계열 "기업 90% 무영향"(2026-02 보도) — 원 워킹페이퍼 미특정, **미확인 딱지**. Capex 규모·회의/옹호 실명 발언 집약 확인용 — 개별 인용 전 1차 기사 재확인 필요)
- [26] https://finance.yahoo.com/news/ai-boom-early-bubble-phase-162430527.html (Dalio — AI 붐 "버블 초기 단계") · https://finance.yahoo.com/news/ai-boom-unsustainable-unless-tech-105907536.html (Deutsche Bank 2025-09 리서치 노트 — "포물선형" 지출 없이는 지속 불가, AI capex가 미국을 침체 밖으로 붙들고 있음. 같은 보도에 병기된 Bain & Co의 매출 부족 $800B 추정은 별개 기관 추정이라 별도 확인 대상) · https://www.cnbc.com/2025/10/29/powell-says-ai-different-from-dotcom-major-source-gdp-growth.html (Powell 2025-10-29 FOMC 기자회견 — "these companies … actually have earnings", 닷컴은 "기업이라기보다 아이디어였고 분명한 버블") · https://www.fortune.com/2025/10/14/jamie-dimon-ai-bubble-territory-high-asset-prices-jpmorgan (Dimon 2025-10-14 Fortune MPW 서밋 — "AI itself is real", "You can't look at AI as a bubble, though some of these things may be in the bubble", 우려 대상은 자산가격 일반: "some asset prices are high, in some form of bubble territory") · https://www.goldmansachs.com/insights/articles/why-ai-companies-may-invest-more-than-500-billion-in-2026 (Goldman — 하이퍼스케일러 capex의 제약은 현금흐름·재무여력이 아니라 공급 병목·투자자 수용도) (**실명 스탠스는 1차 확인 완료, 확인일 2026-07-25 — 후속 수정 173.** 당초 [25] 집약 출처 경유로 Dimon을 회의론에 넣은 것은 오분류였고 Morgan Stanley는 양쪽 발언이 모두 있어 어느 쪽에도 세우지 않는다. 단 **금액 수치**(메가캡 $1.1조·Morgan Stanley $3조·Goldman $1.1조/2027 등)는 여전히 집약 경유이거나 은행 자체 전망이라 확정 인용 금지)
- [27] https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027 (Gartner 2025-06-25 — 에이전틱 프로젝트 40%+ 취소 예측·"agent washing". 원문 403 — 재확인 필요 딱지)
- [28] https://www.microsoft.com/en-us/worklab/work-trend-index/ai-at-work-is-here-now-comes-the-hard-part (Microsoft·LinkedIn WTI 2024(31개국 31,000명) — 파워 유저의 1위 예측 변수는 실험 성향(+68%), 회사 AI 교육 수혜율 39%. Copilot 판매자 자체 조사·상관관계 기준)
- [29] https://www.nber.org/papers/w32966 (Bick·Blandin·Deming — 미국 성인 ~40% 사용(2024년 말), 업무 주1회+ 23%·매일 9%, 시간 절약 총 노동시간의 1.4%(사용자 평균 약 5.2%) — 고강도 소수 집중)
- [30] https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ (METR RCT — 프롬프팅 경험 수십~수백 시간 개발자도 새 도구 환경에서 19% 저속, 50시간+ 학습 효과 배제 불가(불확실 구간 하한). 16명 소표본·성숙 코드베이스 특수 조건 — 8장 r8-2와 동일 출처)
- [31] https://www.gov.uk/government/publications/microsoft-365-copilot-pilot-dbt-evaluation-report (영국 DBT 공식 평가(2025-08-28, 라이선스 1,000개) — 자기주도 2시간+만 만족·추천 유의(99%), 공식 교육 세션은 비유의(5h+ 만족도 p=0.078 경계적 예외), 일평균 활성 21%(근무일 30%), "시간 절약→생산성 향상 증거 못 찾음"(참가자 체감 절약 보고는 병존))
- [32] https://www.gov.uk/government/publications/microsoft-365-copilot-experiment-cross-government-findings-report/microsoft-365-copilot-experiment-cross-government-findings-report-html (영국 범정부 실험(12개 기관 20,000명) — 자가보고 일 26분 절약, 체인지매니지먼트·롤아웃 후 채택 83%)
- [33] https://www.gov.uk/government/publications/evaluation-report-phase-3-trial-of-microsoft-copilot/evaluating-the-impact-of-microsoft-copilot-in-hmrc (HMRC 3차 트라이얼(2026-07-09 발표) — 사용자 64% "사용이 늘었다", 자가보고 주 60분 절약(20% 하향 조정), 참여자 과제로 "배울 시간" 기록)
- [34] https://www.nber.org/papers/w33777 (Humlum·Vestergaard, 개정판 제목 "Still Waters, Rapid Currents"(구제목 "Large Language Models, Small Labor Market Effects") — 덴마크 노출 직군, 2년 후 소득·근로시간 정밀 null(2% 초과 기각). 단기 지표 한정 — 저자 프레이밍은 "임금 전에 업무 구조가 먼저 재편")
- [35] https://www.nber.org/papers/w34255 (OpenAI·Chatterji 외 — ChatGPT 세계 성인 ~10% 채택(2025-07), 비업무 비중 53%→73%(2024-06→2025-06). 소비자 플랜 표본·저자 다수 OpenAI 소속)
- [36] https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/ (MIT NANDA 'State of AI in Business 2025' — 파일럿 ~5%만 급속 매출 효과, 원인은 "학습 격차", 구매·파트너십 성공률 약 67%(내부 구축은 그 약 1/3). 비동료심사 예비 보고서·방법론 논쟁·원본 비공개 전환 — 단독 근거 사용 금지)
- [37] https://www.microsoft.com/en-us/microsoft-365/blog/2025/01/16/copilot-is-now-included-in-microsoft-365-personal-and-family/ (Microsoft 2025-01-16 — 소비자 Copilot을 M365 기본 번들로 전환(미국 월 $3 인상), Copilot 접근이 구독의 주요 사유 중 하나(a top reason)라고 주장)
- [38] https://salesforcedevops.net/index.php/2025/05/15/salesforce-shifts-to-agentforce-flex-credits/ · https://www.salesforce.com/news/press-releases/2025/05/15/agentforce-flexible-pricing-news/ (Agentforce — "대화당 $2"(2024-10 GA) 예측 불가 반발 후 약 7개월 만에 액션당 $0.10 Flex Credits 신설(기존 SKU 병행 유지), 2025-05-15)
- [39] https://www.techmonitor.ai/digital-economy/ai-and-automation/gartner-forecasts-30-abandonment-rate-for-generative-ai-projects-by-2025 · https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025 (Gartner 2024-07-29 — GenAI 프로젝트 최소 30% PoC 후 폐기 예측(2025년 말까지). 예측치 — 사후 실측 아님)
- [40] https://www.sec.gov/Archives/edgar/data/1364954/000136495425000011/a9901-financialresultsq420.htm · https://www.cnbc.com/2025/02/24/chegg-sues-google-for-hurting-traffic-as-it-considers-alternatives.html (Chegg 2025-02-24(제소·실적·전략 검토 동시 발표) — FY24 매출 $617.6M(-14%), Q4 구독자 360만(-21%), 비구독 트래픽 -49%(2025-01). 순손실 $837.1M은 손상차손 포함 회계 결과 — 수요 잠식 직접 지표와 구분)
- [41] https://techcrunch.com/2025/03/04/klarna-ceo-doubts-that-other-companies-will-replace-salesforce-with-ai/ (Klarna CEO 정정(2025-03-04) — "Salesforce의 종말이 아니다, 오히려 반대일 수 있다", 실체는 Neo4j 등 내부 스택 데이터 통합 + 일부 대체 SaaS 전환)
- [42] https://www.customerexperiencedive.com/news/klarna-reinvests-human-talent-customer-service-AI-chatbot/747586/ (Klarna 2025-05-09 — "비용이 지나치게 지배적 기준이 되며 품질 저하" 인정, 인간 상담 재투자(긱 방식 채용 파일럿). AI는 여전히 문의 2/3 처리 — 8장 Klarna 인용(r8-10)의 상세 후속)
- [43] https://www.cxtoday.com/customer-analytics-intelligence/microsoft-ceo-ai-agents-will-transform-saas-as-we-know-it/ (Nadella BG2 팟캐스트(2024-12-12 공개) — 비즈니스 앱이 에이전트 시대에 "probably" 붕괴, 로직이 AI 계층으로 이동하면 백엔드 교체. 헤지된 전망·업계 반박 해석 존재)
- [44] https://news.microsoft.com/2025/01/29/microsoft-cloud-and-ai-strength-drives-second-quarter-results-2/ (Microsoft FY25 Q2(2025-01-29) — "AI 사업 연환산 런레이트 $13B 돌파, +175%"(Nadella). 런레이트·회사 자체 정의 — Azure AI 인프라·API 대거 포함)
- [45] https://futurumgroup.com/insights/servicenow-q4-fy-2025-earnings-highlight-ai-platform-momentum/ (ServiceNow 2025 Q4(실적 발표 2026-01-28) — Now Assist ACV $600M 돌파·$1M+ 딜 35건. 본체 구독매출 대비 약 4~5% — 공식 프레스룸 403이라 애널리스트 전재 확인)
- [46] https://investor.salesforce.com/news/news-details/2025/Salesforce-Reports-Record-Second-Quarter-Fiscal-2026-Results/default.aspx (Salesforce Q2 FY26(2025-09-03) — Data Cloud+AI ARR $1.2B 초과(+120%), Agentforce 계약 12,500건+(유료 6,000건+). 연매출의 약 3%·회사 성장률 10% — 양면 해석 필수)
- [47] https://menlovc.com/2024-the-state-of-generative-ai-in-the-enterprise/ (Menlo 2024-11(ITDM 600명) — 기업 GenAI 지출 $13.8B(6배↑), 앱 계층 $4.6B(8배↑). AI 투자자 이해관계·build 47% vs buy 53%(내부 구축 비중은 오히려 급증) 병기)

§2 뒤처짐의 대가 — 후속 수정 173 신규 확보 (확인일 2026-07-25)

- [48] https://www.ifo.de/en/cesifo/publications/2019/working-paper/robots-and-firms · https://ideas.repec.org/a/oup/econjl/v131y2021i638p2553-2584..html (Koch·Manuylov·Smolka, *The Economic Journal* 131(638):2553–2584(2021), 스페인 제조업 패널 1990~2016 — 로봇 도입 기업 산출 +20~25%(4년 내)·노동비용 비중 -5~7%p·순고용 +10%, 초록 결론부는 "미도입 기업의 상당한 고용 손실 + 미도입→도입 기업으로의 생산성 향상형 노동 재배치". **초록 1차 확인**(CESifo 워킹페이퍼판 전문 초록 대조). 초록에 exit·market share 표현은 없음 — 2차 요약의 "최저 생산성 미도입 기업 퇴출" 표현은 원문 본문 대조 미완이라 미채택)
- [49] https://ideas.repec.org/a/eee/jfinec/v151y2024ics0304405x2300185x.html · https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3651052 (Babina·Fedyk·He·Hodson, *Journal of Financial Economics* 151(C)(2024) — 이력서 기반 기업별 AI 투자 측정, "AI-investing firms experience higher growth in sales, employment, and market valuations… AI-powered growth concentrates among larger firms and is associated with higher industry concentration". **초록 1차 확인**. 퇴출·폐업은 측정 대상이 아니며, 성장 지표는 매출·고용·기업가치이지 시장점유율이 아님 — 인용 시 구분할 것)
