# 발표 자료와 도해

[전체 목차](../README.md) · [저장소별 색인](README.md) · 게시물 3편

받는 사람이 직접 수정할 파일인지, 발표자가 브라우저로 보여 줄 자료인지에 따라 선택이 달라진다.

- [발표자가 넘길 자료와 동료가 수정할 자료는 어떻게 고를까](#formats)
- [발표 도구 일곱 가지를 비교한 영상에서 건진 차이](#comparison)
- [긴 글 한 편에서 그림으로 남길 관계 하나 고르기](#diagram)

---

<a id="formats"></a>

## 발표자가 넘길 자료와 동료가 수정할 자료는 어떻게 고를까

[@laobaishare · X 원문](https://x.com/laobaishare/status/2099457781808189459) · 2026-09-14 · TwStalker

중국어 원문 중 “先做封面、正文和最复杂的一页”

발표 자료를 만드는 도구를 고를 때는 누가 어디에서 열고 나중에 뭘 바꿀지부터 생각한다. 강의와 논문 심사 발표, 이미지로만 남은 예전 자료는 출발점이 다르다.

| 상황 | 글쓴이가 제안한 방식 | 먼저 확인할 것 |
| --- | --- | --- |
| 수업과 코드 시연 | [Marp CLI](https://github.com/marp-team/marp-cli)로 Markdown에서 다시 생성한다. 단계별 애니메이션이나 웹 상호작용이 필요하면 [Slidev](https://github.com/slidevjs/slidev)를 쓴다. | 기본 이미지형 PPTX에서 글을 바꾸려면 소스를 다시 편집해야 한다. |
| 브라우저에서 발표 | [Guizang PPT](https://github.com/op7418/guizang-ppt-skill)는 선택한 스타일을 전체에 적용한다. [Frontend Slides](https://github.com/zarazhangrui/frontend-slides)는 시안을 보고 서체와 배치를 고른다. | 현장에서 인터넷이 끊겨도 글꼴과 그림이 뜨는지 확인한다. |
| 수정 가능한 보고서 | [PPT Master](https://github.com/hugohe3/ppt-master)로 글자와 도형을 편집할 수 있게 만든다. [Slide Skill](https://github.com/icgma/slide-skill)은 반복 보고서에, [Deck DNA](https://github.com/opitaru-sys/deck-dna)는 기존 자료의 스타일을 이어 갈 때 쓴다. | 차트 데이터 하나를 바꿔 표시도 변하는지 본다. 지정된 마스터가 있으면 보관한다. |
| 지식 카드와 강의 그림 | [baoyu-slide-deck](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-slide-deck/SKILL.md)은 한 장 전체를 그림으로 만든다. baoyu-design은 HTML에서 먼저 조정한다. [PPTAgent](https://github.com/icip-cas/PPTAgent)는 긴 논문이나 보고서에서 출발한다. | 그림 속 문구를 먼저 확정하고 논문 수치는 원문에 대조한다. |
| 원본 없이 이미지나 PDF만 보유 | [Gorden Super PPT Skills](https://github.com/GordenSun/GordenSuperPPTSkills)는 글자와 배경을 분리한다. [AIPPT](https://github.com/LRriver/AIPPT)는 생성과 수정을 같은 화면에서 처리한다. [NBLM2PPTX](https://github.com/laihenyi/NBLM2PPTX)는 PDF의 글자를 따로 꺼내 재조립한다. | 복잡한 도표는 여전히 이미지로 남을 수 있다. |
| 전체 제작 과정을 화면에서 관리 | [Codex Slides](https://github.com/nexu-io/codex-slides)에서 개요와 순서를 조정한다. [Presenton](https://github.com/presenton/presenton)은 템플릿, 모델 연결, 편집과 내보내기를 한곳에 둔다. | 자체 배포와 모델 사용에 드는 비용을 따로 살핀다. |

처음에는 표지와 본문, 가장 복잡한 페이지까지 세 장만 만든다. 이 세 장이 마음에 들면 나머지를 진행한다.

> **편집자 확인**　원문의 baoyu-design은 [Open Artifacts](https://github.com/openartifactsai/open-artifacts)로 이름과 구조가 바뀌었다. Marp와 Slidev 등은 스킬과 함께 소개된 별도의 발표 도구다.

---

<a id="comparison"></a>

## 발표 도구 일곱 가지를 비교한 영상에서 건진 차이

[@0xCheshire · X 원문](https://x.com/0xCheshire/status/2070323205177548827) · 2026-06-26 · TwStalker

중국어 원문 중 “有些 skill 不是专门做 PPT 的”

빌리빌리의 한 리뷰를 옮겨 소개한다. 발표 파일을 전문으로 만드는 도구와 이미지 카드를 만드는 도구를 같은 기준에서 평가하면 순위가 용도와 어긋날 수 있다.

- **PowerPoint에서 계속 편집하기** — [PPT Master](https://github.com/hugohe3/ppt-master)는 슬라이드 요소를 고치기 좋고 내레이션 기능도 갖췄다. [Huashu Design](https://github.com/alchaincyf/huashu-design)은 시각적 완성도와 편집 가능한 PPTX를 함께 원하는 경우에 꼽았다.
- **현장에서 직접 넘기기** — [Frontend Slides](https://github.com/zarazhangrui/frontend-slides)는 HTML 결과물의 디자인이 돋보였다. [Guizang PPT](https://github.com/op7418/guizang-ppt-skill)는 스위스 스타일과 단축키가, [HTML PPT Studio](https://github.com/lewislulu/html-ppt-skill)는 타이머와 발표 대본이 인상적이었다.
- **내용을 그림으로 먼저 보여 주기** — [Baoyu Skills](https://github.com/JimLiu/baoyu-skills)의 그림 중심 슬라이드와 Qiaomu의 카드형 결과물을 언급했다.

> **편집자 확인**　원문에서 Qiaomu에 붙인 링크는 [Anything to NotebookLM](https://github.com/joeseesun/qiaomu-anything-to-notebooklm)이다. 연결된 프로젝트는 다양한 자료를 NotebookLM에 전달한다. 답글에서도 제작자가 PPT 전용으로 만든 도구가 아니라고 설명했다.

---

<a id="diagram"></a>

## 긴 글 한 편에서 그림으로 남길 관계 하나 고르기

[@Morry4AI · X 원문](https://x.com/Morry4AI/status/2114959114107514885) · 2026-10-27 · TwStalker

중국어 원문 중 “文字负责讲观点，视觉图表负责讲关系”

[Diagram Design](https://github.com/cathrynlavery/diagram-design)을 일주일 써 보니 세 가지 경우에 자주 꺼내게 됐다. 설명하기 어려운 부분을 본문 삽화로 만들 때, 발표 한 장에서 구조가 안 잡힐 때, 긴 글을 한 장짜리 공유 자료로 줄일 때다.

| 독자가 알고 싶은 것 | 원글이 고른 표현 |
| --- | --- |
| 무엇이 어떤 순서로 처리되나? | 흐름도 |
| 제품이 언제 어떻게 바뀌었나? | 시간축 |
| 어떤 구성 요소가 서로 연결되나? | 아키텍처 다이어그램 |
| 제품들이 두 기준에서 어디에 놓이나? | 사분면 |
| 같은 여러 지표를 놓고 보면 어떤 차이가 있나? | 방사형 차트 |

브랜드 색상과 글꼴을 그림 제작 지침으로 정해 두면 본문과 발표 자료에서 같은 그림을 다시 쓰기도 편하다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 표지, 본문, 데이터가 가장 많은 페이지를 한 장씩 먼저 만들어 줘. 본문의 한 문장을 고칠 수 있는지, 차트의 원본 숫자를 바꾸면 그래프도 함께 갱신되는지 각각 확인하고 나머지 장은 검토를 기다려 줘.

[전체 목차](../README.md) · [저장소별 색인](README.md)
