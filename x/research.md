# 논문과 학습

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md) · 게시물 11편

연구 질문을 좁히고 근거를 대조하는 방법부터 실험 재현과 위성 영상 분석까지 다룬다. 책을 읽거나 수업 자료를 준비할 때 활용한 사례도 모았다.

- [연구가 막힌 지점으로 고르는 여섯 분야의 스킬](#six) · 중국어
- [연구 공백의 근거를 개요 단계에서 검사하기](#outline) · 중국어
- [초고에 반론을 제기하고 수정 결과까지 다시 읽기](#review) · 중국어
- [참고문헌에 DOI가 있어도 원제와 맞춰 보는 이유](#citation) · 중국어
- [강의를 볼 때는 알겠는데 혼자 풀면 막힌다면](#tutor) · 중국어
- [같은 문제를 조작 가능한 수업 자료와 해설 영상으로 만들기](#edulab) · 중국어
- [책 한 권에서 질문과 관련된 장만 불러오기](#books) · 스페인어
- [논문 백 편을 읽고도 문헌 검토가 막힐 때](#integrative-review) · 일본어
- [위성 영상의 식생 지수를 계산하기 전에 확인할 네 가지](#geoai) · 일본어
- [논문 재현 실험이 끝난 뒤 수치까지 맞았는지 확인하기](#replication) · 일본어
- [연구자 소개와 문체는 공통 지침에, 반복 작업은 스킬에 넣기](#academics) · 영어

---

<a id="six"></a>

## 연구가 막힌 지점으로 고르는 여섯 분야의 스킬

[@Chenfacai0 · X 원문](https://x.com/Chenfacai0/status/2107588207097614470) · 2026-10-07 · TwStalker

중국어 원문 중 “先弄清自己最卡哪一步”

설치해 둔 연구 스킬이 늘었는데도 손이 가지 않는다면 먼저 어느 단계에서 시간이 걸리는지 살펴보자. 연구 질문이 막힐 때와 결과를 그림으로 설명하기 어려울 때는 필요한 도구가 다르다.

| 연구 단계 | 원글에서 제안한 선택 |
| --- | --- |
| 연구 전반 | [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills)는 자료 조사부터 초안, 검토, 마무리를 잇는다. [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)는 오래 걸리는 머신러닝 실험을 이어서 관리하는 데 초점을 둔다. |
| 주제와 기여점 | [Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)는 지도교수에게 받을 만한 질문을 따라간다. [PaperSpine](https://github.com/WUBING2023/PaperSpine)은 기존 논문의 논리에서 저자가 그 질문을 던진 이유를 거슬러 올라가 보는 용도로 소개했다. |
| 분야별 분석 | [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)는 분야별 연구 도구를 모았다. 사회과학 실증 연구에는 [Auto-Empirical Research Skills](https://github.com/brycewang-stanford/Auto-Empirical-Research-Skills)를 골랐다. |
| 그림 | [Academic Figure Generator](https://github.com/dongzhuoyao/academic-figure-generator)는 원고 내용을 읽고 그림으로 보여 줄 요소와 작성 지시를 정리한다. |
| 집필과 편집 | [Nature Skills](https://github.com/Yuan1z0825/nature-skills)는 학술 표현과 도표 구성을, [AI Research Writing Skill](https://github.com/jin-s13/ai-research-writing-skill)은 머신러닝·컴퓨터 비전 분야의 글쓰기를 다룬다. |
| 신뢰성 점검 | [AI Research Skills](https://github.com/Orchestra-Research/AI-Research-SKILLs)는 연구와 구현에 쓸 절차를 모았다. [Deep Research Skill](https://github.com/ravmike/deep-research-skill)은 출처를 단계별로 평가하는 데 쓴다. |

단계 하나를 골라 실제로 써 보고, 익숙해진 뒤 다음 도구를 추가하는 게 좋겠다.

> **편집자 확인**　표의 분류는 글쓴이의 추천 용도다. Nature Skills는 개인이 만든 프로젝트다. 저널 제출 양식은 투고처의 최신 안내와 대조한다.

---

<a id="outline"></a>

## 연구 공백의 근거를 개요 단계에서 검사하기

[@GitHub_Daily · X 원문](https://x.com/GitHub_Daily/status/2055641988968628485) · 2026-05-16 · TwStalker

중국어 원문 중 “规划思路和实际写作往往是脱节的”

아이디어가 있어도 문헌을 정리하고 본문을 쓰다 보면 처음의 연구 질문과 멀어질 수 있다. [Academic Paper Skills](https://github.com/lishix520/academic-paper-skills)는 두 단계 사이에 검토 절차를 둔다.

1. 먼저 투고처와 기존 문헌을 살펴본다. 연구가 부족하다고 지적한 부분마다 근거가 되는 문헌을 여러 편 붙인다. 모의 심사에서 독창성, 논리 전개, 문헌 범위 등 일곱 기준을 통과할 때까지 개요를 고친다.
2. 개요가 준비되면 장별로 원고를 쓰고 품질을 점검한 후 투고처의 문체와 형식에 맞게 다듬는다.

> **편집자 확인**　저장소는 철학과 학제 간 연구를 주된 대상으로 명시한다.

---

<a id="review"></a>

## 초고에 반론을 제기하고 수정 결과까지 다시 읽기

[@GitHub_Daily · X 원문](https://x.com/GitHub_Daily/status/2037492472021148104) · 2026-03-27 · TwStalker

중국어 원문 중 “模拟五人审稿团”

[Academic Research Skills](https://github.com/Imbad0202/academic-research-skills)는 주제를 잡고 원고를 쓰고 검토 의견에 답하는 과정을 한 흐름에 담았다. 인용과 데이터를 확인하는 절차가 있고, 모의 심사자 중 한 명은 주장의 약점을 찾는 역할을 전담한다. 수정한 뒤에는 처음 받은 지적이 해소됐는지 다시 검토한다.

원글은 학술 양식에 맞춰 LaTeX 원고로 내보내거나 PDF로 컴파일하는 방법도 소개한다.

> **편집자 확인**　저장소는 심사 전과 최종본 직전 두 차례의 무결성 검사를 설명한다. LaTeX와 PDF 출력은 로컬 도구 및 템플릿을 따로 확인해야 한다.

---

<a id="citation"></a>

## 참고문헌에 DOI가 있어도 원제와 맞춰 보는 이유

[@Ryrenz · X 원문](https://x.com/Ryrenz/status/2134862686479335894) · 2026-12-21 · X指数榜

중국어 원문 중 “最实用的是引用核查”

[Research Agent Skills](https://github.com/KalarisLabs/research-agent-skills)에서 특히 눈에 들어온 도구는 [citation-verification](https://github.com/KalarisLabs/research-agent-skills/blob/main/skills/citation-verification/SKILL.md)이다. 참고문헌 한 줄씩 Crossref, OpenAlex, arXiv 등에서 조회한다. 글쓴이는 소규모 시험에서 꾸며 낸 문헌 네 건을 찾아낸 점을 강조했다.

> **편집자 확인**　저장소의 평가 자료는 조작된 서지 항목, 존재하지 않는 문헌, 철회 논문을 구별한다. DOI가 실재해도 다른 논문을 가리킬 수 있다. 인용한 문장이 주장까지 뒷받침하는지는 원문을 읽어야 한다.

---

<a id="tutor"></a>

## 강의를 볼 때는 알겠는데 혼자 풀면 막힌다면

[@dotey · X 원문](https://x.com/dotey/status/2133399528870986168) · 2026-12-17 · X指数榜

중국어 원문 중 “一看就会、一做就废”

[Jane Street의 Socratic Tutor](https://github.com/janestreet/agent_skills/blob/master/socratic-tutor/SKILL.md)는 학습자가 설명을 따라갈 때와 직접 답을 꺼낼 때의 차이를 확인한다. 질문을 계속하는 수업 방식을 스킬로 남겨 두면 매번 긴 지시를 다시 쓸 필요가 줄어든다.

1. **진단** — 주제를 4~10개의 세부 능력으로 나누고 문제 3~5개를 먼저 낸다. 진단을 끝내면 각 항목의 이해도를 0~5단계로 표시한다.
2. **문답** — 한 번에 한 가지만 묻고 기다린다. 틀리면 더 작은 질문으로 모순을 짚고, 맞혀도 조건을 바꿔 이유를 물을 수 있다.
3. **복습** — 독립된 문제에서 다시 답해야 단계가 오른다. 예전 내용을 예고 없이 섞어 묻고, 끝에는 개념 여러 개를 함께 써야 풀리는 문제를 낸다.

---

<a id="edulab"></a>

## 같은 문제를 조작 가능한 수업 자료와 해설 영상으로 만들기

[@fhwofjow51260 · X 원문](https://x.com/fhwofjow51260/status/2128470673505001735) · 2026-12-03 · TwStalker

중국어 원문 중 “立体几何可以旋转 3D 模型”

[EduLab](https://github.com/wy51ai/edulab)에 문제나 스크린샷을 주면 학생이 직접 움직여 볼 수 있는 수업용 웹페이지를 구성한다. 입체기하에서는 도형을 돌려 보고 해석기하에서는 매개변수를 바꾸며 그래프가 어떻게 이동하는지 볼 수 있다. 풀이를 다시 볼 때는 칠판이나 손그림 형식을 고르고 중국어 내레이션이 들어간 영상을 미리 본 뒤 MP4로 내보낸다.

---

<a id="books"></a>

## 책 한 권에서 질문과 관련된 장만 불러오기

[@_guillecasaus · X 원문](https://x.com/_guillecasaus/status/2095836781627261350) · 2026-09-04 · TwStalker

스페인어 원문 중 “capítulo por capítulo”

책 한 권을 통째로 대화에 넣으면 첫 질문을 하기도 전에 많은 토큰을 쓴다. [book-to-skill](https://github.com/virgiliojr94/book-to-skill)은 책의 핵심 개념과 전체 목차를 SKILL.md에 적고 각 장을 독립된 파일로 나눈다.

주요 용어와 출처를 묶은 용어집, 책에 나오는 기법과 패턴, 알고리즘을 모은 문서, 상황별로 무엇을 쓸지 빠르게 판단하는 표도 만든다. 질문을 받으면 먼저 목차를 살피고 답에 필요한 장을 골라 읽는다.

> **편집자 확인**　장별 요약에서 조건이 생략될 수 있다. 인용하거나 수치를 옮길 때는 책의 해당 위치를 다시 확인한다.

---

<a id="integrative-review"></a>

## 논문 백 편을 읽고도 문헌 검토가 막힐 때

[@CommunismHaruh1 · X 원문](https://x.com/CommunismHaruh1/status/2134555498242605516) · 2026-12-20 · TwStalker

일본어 원문 중 “研究同士の関係性を理解すること”

논문을 많이 읽은 뒤에도 각 연구가 어떻게 연결되는지 설명하기는 어렵다. [Critical Integrative Review Skill](https://github.com/ozzyzhou99/critical-integrative-review-skill)은 이론과 작동 원리, 학계에서 논쟁하는 쟁점을 기준으로 읽은 자료를 다시 배열한다.

같은 문제를 다룬 연구들의 공통점과 차이를 표에 넣고 결과가 엇갈린 경우를 비교한다. 각 주장 옆에는 어느 논문의 어느 부분이 근거인지 기록한다. 이렇게 쌓은 표를 보면 아직 풀리지 않은 문제와 새로 검토할 가설을 찾고, 리뷰 논문의 논리 전개도 손볼 수 있다.

---

<a id="geoai"></a>

## 위성 영상의 식생 지수를 계산하기 전에 확인할 네 가지

[@CommunismHaruh1 · X 원문](https://x.com/CommunismHaruh1/status/2132458769980498201) · 2026-12-14 · TwStalker

일본어 원문 중 “座標系、反射率補正、雲マスク”

[GeoAI Skills](https://github.com/TerraLabAI/geoai-skills)에서 가장 눈길이 간 부분은 좌표계, 반사율 보정, 구름 마스크, 래스터 위치 정합을 순서대로 확인하는 절차다. 식생 지수인 NDVI를 수식에 맞게 계산해도 영상 위치가 서로 어긋나 있으면 해석이 달라진다.

Sentinel-2나 Landsat 영상을 받아 구름을 제외하고 영상을 합성한 뒤 홍수나 산불 전후를 비교할 수 있다. 토지 피복 분류와 정확도 평가, 수치 표고 모형을 이용한 지형 분석, PyQGIS를 통한 반복 작업 자동화도 다룬다.

> **편집자 확인**　저장소는 qgis, gis-data, spatial-analysis, remote-sensing, cartography, object-detection, spatial-sql의 일곱 분야로 나뉜다.

---

<a id="replication"></a>

## 논문 재현 실험이 끝난 뒤 수치까지 맞았는지 확인하기

[@IntimacyLabX · X 원문](https://x.com/IntimacyLabX/status/2132309606546424040) · 2026-12-14 · TwStalker

일본어 원문 중 “研究者自身が検証できる証拠を残す点”

[Paper Replication](https://github.com/PredictiveScienceLab/paper-replication-paper)은 논문에서 검증할 주장을 고르고 수식과 연구 방법을 따라 수치 모형과 실험 코드를 다시 만든다. 원래 논문의 그림과 측정값을 대조하고 실험 조건과 결과가 달라진 부분을 기록한다.

연구팀은 논문 네 편을 각각 세 번씩 독립적으로 재현했다. 정량 비교 39건 중 37건이 논문별 정밀도 기준을 충족했다. 나머지 두 건도 작업 환경에서 정한 완료 기준은 통과했지만 논문에서 요구하는 정밀도에는 못 미쳤다. 이런 차이를 연구자가 직접 확인할 근거가 남는다는 점이 중요하다.

> **편집자 확인**　수치는 원글에서 소개한 연구팀의 보고다. 저장소에는 스킬과 사례별 기록, 분석 자료가 함께 있다.

---

<a id="academics"></a>

## 연구자 소개와 문체는 공통 지침에, 반복 작업은 스킬에 넣기

[@MushtaqBilalPhD · X 원문](https://x.com/MushtaqBilalPhD/status/2029130058854744386) · 2026-03-04 · Thread Reader

영어 원문 중 “brainstorming research questions or reviewing manuscripts”

연구에 Claude Code를 쓰기 시작할 때 세 가지를 따로 적었다. 내 연구 배경은 aboutme.md에, 내 글의 문체는 mywritingstyle.md에, 도구가 어떤 방식으로 응답하면 좋을지는 claudebehaviour.md에 담았다. 이 내용을 합쳐 작업할 때 공통으로 읽을 CLAUDE.md를 만들었다.

연구 질문을 함께 찾거나 원고를 검토하는 일은 따로 스킬로 만들 수 있다. 내가 만든 firstdraft는 웨비나 녹취록을 받아 참가자에게 줄 자료의 초안을 작성한다.

> **편집자 확인**　작성자가 직접 구성한 사례다. 같은 방식으로 스킬을 정의하는 방법은 [Claude Code 스킬 문서](https://code.claude.com/docs/en/skills)에서 확인할 수 있다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 첨부한 논문 초안에서 핵심 주장 다섯 개를 골라 주장, 인용 문헌, 뒷받침하는 쪽과 문단, 확인 상태를 표로 정리해 줘. 서지 정보만 일치한 경우와 본문까지 읽은 경우를 구분하고 원문을 볼 수 없으면 그 칸을 비워 둬.

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md)
