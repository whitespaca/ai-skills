# 발표 자료와 도해

<a id="formats"></a>

```
01｜발표 자료를 어떻게 전달할지에 맞춰 도구 고르기

처음에는 표지, 일반 본문, 가장 복잡한 페이지를 한 장씩 만드세요.
편집이 필요한 글자와 차트를 바꿔 보고 발표 장소에서 인터넷 없이 열리는지 확인하세요.

❶ 수업과 코드 시연용 Markdown 슬라이드｜Marp CLI

기본 이미지형 PPTX의 문구를 바꾸려면 원본을 수정하고 다시 생성하세요.

github.com/marp-team/marp-cli

❷ 단계별 애니메이션과 웹 상호작용｜Slidev
github.com/slidevjs/slidev

❸ 선택한 스타일을 발표 자료 전체에 적용｜Guizang PPT
github.com/op7418/guizang-ppt-skill

❹ 시안을 보면서 서체와 배치 선택｜Frontend Slides
github.com/zarazhangrui/frontend-slides

❺ 글자와 도형을 다시 편집할 수 있는 보고서｜PPT Master
github.com/hugohe3/ppt-master

❻ 반복해서 작성하는 보고서｜Slide Skill
github.com/icgma/slide-skill

❼ 기존 발표 자료의 스타일 유지｜Deck DNA
github.com/opitaru-sys/deck-dna

❽ 슬라이드 한 장을 하나의 그림으로 제작｜baoyu-slide-deck
github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-slide-deck/SKILL.md

❾ HTML로 배치를 먼저 조정｜Open Artifacts（기존 baoyu-design）
github.com/openartifactsai/open-artifacts

❿ 긴 논문이나 보고서에서 발표 자료 구성｜PPTAgent
github.com/icip-cas/PPTAgent

⓫ 기존 슬라이드 이미지의 글자와 배경 분리｜Gorden Super PPT Skills
github.com/GordenSun/GordenSuperPPTSkills

⓬ 한 화면에서 슬라이드 생성과 수정｜AIPPT
github.com/LRriver/AIPPT

⓭ PDF의 글자를 추출해 슬라이드로 재구성｜NBLM2PPTX

복잡한 도표가 이미지로 남았는지 확인하세요.

github.com/laihenyi/NBLM2PPTX

⓮ 개요와 진행 순서 편집｜Codex Slides
github.com/nexu-io/codex-slides

⓯ 템플릿·모델 연결·편집·내보내기 관리｜Presenton

직접 호스팅할 경우 서버와 모델 사용 비용을 따로 살펴보세요.

github.com/presenton/presenton
```

prompt
```
표지, 본문, 데이터가 가장 많은 페이지를 한 장씩 먼저 만들어 줘.

본문의 한 문장을 고칠 수 있는지, 차트의 원본 숫자를 바꾸면 그래프도
함께 갱신되는지 각각 확인하고 나머지 장은 검토를 기다려 줘.
```

---

<a id="comparison"></a>

```
02｜발표 자료 제작 도구 일곱 가지 비교

❶ PowerPoint 요소 수정과 내레이션｜PPT Master
github.com/hugohe3/ppt-master

❷ 디자인과 편집 가능한 PPTX가 모두 필요한 경우｜Huashu Design
github.com/alchaincyf/huashu-design

❸ 브라우저에서 직접 넘기는 HTML 발표 자료｜Frontend Slides
github.com/zarazhangrui/frontend-slides

❹ 스위스 스타일과 발표 단축키｜Guizang PPT
github.com/op7418/guizang-ppt-skill

❺ 발표 타이머와 대본｜HTML PPT Studio
github.com/lewislulu/html-ppt-skill

❻ 이미지 중심의 슬라이드와 지식 카드｜Baoyu Skills
github.com/JimLiu/baoyu-skills

❼ 다양한 참고 자료를 NotebookLM에 전달｜Anything to NotebookLM

Qiaomu가 만든 자료 전달용 도구입니다. 발표 파일을 만드는 작업은 별도로 진행하세요.

github.com/joeseesun/qiaomu-anything-to-notebooklm
```

---

<a id="diagram"></a>

```
03｜Diagram Design（긴 글에서 그림으로 남길 관계 고르기）

❶ 어떤 순서로 처리되나?｜흐름도

❷ 제품이 언제 어떻게 바뀌었나?｜시간축

❸ 어떤 구성 요소가 서로 연결되나?｜아키텍처 다이어그램

❹ 두 가지 기준으로 제품을 비교하면 어디에 위치하나?｜사분면

❺ 같은 지표 여러 개를 놓고 보면 어떤 차이가 있나?｜방사형 차트

브랜드 색과 서체를 정해 두면 본문 삽화와 발표 자료에 같은 그림을 다시 쓰기 편합니다.

github.com/cathrynlavery/diagram-design
```

---

<a id="diagram-export"></a>

```
04｜Diagram Design（정보의 흐름에 맞는 도해 만들기）

여러 대기열이 합쳐져 병목이 생기는지, 같은 단계가 반복되는지,
형식이 다른 자료가 하나의 형식으로 정리되는지부터 구분하세요.

스윔레인, 생키 다이어그램, 순서도 등 적합한 유형을 고른 다음
밝은 바탕, 어두운 바탕, 출판물 스타일 중 하나를 적용하세요.

기존 draw.io 또는 Mermaid 파일도 다시 그릴 수 있습니다.
노드와 연결선 수를 조정하고 움직임 줄이기 설정을 고려하세요.

❶ HTML｜SVG가 내장된 단일 파일로 공유

❷ PNG｜Playwright로 렌더링

❸ SVG｜편집 가능한 벡터 파일로 내보내기

github.com/cathrynlavery/diagram-design
```

---

<a id="beautiflow"></a>

```
05｜Beautiflow（Mermaid 노드와 연결선 정리하기）

Claude Code, Codex, Pi에서 에이전트가 그림에 담을 내용을 정하면
Beautiflow가 노드 배치와 연결선 경로를 다듬고 결과를 검사합니다.

0.9 버전에서는 배치 점수가 낮아지는 수정을 거부하고
저장할 때 연결선 경로가 달라지던 문제를 고쳤습니다.

github.com/mpuig/beautiflow
```

---

<a id="deck-audience"></a>

```
06｜pptx（청중에 따라 발표 자료의 인상 바꾸기）

❶ 투자 설명회｜핵심 수치와 성장세 강조

❷ 경영 회의｜무게감과 신뢰감을 주는 구성

❸ 영업 제안｜밝고 적극적인 분위기

❹ 결산 설명｜단정하고 차분한 구성

❺ 채용 설명회｜따뜻하고 친근한 분위기

❻ 사내 교육｜한눈에 읽히는 화면

모든 페이지를 렌더링해 글자 넘침과 정렬 오류를 확인하세요.
편집할 표와 차트는 PowerPoint 개체로 만들고 셀과 데이터를 직접 바꿔 보세요.

github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md
```
