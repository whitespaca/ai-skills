# 웹 디자인과 프런트엔드

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md) · 게시물 10편

브랜드 규칙을 정하는 작업과 만들어진 UI를 점검하는 작업을 나눠 본다. [기존 디자인 자료](web-design.md)도 함께 볼 수 있다.

- [화면 검토부터 아이콘과 모션까지 일곱 가지 쓰임새](#seven) · 중국어
- [브랜드 규칙을 기억시키는 도구와 웹 스타일을 추출하는 도구](#tokens) · 중국어
- [생성한 화면이 매번 비슷해지는 문제](#ui-ux) · 중국어
- [랜딩 페이지를 그리기 전에 결정할 세 가지](#landing) · 중국어
- [팝업 하나에 JavaScript가 이렇게 많이 필요할까](#browser) · 중국어
- [웹의 인상부터 인터랙션까지 바꿔 볼 디자인 도구 열 가지](#design-ten) · 스페인어
- [버튼을 누르면 다음 화면까지 이어지는 HTML 시제품 만들기](#web-artifacts) · 스페인어
- [기존 화면을 남겨 두고 같은 컴포넌트로 만든 대안 비교하기](#create-canvas) · 일본어
- [디자인을 단순하게 만들 때와 더 과감하게 바꿀 때](#impeccable) · 튀르키예어
- [브랜드의 색·서체·컴포넌트를 디자인 기준으로 전달하기](#design-directory) · 스페인어

---

<a id="seven"></a>

## 화면 검토부터 아이콘과 모션까지 일곱 가지 쓰임새

[@spicycandy00 · X 원문](https://x.com/spicycandy00/status/2036007957654360151) · 2026-03-23 · TwStalker

중국어 원문 중 “整理了7个我觉得挺有用的”

프런트엔드 작업을 하다 보니 화면을 그리는 일도 구성 요소, 일관성, 움직임처럼 따로 떼어 요청할 수 있는 일이 많았다. 특히 유용했던 일곱 가지를 골랐다.

| 하고 싶은 일 | 원글의 선택 | 맡기는 작업 |
| --- | --- | --- |
| 마무리 검토 | [Impeccable](https://github.com/pbakaus/impeccable) | 복잡한 화면을 단순화하고 눈에 띄는 결함을 점검한다. |
| UI 구현 점검 | [UI Skills](https://ui-skills.com/) | 접근성, 메타데이터, 동작의 일관성과 애니메이션 성능을 따로 살핀다. |
| 기존 화면 개편 | [Taste Skill](https://github.com/Leonxlnx/taste-skill) | 글꼴과 여백, 카드 배치, 움직임을 함께 손본다. |
| 아이콘 선택 | [Better Icons](https://github.com/better-auth/better-icons) | 여러 아이콘 모음을 한 번에 검색하고 프로젝트에 넣는다. |
| 컴포넌트 설계 | [UI Design Brain](https://github.com/carmahhawwari/ui-design-brain) | 대시보드나 기업용 서비스 등 용도에 맞는 구성 방식을 찾는다. |
| 전환 효과 | [Motion AI Kit](https://motion.dev/docs/ai-kit) | 스프링 동작을 정하고 전환을 미리 보며 성능을 점검한다. |
| 디자인 시스템 재사용 | Figma에서 스킬을 만드는 방식 | 색, 서체, 간격과 컴포넌트 규칙을 뽑아 디자인 지침을 만든다. |

> **편집자 확인**　마지막 항목은 본문에서 특정 저장소를 식별할 수 없었다. Motion AI Kit에는 유료 기능이 있다.

---

<a id="tokens"></a>

## 브랜드 규칙을 기억시키는 도구와 웹 스타일을 추출하는 도구

[@GoSailGlobal · X 원문](https://x.com/GoSailGlobal/status/2044989289176658182) · 2026-04-17 · Thread Reader

중국어 원문 중 “学习任何品牌并转化为完整设计系统”

두 프로젝트의 출발점이 다르다. [Hue](https://github.com/dominikmartn/hue)는 브랜드를 학습해 이후 만드는 화면에도 적용할 디자인 시스템을 갖춘다. [design-extract](https://github.com/Manavarya09/design-extract)는 이미 만들어진 웹사이트에서 디자인 시스템을 추출하는 일을 명령 하나로 처리한다.

> **편집자 확인**　두 번째 프로젝트의 현재 README에는 **designlang**이라는 이름이 쓰인다. 색상이나 간격 같은 값을 다른 도구로 옮길 때 쓸 수 있는 디자인 토큰을 내보낸다.

---

<a id="ui-ux"></a>

## 생성한 화면이 매번 비슷해지는 문제

[@xiaohua_888 · X 원문](https://x.com/xiaohua_888/status/2012890739282506138) · 2026-01-18 · TwStalker

중국어 원문 중 “生成的 UI 千篇一律”

새 사이트를 요청할 때마다 보라색과 분홍색이 섞인 배경, Inter 글꼴, 흰 바탕이 반복됐다. [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)는 업종에 따른 색 조합과 서체 짝, 디자인 원칙을 모아 두고 고를 수 있게 한다. 미니멀한 서비스에 어울리는 선택과 강한 인상이 필요한 제품의 선택을 달리할 수 있다.

---

<a id="landing"></a>

## 랜딩 페이지를 그리기 전에 결정할 세 가지

[@CY160909 · X 원문](https://x.com/CY160909/status/2114213361621540994) · 2026-10-25 · TwStalker

중국어 원문 중 “先确定产品卖什么、卖给谁”

[AI Design Skills](https://github.com/elayadesign/ai-design-skills)의 `landing-page-design`을 쓸 때는 무엇을 파는지, 누가 보는지, 보고 나서 어떤 행동을 해야 하는지부터 정한다. 그래야 첫 화면에 올릴 말과 장점, 사용 순서, 자주 묻는 질문, 행동을 유도하는 버튼을 배치할 수 있다.

그 다음 서체와 간격, 색, 스크롤 동작을 하나의 규칙으로 맞춘다. 마지막에는 마우스를 올렸을 때의 반응, 로딩·빈 화면·오류, 입력값 검사와 모바일 접근성까지 챙긴다.

---

<a id="browser"></a>

## 팝업 하나에 JavaScript가 이렇게 많이 필요할까

[@lxfater · X 원문](https://x.com/lxfater/status/2121784678277435536) · 2026-11-15 · X指数榜

중국어 원문 중 “弹窗可以用原生 dialog”

에이전트가 작은 팝업을 구현하면서 JavaScript를 한참 쓰는 모습을 본 적이 있다. [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance)는 브라우저에서 이미 제공하는 기능과 호환성, 작성 예시를 함께 찾아보게 한다. 대화상자는 `<dialog>`, 잠시 띄우는 보조 UI는 Popover API부터 검토해 볼 수 있다. 최신 기능을 계속 따라가야 하는 분야일수록 이런 지침이 유용하다.

> **편집자 확인**　기존 [웹사이트 디자인 자료](web-design.md)에는 컴포넌트 라이브러리와 디자인 가이드, 검토용 프롬프트가 정리돼 있다.

---

<a id="design-ten"></a>

## 웹의 인상부터 인터랙션까지 바꿔 볼 디자인 도구 열 가지

[@Ben_escrito · X 원문](https://x.com/Ben_escrito/status/2130316246251974672) · 2026-12-08 · TwStalker

스페인어 원문 중 “Desde la estética visual y la maquetación web”

생성한 페이지가 매번 비슷하게 느껴질 때 디자이너가 어느 부분을 손보는지 기준으로 도구를 골라 본다.

| 바꾸고 싶은 부분 | 원글에서 추천한 도구 |
| --- | --- |
| 첫인상과 구도 | [Hallmark](https://github.com/Nutlope/hallmark)는 흔히 반복되는 시각 표현을 줄이고 [Taste Skill](https://github.com/Leonxlnx/taste-skill)은 전체적인 미술 방향과 화면 구도를 잡는다. |
| 색상과 세부 표현 | [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)에서 색과 서체 조합을 고른다. [Jakub’s Skills](https://github.com/jakubkrehel/skills)로 글자, 여백, 그림자, 짧은 상호작용을 다듬는다. |
| 스크롤과 발표 | [Scroll World](https://github.com/oso95/scroll-world)는 스크롤에 맞춰 3D 카메라가 움직이는 페이지를, [Frontend Slides](https://github.com/zarazhangrui/frontend-slides)는 애니메이션이 있는 HTML 발표 자료를 만든다. |
| 복잡한 구조 설명 | [Diagram Design](https://github.com/cathrynlavery/diagram-design)은 HTML과 SVG 도해를 만든다. [Archify](https://github.com/tt-a1i/archify)는 업무 규칙이나 코드 구조를 직접 탐색할 수 있는 그림으로 표현한다. |
| 기존 화면 활용 | [AI Website Cloner](https://github.com/JCodesMore/ai-website-cloner-template)는 웹 주소에서 구조, 스타일, 상호작용을 분석해 재구성한다. [Stitch Skills](https://github.com/google-labs-code/stitch-skills)는 Stitch MCP와 함께 화면을 만들고 디자인 시스템을 추출한다. |

---

<a id="web-artifacts"></a>

## 버튼을 누르면 다음 화면까지 이어지는 HTML 시제품 만들기

[@gelorria · X 원문](https://x.com/gelorria/status/2132833218374041642) · 2026-12-15 · TwStalker

스페인어 원문 중 “Varias pantallas conectadas entre sí”

AI가 만든 시안은 그럴듯한데 버튼을 눌러도 아무 일도 일어나지 않을 때가 많다. Anthropic의 [web-artifacts-builder](https://github.com/anthropics/skills/blob/main/skills/web-artifacts-builder/SKILL.md)로 버튼이 반응하고 여러 화면이 연결되며 요소를 드래그할 수 있는 시제품을 만든다. 결과를 파일 하나에 담아 전달할 수 있다는 점도 유용하다.

> **편집자 확인**　HTML로 묶은 뒤에는 완성된 파일을 다시 열어 화면 전환과 드래그가 실제로 되는지 확인하는 편이 좋다.

---

<a id="create-canvas"></a>

## 기존 화면을 남겨 두고 같은 컴포넌트로 만든 대안 비교하기

[@sumika45379 · X 원문](https://x.com/sumika45379/status/2115420830910029989) · 2026-10-28 · TwStalker

일본어 원문 중 “元の案は残し”

Ibelick의 [create-canvas](https://github.com/ibelick/skills/blob/main/skills/create-canvas/SKILL.md)를 사용하면 프로젝트 안에 여러 시안을 나란히 놓을 수 있다. 현재 코드에 있는 컴포넌트와 스타일을 그대로 가져다 쓴다.

“다른 버전도 만들어 줘”라고 하면 첫 시안을 남겨 두고 새 시안에 별도 ID와 이름, 상태를 부여한다. 두 화면을 보면서 어느 부분을 바꿀지 같은 대화에서 이어서 지시할 수 있다.

> **편집자 확인**　원글에서 연결한 [UI Skills](https://github.com/ibelick/ui-skills)는 여러 스킬을 찾아보는 목록이다. 위의 create-canvas 링크는 현재 지시문이 있는 저장소로 연결된다.

---

<a id="impeccable"></a>

## 디자인을 단순하게 만들 때와 더 과감하게 바꿀 때

[@bakigulai · X 원문](https://x.com/bakigulai/status/2114941417696932089) · 2026-10-27 · TwStalker

튀르키예어 원문 중 “Gereksiz detayları kaldır”

[Impeccable](https://github.com/pbakaus/impeccable)은 Anthropic의 frontend-design 스킬을 바탕으로 만들었다. Claude Code로 인터페이스를 만들 때 어떤 수정을 원하는지에 따라 명령을 나눠 쓴다.

- `/impeccable critique`로 디자인의 문제점을 짚고 `/impeccable polish`로 세부 표현을 다듬는다.
- 불필요한 장식이 많으면 `/impeccable distill`로 덜어 낸다. 인상이 약하다면 `/impeccable bolder`로 더 과감한 표현을 시도한다.
- `/impeccable audit`으로 기술적인 품질을 점검한다.

---

<a id="design-directory"></a>

## 브랜드의 색·서체·컴포넌트를 디자인 기준으로 전달하기

[@arceyul · X 원문](https://x.com/arceyul/status/2045613546440994906) · 2026-04-19 · TwStalker

스페인어 원문 중 “Sus paletas de color, fuentes y componentes de referencia”

프런트엔드 스킬은 이미 충분히 찾아봤다고 생각했는데 Awesome Design이라는 자료를 발견했다. Apple, Spotify, IBM 등 여러 기업이 쓰는 색상과 글꼴, 참고할 컴포넌트를 한데 모아 볼 수 있다. 마음에 드는 브랜드의 디자인 규칙을 DESIGN.md 형태로 Claude Code에 전달하고 새 화면을 만들 때 참고하도록 지정한다.

> **편집자 확인**　작성자가 답글에 연결한 [Awesome Design Systems](https://github.com/alexpate/awesome-design-systems)는 각 디자인 시스템의 문서로 연결하는 목록이다. 브랜드별 DESIGN.md 파일이 필요하다면 별도로 확인한 [Awesome Design MD](https://github.com/VoltAgent/awesome-design-md)를 참고할 수 있다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 설정 화면 하나를 골라 360px와 1440px 너비에서 확인해 줘. 탭 키 이동, 저장 중 표시, 저장 실패 후 재시도, 긴 한국어 문구가 들어갔을 때의 줄바꿈을 각각 점검해 줘. 수정 전에 재현 절차와 우선순위를 보여 줘.

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md)
