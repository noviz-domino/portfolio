# 김민석 | AI 에이전트 엔지니어 · FDE

**AI가 할 일, 코드가 막을 일, 사람이 승인할 일을 나눠서 에이전트를 만듭니다.**

은행 상담, 코드 보안 점검, 인수 실사, 고객 응대처럼 틀리면 곤란한 일에 AI를 붙여 왔습니다. 2024년 대학에서 흩어진 법령을 찾아 주는 법률비서를 만들며 시작했습니다. 2026년 7월부터는 에이전트 과정을 들으며 배운 것을 프로젝트로 하나씩 만들고 있습니다.

이 저장소에는 [포트폴리오 사이트](https://noviz-domino.github.io/)에서 소개한 프로젝트의 주요 코드를 모아 두었습니다.

[학습 기록](https://github.com/noviz-domino/TIL) · [LinkedIn](https://www.linkedin.com/in/kim-min-seok-domino/) · noviz2025@gmail.com

## 먼저 볼 프로젝트

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/capamerica.jpg" alt="캡아메리카뱅크의 홈 화면과 AI 상담 화면">

**캡아메리카뱅크** · 은행 상담

말로 조회하고 이체를 요청하는 가상 은행 앱입니다. 에이전트가 쓰는 도구 19개 가운데 이체를 실행하는 도구는 없습니다. 돈은 사용자가 PIN으로 승인해야 움직입니다.

[데모](https://capbanks.duckdns.org/app/) · [코드](https://github.com/noviz-domino/avengers-bank-noviz) · [만든 과정](docs/case-studies/capamerica.md)

</td>
<td width="50%" valign="top">

<img src="assets/threat-kg.jpg" alt="Threat KG가 예제 프로젝트를 점검한 화면">

**Threat KG** · 코드 보안 점검

회사 코드를 밖으로 보내지 않고 개발자 PC 안에서 점검하는 에이전트입니다. 공개 보안 자료를 통째로 받아 대조하고 발견마다 근거와 지금 할 일 하나를 알려 줍니다.

[만든 과정](docs/case-studies/threat-kg.md) · 코드 비공개

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/kick-the-tires.jpg" alt="Kick the Tires의 인수 실사 개요 화면">

**Kick the Tires** · 인수 실사

회사를 사기 전에 파는 쪽이 부른 가격이 맞는지 따져 보는 앱입니다. 혼자 참가한 공모전에서 상위 5%에 들었습니다.

[데모](https://ktt-w66x.axhub.app) · [만든 과정](docs/case-studies/kick-the-tires.md) · 코드 비공개

</td>
<td width="50%" valign="top">

<img src="assets/contest-radar.jpg" alt="Contest Radar의 공모전 목록 화면">

**Contest Radar** · 공모전 수집과 추천

여러 사이트의 공모전을 매일 모아 요약하고 준비 계획까지 짜 주는 사이트입니다. 제가 참가한 공모전도 대부분 여기서 찾았습니다.

[사이트](https://contest-radar-eta.vercel.app) · [만든 과정](docs/case-studies/contest-radar.md) · 코드 비공개

</td>
</tr>
</table>

## 다른 프로젝트

| 분야 | 프로젝트 |
|---|---|
| 업무 자동화 | [ReplyGate](projects/replygate/) · AI가 고객 답변 초안을 쓰고 담당자가 승인해야 메일이 나갑니다. [만든 과정](docs/case-studies/reply.md)<br>[금융 뉴스 브리핑](projects/n8n-finance-news-briefing/) · 매일 아침 금융 기사를 골라 요약해 보냅니다.<br>[고객 문의 분류](projects/n8n-voc-analysis-agent/) · 문의를 자동으로 나누고 급한 건만 알립니다. |
| 문서 검색 | [금융 문서 RAG Agent](https://github.com/noviz-domino/financial-rag-agent) · 금융 PDF에서 답을 찾아 파일 이름과 쪽을 함께 알려 줍니다. 3인 팀. [만든 과정](docs/case-studies/rag.md)<br>[법률비서](projects/legal_secretary/) · 질문과 관련된 법 조항을 찾아 그 근거로 답합니다. 2024년 대학 캡스톤으로 만들었고 지금 새로 짜고 있습니다.<br>[검색 설정 비교 실험](projects/rag-experiment-script/) · 설정을 바꿔 가며 검색 결과를 비교합니다. |
| 에이전트 | [종합소득세 신고 준비](projects/multi-agent-tax-prep/) · 조사, 기획, 검토 담당이 신고 준비물을 나눠 챙깁니다.<br>[가계부](projects/personal-budget-ai-agent/) · 말로 수입과 지출을 기록합니다. |
| 공모전 | 국부펀드 KIC AI 에이전트 공모전 · 개인 참가. 대회 규정에 따라 코드와 자료는 공개하지 않습니다. |
| 웹 · 앱 | [토익 단어 앱](projects/englishWordApp/) · 토익 단어를 듣고 퀴즈로 외우는 안드로이드 앱입니다. [Google Play](https://play.google.com/store/apps/details?id=com.voca.englishwordapp)<br>[MealMate](projects/mealmate/) · 냉장고 재료로 며칠치 식단을 짜 줍니다. [데모](https://mealmate-inky.vercel.app)<br>[가봐야 알지](projects/go-eat/) · 검색해도 안 나오는 시골 맛집을 기록합니다. [데모](https://go-eat-noviz.vercel.app) |
| 게임 · 실험 | [스쳐야 산다](https://github.com/noviz-domino/cosmic-grazer) · 브라우저에서 바로 하는 탄막 게임입니다. [해 보기](https://noviz-domino.github.io/cosmic-grazer/)<br>[외교의 신](projects/god-of-diplomacy/) · 대통령이 되어 외교 위기를 풀어 가는 텍스트 게임입니다.<br>[데이터 가치 실험](https://github.com/noviz-domino/data-value-sandbox) · 어떤 데이터를 모아야 예측이 되는지 공개 데이터와 합성 데이터로 재 봤습니다. [열어 보기](https://noviz-domino.github.io/data-value-sandbox/) |

## 기술

| 분야 | 사용하는 기술 |
|---|---|
| AI 에이전트 | LangGraph · LangChain · MCP · Tool Calling · Gemini |
| 모델 학습 | PyTorch · Hugging Face · LoRA · Neo4j |
| 문서 · 검색 | PDF 전처리 · Vector Search · RAG 평가 |
| 백엔드 | Python · FastAPI · SQL · PostgreSQL |
| 웹 · 앱 · 자동화 | Next.js · Kotlin · n8n |
| 배포 · 운영 | Docker · GitHub Actions · AWS |

AI와 함께 구현하고 코드가 어떻게 동작하는지 직접 읽으며 파악합니다. 도구를 어떻게 쓰는지는 [AI 도구를 운용한 방식](docs/agent-workflow.md)에 적었습니다.

## 교육과 자격

- 멀티캠퍼스 AI 에이전트 엔지니어 트랙 984시간 (2026.07 – 2027.01, 수강 중)
- 정보처리기사 (2026.12)

---

`projects/`에는 공개할 수 있는 프로젝트의 주요 코드가 있습니다. 주석이나 문서에 나오는 기획서와 개발일지는 올리지 않았습니다. 따로 저장소가 있는 프로젝트는 링크한 저장소가 최신입니다. 은행과 금융 프로젝트의 계좌와 거래는 모두 가상 데이터입니다.
