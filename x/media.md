# 영상과 3D

<a id="demo"></a>

```
01｜30~60초 제품 데모를 만드는 도구 열 가지

제품 소개 페이지, 로고, 핵심 장점으로 짧은 대본을 쓰고 시연 영상을 만드세요.
한 편을 완성한 뒤 필요한 자막 언어와 화면 비율을 늘리세요.

❶ HTML·CSS 소개 문구와 포스터를 영상으로 렌더링｜HyperFrames
github.com/heygen-com/hyperframes

❷ 인터뷰나 강의를 전사해 편집 구간 선택｜video-use
github.com/browser-use/video-use

❸ React 템플릿의 제목·이미지·숫자를 바꿔 반복 제작｜Remotion Skills
github.com/remotion-dev/skills

❹ 자르기·이어 붙이기·화면 비율 변환·압축｜ffmpeg-skill

❺ 음성과 자막 시점을 맞춰 영상에 적용｜agent-caption
github.com/ahkamboh/agent-caption

❻ 번역 자막을 SRT 또는 VTT로 준비｜video-subtitle-translator
github.com/alwaysmavs/agent-skills/blob/main/skills/video-subtitle-translator/SKILL.md

❼ 번역 대사와 새 음성 트랙의 시간 맞추기｜video-dubbing

❽ 앱 녹화에 설명과 기기 프레임 추가｜app-demo-agent

❾ 커서·클릭·확대가 보이는 사용법 영상 제작｜browser-video-recording
github.com/MengTo/Skills/blob/main/agent-skills/codex/browser-video-recording/SKILL.md

❿ 표지·삽화·배경용 정지 이미지 준비｜imagegen
github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/imagegen/SKILL.md

ffmpeg-skill은 Remotion에서, video-dubbing과 app-demo-agent는
아래 alwaysmavs 저장소에서 같은 이름의 독립 스킬을 확인하지 못했습니다.

github.com/alwaysmavs/agent-skills
```

prompt
```
직접 녹화한 앱 시연으로 30초짜리 데모를 만들려고 해.

첫 화면, 핵심 조작, 결과 확인이 모두 보이도록 구간과 자막을 표로 먼저 정리해 줘.

가로와 세로 화면에서 가려질 버튼을 표시하고, 원본을 수정하거나 외부에 업로드하지 마.
```

---

<a id="vertical"></a>

```
02｜koubou-video-edit（세로형 1인 설명 영상 편집）

중국어로 말하는 영상을 전사하고 다시 말한 부분과 긴 침묵을 찾아 편집하세요.
이중 언어 자막도 준비할 수 있습니다.

더우인, 위챗 채널, X, 틱톡 등에 올리는 세로 영상용입니다.
개발자가 시험한 환경은 Ubuntu 24.04 x86_64입니다.

github.com/lishanglong90/koubou-video-edit
```

---

<a id="seedance"></a>

```
03｜Seedance 2.0 Skill OS（촬영 계획과 장면 지시문 만들기）

제품 광고와 긴 이야기 등 장르별 사례를 참고해 구도, 카메라
움직임, 박자, 콘티, 인물의 행동, 화면 스타일을 정하세요.

중국어·영어·일본어 등으로 장면 지시문을 준비할 수 있습니다. 영상 생성 환경은 별도로 필요합니다.

github.com/Emily2040/seedance-2.0
```

---

<a id="blender"></a>

```
04｜Blender Agent Skills（모델링부터 게임 엔진 내보내기까지）

❶ 모델링｜형태를 잡고 UV를 펼친 뒤 재질과 텍스처 준비

❷ 캐릭터｜뼈대와 애니메이션, 의상과 머리카락 설정

❸ 장면 구성｜조명과 물리 효과를 더하고 렌더링

❹ 내보내기｜최적화한 모델을 Unity·Unreal·Godot에서
불러와 단위, 축 방향, 재질과 애니메이션 확인

소개된 스킬은 28개입니다.
화면 없이 스크립트로 처리하거나 MCP를 통해 열려 있는 Blender에서 작업할 수 있습니다.
명시된 대상은 Blender 5.2 LTS와 5.3입니다.

github.com/EL4CTEO/blender-skills
```

---

<a id="comfyui"></a>

```
05｜Hermes에서 ComfyUI 작업 흐름 다시 쓰기

❶ 이미지·영상 생성 과정 설계｜ComfyUI

여러 노드를 조합하고 기존 워크플로와 사용자 정의 노드를 활용하세요.

github.com/Comfy-Org/ComfyUI

❷ 에이전트에서 작업 실행｜Hermes용 ComfyUI 스킬

optional-skills에 포함돼 있습니다. 현재 환경에서 활성화됐는지 확인하세요.

github.com/NousResearch/hermes-agent/blob/main/optional-skills/creative/comfyui/SKILL.md
```

---

<a id="papercraft"></a>

```
06｜Papercraft（종이 팝업북 장면을 웹과 영상에 활용하기）

종이 조각의 위치와 펼쳐지는 시점을 정하고 질감, 접힌 부분의 반동, 깊이감을 조정하세요.
밝기와 여백을 비교 이미지로 확인하세요.

같은 장면을 브라우저에서 클릭할 수 있는 카드로 만들거나
프레임별로 내보내 제품 영상으로 사용할 수 있습니다.

github.com/xikhar/papercraft
```

---

<a id="media-ten"></a>

```
07｜문서부터 영상·음성까지 제작 도구 열 가지

❶ 기본 문서 작업용 스킬｜Anthropic Skills
github.com/anthropics/skills

❷ PDF 등 자료를 Markdown으로 변환｜MarkItDown
github.com/microsoft/markitdown

❸ 영상 편집과 렌더링｜HyperFrames
github.com/heygen-com/hyperframes

❹ 코드로 영상 제작｜Remotion
github.com/remotion-dev/remotion

❺ 웹에서 3D 장면 구성｜Three.js
github.com/mrdoob/three.js

❻ 설명용 애니메이션 제작｜Manim
github.com/ManimCommunity/manim

❼ 웹 요소에 움직임 추가｜Motion
github.com/motiondivision/motion

❽ 영상 속 음성을 받아써 자막 준비｜Whisper
github.com/openai/whisper

❾ 내레이션 음성 합성｜Kokoro
github.com/hexgrad/kokoro

❿ 브라우저 화면 조작과 테스트｜Playwright
github.com/microsoft/playwright

스킬과 라이브러리, 음성 모델, 브라우저 도구가 함께 들어 있습니다.
필요한 실행 환경을 각각 확인하세요.
```

---

<a id="video-template"></a>

```
08｜영상 종류에 맞춰 도구를 고르는 제작 템플릿

약 700개의 영상 제작 프롬프트를 설명 영상, 모션 그래픽, 광고,
제품 데모, 3D 장면으로 나눠 Grok 봇에 적용한 사례입니다.

영상에 따라 HTML과 Canvas, SVG와 GSAP, Three.js,
Remotion, Manim, FFmpeg 중에서 선택합니다.

❶ 애니메이션 다듬기｜Emil Kowalski의 스킬
github.com/emilkowalski/skills

❷ 효과음 설계와 청취 확인｜Earshot
github.com/Leonxlnx/earshot

Cursor 클라우드 에이전트에서 영상마다 9:16, 1:1, 16:9 중
하나를 선택해 MP4로 출력하고, 검토 결과를 다음 작업 지침에 반영합니다.
```

---

<a id="adobe"></a>

```
09｜Adobe for Creativity（Claude에서 사진·디자인·영상 편집하기）

Adobe 협업 광고에서 시연한 세 가지 작업입니다.
커넥터로 Adobe 도구에 연결하고 스킬로 작업 순서를 지정합니다.

❶ 인물 사진 보정｜Retouch Portraits
github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-retouch-portraits/SKILL.md

❷ 템플릿으로 디자인하기｜Design from Template

매장 행사에 쓸 인스타그램 스토리 템플릿을 고르고 문구, 배경색, 애니메이션을 차례로 바꿉니다.

github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-design-from-template/SKILL.md

❸ 사진과 영상 크기 조절｜Resize Photos and Videos

업로드한 영상의 화면 비율을 YouTube Shorts에 맞게 변경합니다.

github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-resize-photos-and-videos/SKILL.md
```
