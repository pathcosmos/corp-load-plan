# 12 조직 전체 AI 도입 프로그램 설계

> Stage 1 — 분석 문서 (독자: 작성자 본인)
>
> **관련 문서**
> - 정본 브리프: [01 전략 브리프](./01-strategy-brief.md)
> - 선행: [05 사내 전파](./05-internal-adoption.md) · [10 개인의 AI 실무 규율에서 조직 역량으로](./10-individual-to-org-capability.md)

질문 5(사내 전파)를 완성한다. 조직 규율의 확산에는 누가 실행 주체가 되고, 어떤 조직 구조·리듬으로 부서 간 충돌 없이 퍼뜨리며, 무엇으로 성과를 측정할지가 함께 필요하다. 확인일 2026-07-22.

---

## 0. 규모의 함정 먼저 — 대기업 사례를 그대로 이식하면 안 된다

AI CoE(Center of Excellence)·챔피언 네트워크에 관한 근거 대부분은 대기업(수천~수만 명) 사례에서 나온다. 100~500인 규모의 엄밀한 사례 연구는 희박해, 각 항목을 우리 규모에 맞게 옮겨 적용해야 한다.

## 1. 조직 형태 — CoE가 아니라 "경량 가상 CoE"

중앙집중형·연합형(federated)·허브-스포크(hub-and-spoke) 3대 운영모델과, Dataiku가 제시하는 5단계 스펙트럼(사일로형 → CoE → 허브-스포크 → 가속센터 → 임베디드형)이 표준 분류다.<sup>[1]</sup> AI 스케일에 성공한 기업은 동종 기업보다 전사 공통 AI 조직(허브)을 두고 있을 가능성이 3배, 모델 구축·인사이트 해석·신규 AI 역량 배포에 대한 명확한 방법론을 갖췄을 가능성은 2.5배 높다 — 원출처는 Dataiku가 아니라 HBR 2019(Fountaine 외, "Building the AI-Powered Organization")이며, 유료 장벽을 우회해 원문을 직접 확인한 결과다. 자주 인용되는 "3배"는 허브-스포크 전체 구조가 아니라 정확히는 "허브 보유" 자체에 대한 확률이다[2]. IBM 기업가치연구소(IBV)·두바이미래재단 조사(2025-07-15)는 중앙형·하이브리드 허브-스포크 운영모델을 쓰는 조직에서 ROI가 최대 36% 높다고 보고하나 표본 크기는 공개되지 않아 **plausible**로 다룬다[3][4].

**우리 규모(100명)에 대한 함의**: 이 회사는 이미 그 허브에 해당하는 제조AI연구소를 갖고 있다 — 관건은 새 조직을 만드는 게 아니라 이 부서를 통해 각 부서에 기법을 실제로 전파하는 것이다. 500인 미만 조직에는 업계 실무 가이드가 일관되게 **중앙집중형**을 권한다 — 유스케이스가 아직 균질하고 여정 초기이기 때문이다[5]. 중견 규모의 실제 패턴은 "가상(virtual) CoE"다 — 인력 확충이 아니라 절차에 투자하는 방식이다[6]. 전통적 CoE가 "성과 대신 파워포인트를 만드는 위원회"로 변질하는 위험도 실무자들 사이에 공유되는 경고다(미검증·의견 수준)[6]. 오히려 중소·중견 조직이 사일로가 적고 의사결정이 빨라 대기업보다 유리한 위치에 있다는 관측도 있다[7]. **결론: 우리는 새로 CoE 부서를 만들지 않는다 — 제조AI연구소를 허브로 삼아, 겸직 리더 1~2명 + 부서별 소규모 운영위 + 공통 체크리스트로 각 부서에 전파하는 데서 시작한다.**

## 2. 챔피언 네트워크 — 이론과 데이터가 갈라지는 지점을 정확히 표기한다

**학술적 근거(확실)**: 로저스(Rogers)의 혁신 확산 이론(1962년 초판, 2003년 5판)은 채택자를 혁신가 2.5%·초기채택자 13.5%·초기다수 34%·후기다수 34%·지각수용자 16%로 분류하고, 혁신가+초기채택자를 합한 **약 15~16%가 자기증식형 확산의 임계점**이라 밝힌다. 개인의 채택은 지식→설득→결정→실행→확인의 5단계를 거치며, 핵심은 "사람들이 비용편익 계산이 아니라 자신과 비슷한 사람이 채택하는 것을 보고 채택한다"는 사회적 과정이라는 점이다[8]. 챔피언 네트워크는 이 이론이 말하는 **오피니언 리더**를 의도적으로 지정하는 것이다.

**"챔피언이 하향식 지시보다 낫다"는 인과 주장 자체는 확실이 아니라 개연적으로 다뤄야 한다.** "챔피언 프로그램이 지속 사용률 2.1배"라는 벤더 통계[9]나 "동료를 AI 학습의 1순위 경로로 꼽는 비율 69%"라는 BCG 인용은 1차 보고서에서 확인하지 못해 **미확인**으로 남긴다. 대신 확실한 근거는 동료 학습 자체의 존재다 — 맥킨지 "Superagency in the workplace"(2025-01)는 직원의 약 절반이 공식 교육을 최선의 방법으로 꼽으면서도 실제로는 **70% 이상이 유튜브·개별 학습으로 독자적으로 AI를 익히고 있으며, 공식 교육에 접근 가능한 인원은 3분의 1뿐**이라고 밝힌다[10] — 챔피언 네트워크는 이 공백을 메우는 구조다. BCG "AI at Work 2025"(2025-06)는 **10-20-70 원칙**(알고리즘 10%·데이터/기술 20%·사람/프로세스/문화 70%)을 제시하고, 정기 사용자 비율은 전체 72%이나 현장 실무자는 51%에 정체돼 있으며, 교육 5시간 이상 이수자는 79%가 정기 사용자가 되는 반면 5시간 미만은 67%에 그친다고 보고한다. BCG는 "가장 신뢰받는 인물을 챔피언으로 뽑으라"고 권한다 — 영향력은 직급이 아니라 동료 신뢰에서 나오기 때문이다[11].

**실행 케이던스(근거 있으나 성과 데이터는 없음)**: GitHub의 사내 AI 챔피언 활성화 가이드는 자원 기반 선발("가장 열의 있는 사람이 손을 든다"), 킥오프 후 **월간 체크인**, 주당 30~60분 시간 배정, 형식적 인센티브보다 **인정(recognition)** 중심을 권한다[12]. 운영위(방향) + 실행그룹(집행) + 분산 챔피언망(현장 실험) 3단 구조와, 한 팀에서 먼저 증명한 뒤 플레이북화해 확산하는 "등대 팀(lighthouse site)" 접근이 100명 규모에 맞는 형태다[13].

**결론: 자원자 기반 부서별 챔피언 지정, 주 30~60분, 월간 체크인, 인정 기반 보상, 목표는 15% 임계점 확보다.**

## 3. 부서 간 조화 — 사일로를 막는 것은 사람이 아니라 공유 플랫폼과 방침이다

가장 단단한 근거는 Google/DORA "2025 State of AI-Assisted Software Development"(2025-09-24, 기술직 약 5,000명 조사 + 정성 인터뷰 100시간 이상)다. 7대 역량 중 **"명확하고 공유된 AI 방침"**(조직 전체가 같은 원칙을 따른다는 심리적 안전감)과 **"양질의 내부 플랫폼"·"AI가 접근 가능한 내부 데이터"**가 사일로를 막는 핵심 메커니즘이며, 조사 대상의 90%가 이미 최소 1개 플랫폼을 도입했고 플랫폼 품질과 AI 가치 실현 사이에 직접적 상관관계가 있다고 보고한다. 보고서의 결론은 "가장 큰 수익은 AI 도구 자체가 아니라 내부 플랫폼의 품질·워크플로 명확성·팀 정렬에 대한 전략적 투자에서 나온다"는 것이다[14][15]. 부서·개인마다 쓰는 도구는 달라도 된다 — **사일로를 막는 것은 도구 통일이 아니라, 노하우를 자산화·평가할 수 있는 공통 규약**이다.

거버넌스 층에서는 맥킨지 "The State of AI"(2025)가 위험 등급별 승인 매트릭스, 사전 승인된 도구·데이터셋, 프롬프트·출력 로깅, 정의된 롤백 절차를 권한다 — 조사 대상 51%가 AI 관련 사고를 경험했고, 고성과 조직은 휴먼인더루프(human-in-the-loop)·중앙 감독·경영진 책임 소재로 이를 관리한다[16]. 실천 층에서는 Wenger의 실천공동체(Community of Practice, 1990년대 초 Lave & Wenger, HBR 2000-01 Wenger-Snyder "Communities of Practice: The Organizational Frontier")가 이론적 기반이다 — 도메인·공동체·실천이라는 세 요소가 맞물려, 신참이 선임에게 배우고 한 사람의 발견이 전체로 퍼진다[17][18]. 이를 AI 실천에 적용한 "AI 길드" 형태(예: Spotify식 자율 크로스팀 길드)는 개념 자체는 확립돼 있으나, **AI 표준화에 대한 적용은 아직 엄밀히 연구되지 않은 신생 관행**임을 명시한다[19].

**결론: (1) 문서화된 단일 AI 방침, (2) 공유 플랫폼 + 공통 도구·프롬프트 카탈로그 + 위험등급 승인 체크리스트 — 도구 통일이 아니라 기록 형식의 통일, (3) 부서 간 실천공동체(길드), (4) 지원-기록 동의 체계로 노하우 축적을 지속 유도·평가 — 이 네 겹이 사일로를 막는 구조다.**

## 4. 성과 지표 — 개인 처리량이 아니라 조직 단위로 측정한다

[10 §4]가 이미 개인 생산성 체감의 신뢰 불가능성(METR 메타인지 격차)을 다뤘으므로 되풀이하지 않는다. 여기서는 조직 단위 지표만 정리한다.

- **DORA 4대 지표를 속도-안정성 짝으로 본다.** AI는 처리량(throughput)에는 긍정적이나, 테스트·버전관리·소규모 배치 같은 통제 장치가 없으면 배포 안정성(stability)에는 부정적으로 작용한다는 것이 2025년 DORA의 핵심 발견이다 — 안정성을 해치는 속도는 조직의 승리가 아니다[14].
- **팀 웰빙(마찰·번아웃)을 함께 본다.** DORA는 AI가 팀 마찰·번아웃에 측정 가능한 개선을 주지 못했다고 보고한다 — 이는 조직 시스템에 내재한 문제이므로 산출물 지표만으로는 보이지 않는다[14].
- **DORA 7대 역량을 선행지표로 삼는다** — 명확한 AI 방침, 건강한 데이터 생태계, AI 접근 가능 데이터, 강한 버전관리, 소규모 배치, 사용자 중심성, 양질의 내부 플랫폼의 존재/부재를 정기 점검한다[14][15].
- **워크플로 침투도를 라이선스 보급률 대신 쓴다.** 맥킨지는 "몇 명이 로그인 계정을 가졌는가"가 아니라 "AI가 특정 업무 흐름에서 기본 경로가 됐는가"를 측정하라고 권한다 — 88%가 AI를 쓰지만 기업 단위 EBIT 효과를 보고하는 곳은 39%뿐이고, EBIT 효과 5% 이상인 "고성과" 조직은 6%에 불과하며, 차이를 가르는 것은 도구 배포가 아니라 워크플로 재설계다[16].
- **워크플로 재설계 범위를 추적한다.** 가트너(2025-10-27, 관리자 1,973명 조사)는 AI를 배포만 하는 부서보다 **일하는 방식 자체를 재설계한 부서가 매출 목표 초과 달성 확률이 2배**라고 보고한다[20]. 2026-04-16 발표는 성공적인 AI 조직이 데이터·분석 기반에 최대 4배 더 투자한다고 덧붙인다[21].
- **사업모델 보정**: 우리는 여러 시스템을 묶어 계약하는 SI 사업모델이라 AI 관련 EBIT을 단일 라인으로 분리하기 어렵다. 대신 전문서비스 업계 표준 벤치마크인 SPI Research "Professional Services Maturity™ Benchmark"(18년째 연례 발간, 서비스·프로젝트 조직 5만여 곳이 참고, 156개 핵심성과지표 추적)의 **프로젝트 총이익률(업계 목표 35~50%, 2025년 데이터 37.7%)·가동률(중견기업 65~75%, 상위권 75%+)·직원당 매출(목표 $150~250K, 2025년 데이터 $168K)**을 대리 지표로 쓰고, AI 도입 전후로 이 세 수치의 변화를 추적한다[22] — 다만 이 세 지표를 "AI 영향의 대리 지표"로 쓰겠다는 매핑 자체는 SPI Research 원문에 없는 저자의 해석이다.

## 5. 100명 규모 실행안 — [05 §3]에 채워 넣는 구체안

[05 §3]의 5단계(역량 가시화 → 내부 도구 내재화 → 파일럿 → 자산화 규율 → 성과보고)에 다음을 조직 설계로 채운다.

1. **겸직 리더 1~2명 + 부서별 운영위**를 "내부 도구 내재화" 단계에 배치한다 — 신규 부서 신설이 아니라 기존 역할에 얹는다.
2. **부서별 자원 챔피언**을 지정한다 — 강제 지명이 아니라 자원 기반, 주 30~60분, 월간 체크인, 금전 인센티브보다 인정(사내 공유·소개) 중심.
3. **파일럿 1팀을 "등대 팀"으로 먼저 증명**하고([05 §3-3]의 파일럿 계정과 결합), 그 경험을 플레이북으로 만들어 확산한다 — 전사 동시 시행을 하지 않는다.
4. **공통 도구·프롬프트 카탈로그 + 위험등급 승인 체크리스트**를 하나로 문서화해 부서 무관 동일 기준으로 적용한다 — [10 §4-3]의 "산출물 검수 체크리스트"와 결합한다.
5. **분기별로 위 §4의 지표 세트(DORA 4대 지표·7대 역량·워크플로 침투도)를 리뷰**하고, [05 §3-5]의 성과보고 단계에 흡수한다.
6. **지원-기록 동의 체계**를 둔다 — AI 도구 라이선스·교육 시간 등의 지원을 받는 직원은 자신의 사용 기록(프롬프트·워크플로·발견한 패턴)이 4번 카탈로그에 자산으로 등록되는 데 동의하는 문서에 서명한다. 지원 내용과 그 대가로 기대되는 것(기록 남기기, 분기별 공유 세션 발표)을 규약으로 명시해 [10 §4-4]의 "도구 사용 규율 자체를 자산으로 남긴다" 실천과 연결하고, 2번의 챔피언 네트워크로 축적을 지속 유도한다. 5번의 분기 리뷰에서 이 축적분(재사용 가능한 프롬프트·워크플로·체크리스트 건수)과 팀 단위 생산성 기여도를 함께 평가한다 — 개인이 아니라 팀 단위로 본다는 위 §4의 원칙은 유지한다.

## 6. 균형과 한계

- CoE·챔피언 근거 대부분이 대기업 사례에서 나왔다는 것은 이 조사 자체의 구조적 한계다 — 100~500인 규모의 엄밀한 사례 연구가 희박하다. 위 §1·§2의 축소 적용 권고는 실무 가이드(벤더 수준)에 의존하며, 학술적으로 검증된 규모별 효과 크기가 아니다.
- "동료학습 69%", "챔피언 2.1배" 같은 구체적 배수는 미확인 또는 2차 출처이므로 사내 발표에서 확정 수치로 인용하지 않는다(허브 3배·방법론 2.5배는 HBR 원문으로 확인됨).
- 길드형 실천공동체를 AI 표준화에 적용하는 것은 이론적으로는 타당하나 아직 엄밀히 연구되지 않은 신생 관행이다.
- §4의 사업모델 지표 보정(SPI Research 벤치마크의 프로젝트 총이익률·가동률·직원당 매출을 AI 영향 대리 지표로 쓰는 것)은 지표 자체는 업계 표준이나, "AI 영향의 대리 지표"라는 매핑은 저자의 해석이며 파일럿 단계에서 실측으로 검증이 필요하다.
- §5-6의 "지원-기록 동의 체계"는 외부 근거가 아니라 저자 설계이며, 아직 시범 운영 전이다 — 동의 문서 양식·지원 범위·평가 기준은 파일럿 팀에서 먼저 실험하고 다듬어야 한다.

---

## 참고 자료 (확인일 2026-07-22)

- [1] https://www.dataiku.com/stories/blog/5-ai-operating-models-that-enable-scalable-success
- [2] https://hbr.org/2019/07/building-the-ai-powered-organization (Fountaine·McCarthy·Saleh, "Building the AI-Powered Organization"(HBR, 2019-07) — 유료 장벽을 우회해 PDF 원문 직접 확인: "companies that have implemented AI on a large scale are three times as likely as their peers to have a hub and 2.5 times as likely to have a clear methodology for creating models, interpreting insights, and deploying new AI capabilities" 원문 그대로 확인 — "3배"는 허브 보유 확률, "2.5배"는 방법론 보유 확률로 서로 다른 두 수치, 2026-07-24 확인)
- [3] https://www.intelligentcio.com/me/2025/07/15/caios-deliver-upto-36-higher-roi-on-enterprise-ai-ibm-dff-study/
- [4] https://www.ibm.com/think/news/rise-chief-ai-officer
- [5] https://www.articsledge.com/post/ai-center-of-excellence-coe (벤더 — 500인 미만 중앙집중형 권고)
- [6] https://aiassemblylines.com/post/ai-center-of-excellence (벤더 블로그 — "가상(virtual) CoE" 모델. "핵심 인원 4~8명"은 원문 FAQ "How much does it cost to build an AI CoE?"의 답변 "Most mid-market enterprises launch with a core team of four to eight people"를 원문 HTML 직접 대조로 확인 — 단일 벤더 블로그 출처, 2026-07-24 확인)
- [7] https://biztechmagazine.com/article/2026/02/how-small-businesses-can-build-ai-centers-excellence
- [8] https://www.ebsco.com/research-starters/technology/diffusion-innovations (Rogers 확산이론 개관)
- [9] https://aiassemblylines.com/post/ai-champions-program-enterprise-adoption (벤더 — "2.1배" 미확인 수치)
- [10] https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/superagency-in-the-workplace-empowering-people-to-unlock-ais-full-potential-at-work
- [11] https://www.bcg.com/publications/2025/ai-at-work-momentum-builds-but-gaps-remain (슬라이드: https://web-assets.bcg.com/fd/0d/bcc5dfae4cbaa08c718b95b16cf5/ai-at-work-2025-slideshow-june-2025-edit-02.pdf)
- [12] https://github.com/resources/insights/activating-internal-ai-champions
- [13] https://amitkoth.com/ai-champions-network-guide/ (벤더 — 3단 구조·등대 팀)
- [14] https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report
- [15] https://services.google.com/fh/files/misc/2025_dora_ai_capabilities_model.pdf
- [16] https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai
- [17] https://hbr.org/2000/01/communities-of-practice-the-organizational-frontier
- [18] https://infed.org/dir/welcome/jean-lave-etienne-wenger-and-communities-of-practice/
- [19] https://medium.com/@dneprokos/breaking-silos-with-qa-guilds-as-a-community-of-practice-9f4d85ebc6a4 (AI 길드 적용은 신생 관행 — 미검증)
- [20] https://www.gartner.com/en/newsroom/press-releases/2025-10-27-gartner-says-chros-must-become-an-enterprise-leader-of-how-work-should-change-in-the-ai-era
- [21] https://www.gartner.com/en/newsroom/press-releases/2026-04-16-gartner-says-organizations-with-successful-ai-initiatives-invest-up-to-four-times-more-in-data-and-analytics-foundations
- [22] https://spiresearch.com/ps-maturity-benchmark/ (SPI Research(Service Performance Insight) "Professional Services Maturity™ Benchmark" — 18년째 연례 발간, 서비스·프로젝트 조직 5만여 곳이 참고하는 업계 표준 벤치마크, 156개 핵심성과지표 추적. 2025년 데이터(2026년판 보고서) 기준 프로젝트 마진 37.7%(업계 목표 범위 35~50%)·직원당 매출 $168K(목표 범위 $150~250K)·가동률 중견기업 65~75%·상위권 75%+. 원문 PDF는 직접 접근 제한으로 2차 요약(aierpnav.ai)·교차 검색으로 확인, 2026-07-24 확인)
