# 영상과 3D

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md) · 게시물 9편

녹화한 영상을 편집하는 작업, 새 장면을 설계하는 작업, 3D 에셋을 내보내는 작업을 구분해서 볼 수 있다.

- [제품 데모 한 편을 기준으로 본 영상 도구 열 가지](#demo) · 중국어
- [세로 화면으로 찍은 1인 설명 영상 편집](#vertical) · 중국어
- [장면을 묘사하는 말보다 카메라와 동작을 먼저 정하기](#seedance) · 중국어
- [Blender에서 모델링부터 게임 엔진 내보내기까지](#blender) · 중국어
- [Hermes에서 ComfyUI 작업 흐름을 다시 쓰기](#comfyui) · 중국어
- [종이 팝업북 하나를 웹 장면과 영상에 함께 쓰기](#papercraft) · 중국어
- [영상 제작에 필요한 도구를 고르는 열 가지 후보](#media-ten) · 스페인어
- [설명 영상과 제품 데모에 맞춰 제작 도구를 고르는 템플릿](#video-template) · 스페인어
- [Adobe 도구를 연결하고 사진·디자인·영상 작업을 나눠 맡기기](#adobe) · 영어

---

<a id="demo"></a>

## 제품 데모 한 편을 기준으로 본 영상 도구 열 가지

[@Fred834567 · X 원문](https://x.com/Fred834567/status/2100098705630396696) · 2026-09-16 · TwStalker

중국어 원문 중 “先拿一个真实产品做 30～60 秒 Demo”

여러 도구를 모았다면 먼저 결과물 한 가지를 정하는 게 좋다. SaaS 제품이라면 소개 페이지와 로고, 장점을 받아 짧은 대본을 만들고 화면을 구성한다. 자막을 붙이고 필요한 언어로 옮긴 다음 가로와 세로 영상으로 각각 내보낸다.

| 순서 | 원글의 도구 | 맡기려는 일 |
| --- | --- | --- |
| 1 | [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML과 CSS를 활용해 소개 문구와 포스터에 움직임을 넣고 영상으로 렌더링 |
| 2 | [video-use](https://github.com/browser-use/video-use) | 이미 찍은 인터뷰나 강의를 전사한 뒤 편집 구간 결정 |
| 3 | [Remotion Skills](https://github.com/remotion-dev/skills) | React 템플릿에서 제목, 이미지, 숫자를 바꿔 반복 제작 |
| 4 | `ffmpeg-skill` | 자르기, 이어 붙이기, 세로 화면 변환, 일괄 압축 |
| 5 | [agent-caption](https://github.com/ahkamboh/agent-caption) | 음성과 자막 시점을 맞추고 영상에 자막을 입히기 |
| 6 | [video-subtitle-translator](https://github.com/alwaysmavs/agent-skills/blob/main/skills/video-subtitle-translator/SKILL.md) | 번역 자막을 SRT 또는 VTT로 준비 |
| 7 | `video-dubbing` | 번역한 대사와 새 음성 트랙의 타이밍 조정 |
| 8 | `app-demo-agent` | 앱 녹화 영상에 설명과 기기 프레임을 더해 제품 시연 구성 |
| 9 | [browser-video-recording](https://github.com/MengTo/Skills/blob/main/agent-skills/codex/browser-video-recording/SKILL.md) | 화면 캡처를 이용해 커서 이동과 클릭, 확대가 보이는 사용법 영상 제작 |
| 10 | [imagegen](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/imagegen/SKILL.md) | 부족한 표지와 삽화, 배경 등 정지 이미지 준비 |

처음에는 제품 하나로 30~60초 분량을 시험해 본다. 어느 도구에 무엇을 넘기면 되는지 알게 되면 그때 다른 언어나 화면 비율을 더한다.

> **편집자 확인**　원문 4번은 3번과 같은 Remotion 저장소를, 7·8번은 6번과 같은 [alwaysmavs 저장소](https://github.com/alwaysmavs/agent-skills)를 가리킨다. 확인 당시 이 경로에서 4·7·8번과 같은 이름의 독립 스킬을 찾지 못했다. 임의로 동명 프로젝트를 연결하지 않았다.

---

<a id="vertical"></a>

## 세로 화면으로 찍은 1인 설명 영상 편집

[@lishanglongmic · X 원문](https://x.com/lishanglongmic/status/2136947359368233231) · 2026-12-27 · TwStalker

중국어 원문 중 “竖屏口播剪辑 skill”

카메라를 보고 말하는 영상을 한동안 AI로 편집해 왔다. 처음 공개하는 도구는 [koubou-video-edit](https://github.com/lishanglong90/koubou-video-edit)다. 더우인, 위챗 채널, X, 틱톡 등에 올릴 세로형 말하기 영상에 맞췄다.

> **편집자 확인**　저장소는 중국어 발화를 주 대상으로 한다. 전사, 다시 말한 대목과 긴 침묵 탐지, 이중 언어 자막 등을 제공하며 개발자가 명시한 시험 환경은 Ubuntu 24.04 x86_64다.

---

<a id="seedance"></a>

## 장면을 묘사하는 말보다 카메라와 동작을 먼저 정하기

[@wayen_ai · X 원문](https://x.com/wayen_ai/status/2076854192392843696) · 2026-07-14 · TwStalker

중국어 원문 중 “把“写提示词”升级成了“导戏””

[Seedance 2.0 Skill OS](https://github.com/Emily2040/seedance-2.0)는 촬영할 장면을 구도와 카메라 움직임, 박자, 콘티, 인물의 행동, 화면 스타일로 나눈다. 제품 광고와 긴 이야기를 같은 방식으로 설명하기 어려울 때 장르별 사례를 살펴볼 수 있다. 중국어와 영어, 일본어 등으로 장면 지시문을 준비할 수 있다.

> **편집자 확인**　저장소는 촬영 계획과 생성 모델에 전달할 지시문을 구성하는 도구로 소개한다. 실제 영상 생성 환경은 별도다.

---

<a id="blender"></a>

## Blender에서 모델링부터 게임 엔진 내보내기까지

[@AISuperDomain · X 원문](https://x.com/AISuperDomain/status/2121846729519906818) · 2026-11-15 · X指数榜

중국어 원문 중 “模型优化、自动质检”

[Blender Agent Skills](https://github.com/EL4CTEO/blender-skills)는 Blender 작업을 28개 스킬로 나눴다. 모델을 만든 뒤 UV를 펼치고 재질과 텍스처를 준비한다. 캐릭터라면 뼈대와 애니메이션, 의상과 머리카락을 다룬다. 장면을 구성할 때는 조명과 렌더링, 물리 효과를 더한다.

마지막에는 모델을 최적화하고 검사해 Unity, Unreal, Godot 같은 게임 엔진으로 넘긴다. 화면을 띄우지 않고 스크립트로 처리하는 경로와 MCP를 통해 열려 있는 Blender에서 작업하는 경로를 소개한다.

> **편집자 확인**　README가 명시한 대상 버전은 Blender 5.2 LTS와 5.3이다. 엔진으로 넘기는 프로젝트라면 단위, 축 방향, 재질과 애니메이션을 가져온 뒤 확인한다.

---

<a id="comfyui"></a>

## Hermes에서 ComfyUI 작업 흐름을 다시 쓰기

[@eastweb3eth · X 원문](https://x.com/eastweb3eth/status/2050007920872665167) · 2026-05-01 · TwStalker

중국어 원문 중 “全自动构建工作流”

[ComfyUI](https://github.com/Comfy-Org/ComfyUI)는 이미지와 영상 생성 과정을 여러 노드로 조합할 수 있고, 이미 만들어진 워크플로와 사용자 정의 노드도 많다. 글쓴이는 이 작업 흐름을 에이전트에서 다룰 수 있는 [Hermes용 ComfyUI 스킬](https://github.com/NousResearch/hermes-agent/blob/main/optional-skills/creative/comfyui/SKILL.md)을 소개한다.

> **편집자 확인**　Hermes 저장소에서 이 스킬은 `optional-skills`에 들어 있다. 설치 환경에서 기본으로 활성화돼 있다고 가정하지 않는다.

---

<a id="papercraft"></a>

## 종이 팝업북 하나를 웹 장면과 영상에 함께 쓰기

[@dotey · X 원문](https://x.com/dotey/status/2130896544782061884) · 2026-12-10 · X指数榜

중국어 원문 중 “同一份剧本在浏览器打开就能当游戏玩”

[Papercraft](https://github.com/xikhar/papercraft)는 입체 그림책처럼 종이가 접혔다 일어서는 한 가지 표현에 집중한다. 종이 질감과 접힌 부분의 반동, 장면의 깊이감을 코드로 계산한다. 장면을 작성할 때는 종이 조각을 어디에 놓고 언제 펼칠지 정한다.

같은 장면을 브라우저에서 열면 클릭해 볼 수 있고, 배경에서 프레임별로 내보내면 영상이 된다. 종이의 밝기와 여백, 질감을 먼저 수치로 살핀 뒤 비교 이미지를 만들어 미세하게 조정한다. 글쓴이는 제품 소개 영상이나 인터랙티브 카드처럼 일관된 그림체가 필요한 곳을 예로 들었다.

---

<a id="media-ten"></a>

## 영상 제작에 필요한 도구를 고르는 열 가지 후보

[@robiartec · X 원문](https://x.com/robiartec/status/2136507412077015433) · 2026-12-26 · TwStalker

스페인어 원문 중 “Vídeos hechos con código”

아래 목록을 Claude에 전달하고 만들 콘텐츠에 실제로 쓸 만한 항목을 골라 달라고 해 보자.

| 작업 | 후보 |
| --- | --- |
| 문서와 자료 준비 | [Anthropic Skills](https://github.com/anthropics/skills)에서 기본 스킬을 찾고 [MarkItDown](https://github.com/microsoft/markitdown)으로 PDF 등 문서를 읽을 수 있게 변환한다. |
| 영상 편집과 제작 | [HyperFrames](https://github.com/heygen-com/hyperframes)로 영상을 편집하고 [Remotion](https://github.com/remotion-dev/remotion)으로 코드에서 영상을 만든다. |
| 움직임과 설명 | [Three.js](https://github.com/mrdoob/three.js)로 3D 장면을, [Manim](https://github.com/ManimCommunity/manim)으로 설명용 애니메이션을, [Motion](https://github.com/motiondivision/motion)으로 웹 애니메이션을 만든다. |
| 자막과 내레이션 | [Whisper](https://github.com/openai/whisper)로 영상의 음성을 받아쓰고 [Kokoro](https://github.com/hexgrad/kokoro)로 내레이션을 합성한다. |
| 브라우저 조작 | [Playwright](https://github.com/microsoft/playwright)로 브라우저를 실행해 웹 화면을 조작한다. |

> **편집자 확인**　스킬 모음과 영상 라이브러리, 음성 모델, 브라우저 도구를 함께 소개한 글이다. 적용 방식과 실행 환경이 각각 다르다.

---

<a id="video-template"></a>

## 설명 영상과 제품 데모에 맞춰 제작 도구를 고르는 템플릿

[@fildotai · X 원문](https://x.com/fildotai/status/2115508646541168723) · 2026-10-29 · TwStalker

스페인어 원문 중 “elige la herramienta según el vídeo”

영상과 모션 그래픽만 담당하는 Grok 봇을 만들었다. 코드로 영상을 만든 프롬프트 약 700개에서 공통 절차를 뽑아 설명 영상, 모션 그래픽, 광고, 제품 데모, 3D 장면별로 정리했다.

영상에 따라 HTML과 Canvas, SVG와 GSAP, Three.js, Remotion, Manim, FFmpeg 중 도구를 고른다. [Emil Kowalski의 스킬](https://github.com/emilkowalski/skills)로 애니메이션을 다듬고 [Earshot](https://github.com/Leonxlnx/earshot)으로 효과음을 설계하고 들어 본다.

영상마다 Cursor 클라우드 에이전트를 실행해 세로형 9:16, 정사각형 1:1, 가로형 16:9 중 지정한 비율의 MP4를 얻는다. 전달 전에 결과를 검토하고 성공하거나 실패한 사례를 다음 작업 지침에 반영하도록 구성했다.

> **편집자 확인**　작성자가 구성한 자동화 사례다. 연결한 두 저장소는 그중 애니메이션과 음향에 쓰이는 개별 도구다.

---

<a id="adobe"></a>

## Adobe 도구를 연결하고 사진·디자인·영상 작업을 나눠 맡기기

[@egeberkina · X 원문](https://x.com/egeberkina/status/2060416112253350081) · 2026-05-30 · Thread Reader

영어 원문 중 “For this project, I tested three workflows”

Claude에 Adobe 도구를 연결한 뒤 [인물 사진 보정](https://github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-retouch-portraits/SKILL.md), [템플릿으로 디자인하기](https://github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-design-from-template/SKILL.md), [사진과 영상 크기 조절](https://github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-resize-photos-and-videos/SKILL.md)을 시험했다. 커넥터가 도구를 사용할 수 있게 연결하고 스킬은 각 작업의 진행 방법을 안내한다.

매장 할인 행사를 알릴 인스타그램 스토리를 부탁하자 대화 안에서 여러 템플릿을 볼 수 있었다. 하나를 골라 문구와 배경색을 바꾸고 애니메이션을 추가했다. 영상은 파일을 올린 뒤 YouTube Shorts에 맞게 화면 비율을 바꿔 달라고 요청했다.

> **편집자 확인**　작성자가 광고임을 밝힌 Adobe 협업 게시물이다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 직접 녹화한 앱 시연으로 30초짜리 데모를 만들려고 해. 첫 화면, 핵심 조작, 결과 확인이 모두 보이도록 구간과 자막을 표로 먼저 정리해 줘. 가로와 세로 화면에서 가려질 버튼을 표시하고, 원본을 수정하거나 외부에 업로드하지 마.

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md)
