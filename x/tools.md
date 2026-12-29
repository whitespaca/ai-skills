# 스킬 찾기와 관리

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md) · 게시물 14편

추천 묶음을 살펴본 뒤 필요한 항목을 고르고, 로컬 목록을 관리하거나 직접 만든 스킬을 나누는 방법을 다룬다.

- [처음 설치한 다섯 가지를 어떻게 나눠 썼나](#first-kit) · 중국어
- [콘텐츠 제작부터 인터랙션까지 빈자리를 채우는 네 가지](#four-gaps) · 중국어
- [여러 코딩 도구에서 같은 스킬을 설치하려면](#skills-cli) · 중국어
- [목록이 너무 길어지면 실행 계획부터 살펴본다](#aas) · 중국어
- [지금 필요한 스킬만 고르는 VibeSkills](#vibeskills) · 중국어
- [반복하던 절차를 배포 가능한 스킬로 만들기](#qiaomu) · 중국어
- [4월 25일에 고른 개발·발표·마케팅 프로젝트 열 가지](#april-picks) · 중국어
- [MCP 도구의 사용법이 실제 버전과 어긋날 때](#mcp) · 중국어
- [프로젝트를 시작할 때 참고할 저장소 다섯 곳](#five-starters) · 스페인어
- [지금 저장소에 맞는 자동화 후보를 찾는 방법](#setup) · 스페인어
- [서비스 개발팀이 제공하는 스킬을 열 가지 용도로 나누기](#official-skills) · 일본어
- [인기 저장소 열 곳에서 실제로 가져올 수 있는 것](#catalogs) · 프랑스어
- [여러 코딩 도구의 기록에서 반복 작업을 찾아 스킬로 만들기](#beacon) · 일본어
- [스킬 지시문을 고친 뒤 실제로 나아졌는지 평가하기](#skillopt) · 영어

---

<a id="first-kit"></a>

## 처음 설치한 다섯 가지를 어떻게 나눠 썼나

[@yanhua1010 · X 원문](https://x.com/yanhua1010/status/2010690881397940340) · 2026-01-12 · TwStalker

중국어 원문 중 “推荐一些我目前安装的Claude Skills”

여러 단계가 필요한 일이라면 [Planning with Files](https://github.com/OthmanAdi/planning-with-files)에 먼저 진행 순서를 적어 둔다. 다른 스킬을 언제 쓸지도 그 계획에서 정할 수 있다. 아이디어를 구체화하고 요구사항을 문서로 남긴 뒤 구현과 테스트까지 이어 갈 때는 [Superpowers](https://github.com/obra/superpowers)를 쓴다.

기본 예시는 [Anthropic Skills](https://github.com/anthropics/skills)에서 찾았다. 글을 쓰는 일에는 두 가지를 더 골랐다. Markdown 원고를 X 장문 편집기에 옮기는 [X Article Publisher](https://github.com/wshuyi/x-article-publisher-skill)와 PDF나 유튜브 자료를 바탕으로 작업할 때 쓰는 [NotebookLM Skill](https://github.com/PleasePrompto/notebooklm-skill)이다. 특히 다른 플랫폼에도 원고를 옮기는 과정을 재사용할 수 있을지 궁금했다.

> **편집자 확인**　NotebookLM 저장소는 2026년 9월 유지보수 종료를 공지했다. README의 중심 기능은 이미 넣어 둔 자료에 대한 질의다. 원문이 언급한 자동 업로드는 현재 지원 여부를 확인하지 못했다.

---

<a id="four-gaps"></a>

## 콘텐츠 제작부터 인터랙션까지 빈자리를 채우는 네 가지

[@guishou_56 · X 원문](https://x.com/guishou_56/status/2020703609457869241) · 2026-02-09 · Thread Reader

중국어 원문 중 “补充4个场景更全的”

앞서 개발 도구를 소개하고 나니 다른 일에는 뭘 쓰느냐는 질문이 왔다. 매일 하는 일에서 빠져 있던 네 자리를 이렇게 채웠다.

| 필요한 일 | 추천한 도구 | 글쓴이가 고른 이유 |
| --- | --- | --- |
| 한 주제를 여러 매체로 표현하기 | [Baoyu Skills](https://github.com/JimLiu/baoyu-skills) | 샤오훙수 카드, 슬라이드, 만화로 각각 구성한다. |
| 작업을 다음 대화에서 이어가기 | [Planning with Files](https://github.com/OthmanAdi/planning-with-files) | 계획과 진행 상황, 새로 알게 된 사실을 Markdown으로 남긴다. |
| 터치와 화면 전환 다듬기 | [interaction-design](https://github.com/wshobson/agents/blob/main/plugins/ui-design/skills/interaction-design/SKILL.md) | 손짓, 로딩 표시, 화면 전환 시점에 어떤 반응을 줄지 설계한다. |
| 예시를 보고 직접 만들기 | [Anthropic Skills](https://github.com/anthropics/skills) | 디자인, 테스트, 브랜드 문서의 예시를 한곳에서 살펴본다. |

---

<a id="skills-cli"></a>

## 여러 코딩 도구에서 같은 스킬을 설치하려면

[@vikingmute · X 원문](https://x.com/vikingmute/status/2013241032700555601) · 2026-01-19 · TwStalker

중국어 원문 중 “AI skills 的 包管理器”

Vercel이 [skills](https://github.com/vercel-labs/skills)를 패키지 관리자처럼 만들고 있다. [Vercel의 예시 묶음](https://github.com/vercel-labs/agent-skills)으로 시험하니 이 컴퓨터에 Claude Code, OpenCode, Cursor 중 어떤 프로그램이 있는지 찾아서 도구마다 맞는 위치에 설치할 수 있었다. 당시에는 막 나온 도구였지만 스킬을 배포하는 방법으로 눈여겨볼 만했다.

> **편집자 확인**　글이 나온 뒤 [skills.sh](https://skills.sh/)에서 스킬을 찾을 수 있게 됐다. CLI와 그 CLI로 가져오는 개별 스킬은 배포 주체가 다를 수 있다.

---

<a id="aas"></a>

## 목록이 너무 길어지면 실행 계획부터 살펴본다

[@iluciddreaming · X 원문](https://x.com/iluciddreaming/status/2134823671906857313) · 2026-12-21 · X指数榜

중국어 원문 중 “选完以后先给人过目”

수천 개의 스킬을 하나씩 읽으면서 고르기는 어렵다. [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills)는 목록 외에 AAS Core도 제공한다. 로컬에 보관한 목록을 검색하고 에이전트가 작업에 맞는 후보를 고르면 사용자는 실행 전에 계획을 살펴본다. 명령줄, MCP, 플러그인 중 작업 환경에 맞는 경로로 연결한다.

---

<a id="vibeskills"></a>

## 지금 필요한 스킬만 고르는 VibeSkills

[@Ryrenz · X 원문](https://x.com/Ryrenz/status/2125757234055393686) · 2026-11-26 · X指数榜

중국어 원문 중 “从你装的一堆 Skill 里自动挑”

설치한 스킬이 늘어날수록 이번 요청에 어느 것을 쓸지 고르는 일도 커진다. [VibeSkills](https://github.com/foryourhealth111-pixel/Vibe-Skills)는 로컬 스킬 중 관련 있는 것만 고른 뒤 에이전트가 맡을 일을 나눈다. 글쓴이가 주목한 건 이 과정에서 요청에 필요한 토큰도 줄었다는 실험 결과다.

> **편집자 확인**　프로젝트가 공개한 수치는 v4.1.0을 OpenHands와 DeepSeekV4Flash-VE 조합에서 시험한 결과다. 사용 중인 모델의 비용을 추정할 때 그대로 적용하기 어렵다.

---

<a id="qiaomu"></a>

## 반복하던 절차를 배포 가능한 스킬로 만들기

[@vista8 · X 원문](https://x.com/vista8/status/2084637837371351222) · 2026-08-04 · TwStalker

중국어 원문 중 “生成 Skill 的 Skill”

스킬을 만드는 일도 하나의 스킬로 묶었다. [Qiaomu Meta Skill](https://github.com/joeseesun/qiaomu-meta-skill)은 비슷한 공개 스킬을 먼저 찾아보고, 어떤 요청에 반응해야 하는지와 파일 형식을 점검한다. 다른 사람에게 공유할 때 필요한 GitHub 게시 준비와 설치 명령 작성, API 키가 섞였는지 확인하는 일까지 맡긴다. 자기 작업 순서에 맞게 복사본을 손보는 방법도 권한다.

---

<a id="april-picks"></a>

## 4월 25일에 고른 개발·발표·마케팅 프로젝트 열 가지

[@GoSailGlobal · X 원문](https://x.com/GoSailGlobal/status/2047940099506372701) · 2026-04-25 · Thread Reader

중국어 원문 중 “今日新鲜 Skills 精选 Top 10”

이날 눈에 띈 흐름은 직접 만든 도구를 연결하고, 결과를 발표 자료로 옮기고, 여러 개발 환경에서 함께 쓰는 과정이었다.

| 분야 | 원글에서 다룬 프로젝트와 쓰임새 |
| --- | --- |
| 도구 연결 | TypeScript로 MCP 서버를 만드는 [vitemcp](https://github.com/punkpeye/fastmcp)와 여러 에이전트 세션을 tmux에서 관리하는 [OpenSessions](https://github.com/Ataraxy-Labs/opensessions)를 골랐다. |
| 설계와 구현 | [Spec-Driven Develop](https://github.com/zhu1090093659/spec_driven_develop)은 막연한 재작성 요구를 명세로 바꾼다. [Awesome Harness Engineering](https://github.com/ai-boost/awesome-harness-engineering)은 평가·메모리·권한 관련 자료를 모았다. |
| 디자인과 발표 | [DESIGN.md 추출 확장](https://github.com/bergside/design-md-chrome)으로 웹 스타일을 정리한다. [Guizang PPT](https://github.com/op7418/guizang-ppt-skill)는 가로로 넘기는 잡지형 발표 자료를 만든다. 컨설팅 보고서형 PPTX용으로는 `seulee26/mckinsey-pptx`를 꼽았다. |
| 분야별 모음 | 마케팅에 특화된 [fullstack-mkt-skills](https://github.com/minhnv0807/ai-business-skills)와 여러 직무의 판단 기준을 모은 [Asgard Skills](https://github.com/asgard-ai-platform/skills)를 소개한다. |
| 동기화 | [Skills Link](https://github.com/shanliuling/skills-link)로 하나의 스킬 폴더를 여러 앱과 연결한다. |

> **편집자 확인**　원문의 vitemcp와 fullstack-mkt-skills 링크는 각각 FastMCP와 ai-business-skills로 연결된다. mckinsey-pptx는 해당 경로에서 저장소를 확인할 수 없어 이름만 남겼다.

---

<a id="mcp"></a>

## MCP 도구의 사용법이 실제 버전과 어긋날 때

[@dotey · X 원문](https://x.com/dotey/status/2125421676582043960) · 2026-11-25 · X指数榜

중국어 원문 중 “Skills 现在可以和 MCP 一起发布了”

MCP 서버에서 도구를 바꿨는데 사용법을 설명한 스킬이 예전 버전이라면 에이전트는 잘못된 방식으로 호출할 수 있다. Skills over MCP를 쓰면 둘을 서버에서 함께 제공할 수 있다.

Tasks는 오래 걸리는 요청을 맡겨 두고 다른 작업을 계속하게 해 준다. Elicitation은 실행에 필요한 정보를 사용자에게 다시 묻는 기능이다. 글쓴이는 중요한 저장소를 지우기 전에 저장소 이름을 직접 입력하게 하는 예를 들었다.

> **편집자 확인**　[Anthropic 한국어 발표문](https://claude.com/ko/resources/articles/skills-over-mcp-tasks-and-more)은 발표 당시 Skills over MCP를 공개 베타로 소개했다. 저장소 이름을 묻는 동작은 활용 예시다.

---

<a id="five-starters"></a>

## 프로젝트를 시작할 때 참고할 저장소 다섯 곳

[@OchoaLabs · X 원문](https://x.com/OchoaLabs/status/2131700368530678053) · 2026-12-12 · TwStalker

스페인어 원문 중 “Estos son 5 repositorios”

새 프로젝트에 쓸 에이전트를 직접 구성하려면 먼저 다른 사람이 만든 예시를 열어 보는 게 좋다. 같은 GitHub 저장소라도 꺼내 쓸 수 있는 부분이 다르다.

| 찾고 있는 것 | 글쓴이가 추천한 저장소 |
| --- | --- |
| 직무별 역할 | [Agency Agents](https://github.com/msitarzewski/agency-agents)에서 개발, 디자인, 영업, 제품 기획, 고객 지원 같은 역할을 고른다. |
| 필요한 개발 기능만 골라 설치 | [Agents](https://github.com/wshobson/agents)에서 언어별 개발, 코드 검토, 인프라, 테스트 관련 플러그인을 찾는다. |
| 부서별 업무 절차 | [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins)는 영업, 마케팅, 재무, 법무, 고객 지원, 데이터 분석을 나눠 놓았다. |
| 동작하는 예제 | [Claude Quickstarts](https://github.com/anthropics/claude-quickstarts)로 Slack 봇이나 고객 지원 에이전트의 내부 구성을 살펴본다. |
| 소프트웨어 개발 순서 | [Agent Skills](https://github.com/addyosmani/agent-skills)에서 명세 작성부터 테스트와 배포까지 필요한 단계를 고른다. |

내가 먼저 볼 곳은 Quickstarts다. 직접 실행해 보고 어떤 구성이 효과적인지 파악한 다음 내 프로젝트에 맞춰 바꾸기 좋다.

---

<a id="setup"></a>

## 지금 저장소에 맞는 자동화 후보를 찾는 방법

[@santtiagom_ · X 원문](https://x.com/santtiagom_/status/2059772784264228975) · 2026-05-28 · TwStalker

스페인어 원문 중 “detecta frameworks y dependencias”

Claude Code를 처음 쓴다면 프로젝트에 어떤 자동화가 필요한지 파악하는 것부터 시작해 보자. [Claude Code Setup](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-code-setup/README.md)은 저장소를 읽고 프레임워크와 의존성을 파악한 뒤 훅, 스킬, MCP 서버, 하위 에이전트로 나눠 후보를 제시한다. 같은 기술 스택을 쓰는 프로젝트에서 흔히 자동화하는 일이 뭔지 이해하는 데 시간을 아낄 수 있다.

> **편집자 확인**　[추천에 사용하는 스킬](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-code-setup/skills/claude-automation-recommender/SKILL.md)에서 후보를 선정하는 기준을 읽을 수 있다.

---

<a id="official-skills"></a>

## 서비스 개발팀이 제공하는 스킬을 열 가지 용도로 나누기

[@SuguruKun_ai · X 원문](https://x.com/SuguruKun_ai/status/2050424990940684716) · 2026-05-02 · TwStalker

일본어 원문 중 “公式提供スキル”

공개 스킬을 고를 때는 해당 도구를 만드는 팀이 제공하는 자료부터 살펴본다. 내가 정리한 열 가지 용도는 다음과 같다.

| 용도 | 원글에서 고른 자료 |
| --- | --- |
| 스킬 작성 | [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)로 호출 조건과 지시문을 다듬는다. |
| 문서 편집 | [Anthropic Skills](https://github.com/anthropics/skills)의 pptx, docx, xlsx, pdf를 파일에 맞춰 쓴다. |
| MCP 서버 제작 | [mcp-builder](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md)로 설계, 구현, 테스트를 진행한다. |
| 결제 연동 | [Stripe Best Practices](https://github.com/stripe/ai/blob/main/skills/stripe-best-practices/SKILL.md)에서 SDK 통합 방식을 찾는다. |
| Next.js 개발 | [next-best-practices의 이전 저장소](https://github.com/vercel-labs/next-skills)에서 프레임워크 사용 지침이 어디로 옮겨졌는지 확인한다. |
| 서버리스 개발 | [Workers Best Practices](https://github.com/cloudflare/skills/blob/main/skills/workers-best-practices/SKILL.md)로 Workers와 데이터 저장소를 연결한다. |
| Gemini 연동 | [gemini-api-dev](https://github.com/google-gemini/gemini-skills/blob/main/skills/gemini-api-dev/SKILL.md)로 API 사용법을 살핀다. |
| SNS 게시 준비 | [Typefully](https://github.com/typefully/agent-skills/blob/main/skills/typefully/SKILL.md)로 형식을 고르고 이미지를 넣어 초안을 만든다. |
| 코드 기반 영상 | [Remotion Skills](https://github.com/remotion-dev/skills)로 영상 구성과 렌더링을 다룬다. |
| 외부 서비스 연결 | [Composio](https://github.com/ComposioHQ/composio/blob/next/skills/composio/SKILL.md)로 필요한 앱을 연결한다. |

내가 특히 자주 쓰는 세 가지는 스킬을 직접 만들 때의 skill-creator, 매일 초안을 준비할 때의 Typefully, 사내 도구를 연결할 때의 mcp-builder다.

> **편집자 확인**　Vercel은 next-best-practices의 참고 지식을 Next.js 내장 문서와 에이전트 지침으로 옮겼다. 현재 별도로 설치할 수 있는 스킬은 [Next.js의 skills 디렉터리](https://github.com/vercel/next.js/tree/canary/skills)에서 확인한다.

---

<a id="catalogs"></a>

## 인기 저장소 열 곳에서 실제로 가져올 수 있는 것

[@Chlowcr9 · X 원문](https://x.com/Chlowcr9/status/2089291147734581299) · 2026-08-17 · TwStalker

프랑스어 원문 중 “collections de skills, plugins pour agents et catalogues”

GitHub에서 스킬을 찾다 보면 개별 스킬과 플러그인 묶음, 검색용 목록, 디자인 앱이 함께 나온다. 게시 당시 관심을 많이 받은 열 곳을 용도별로 살펴봤다.

- **작업 도구** — [Open Design](https://github.com/nexu-io/open-design)은 프로토타입과 발표 자료 등 시각 결과물을 만드는 앱이다. [Agent Skills](https://github.com/addyosmani/agent-skills)는 명세, 구현, 성능 점검, 출시 과정에 맞춘 개발 절차를 모았다.
- **생태계별 목록** — [Awesome Claude Skills](https://github.com/ComposioHQ/awesome-claude-skills)는 여러 에이전트에서 쓸 자료를, [Awesome OpenClaw Skills](https://github.com/VoltAgent/awesome-openclaw-skills)는 OpenClaw 등록 항목을 분류한다. [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)는 명령과 훅, 설정 사례까지 다룬다.
- **선택과 구성** — [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills)는 로컬 목록에서 작업에 필요한 후보를 고른다. [Agents](https://github.com/wshobson/agents)는 개발 플러그인을 제공하고, [Awesome Copilot](https://github.com/github/awesome-copilot)은 Copilot용 지침과 에이전트, 워크플로를 모은다.
- **전문 작업** — [Humanizer](https://github.com/blader/humanizer)는 영어 문장의 과장과 반복을 살핀다. [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)는 과학 계산과 시각화에 쓸 수 있는 자료를 모았다.

목록에 함께 실려 있어도 각 항목의 언어, 이용 조건, 필요한 외부 서비스가 다르다. 설치할 항목을 개별적으로 살펴보길 권한다.

---

<a id="beacon"></a>

## 여러 코딩 도구의 기록에서 반복 작업을 찾아 스킬로 만들기

[@sumika45379 · X 원문](https://x.com/sumika45379/status/2115783215143403611) · 2026-10-29 · TwStalker

일본어 원문 중 “くり返す作業を見つけてスキル化”

Cursor에서 문제를 해결한 과정이 Claude Code나 Codex로 자동 전달되지는 않았다. [Beacon](https://github.com/Asymptote-Labs/agent-beacon)은 지시, 도구 호출, 파일 변경을 검색할 수 있게 기록한다. 한 도구에서 작업을 멈췄을 때 다른 도구가 직전 기록을 찾아 이어 갈 수 있다.

시연에서는 개발 서버 시작, 화면 캡처, 공개까지 반복하던 순서를 스킬 하나로 정리했다. 이미 설치한 스킬도 사용 기록을 보고 남겨 둘 것, 합칠 것, 정리할 것으로 나눈다.

> **편집자 확인**　기록에 프로젝트 지시와 파일 정보가 들어갈 수 있다. 적용 전에 수집할 프로젝트와 저장 위치를 정한다.

---

<a id="skillopt"></a>

## 스킬 지시문을 고친 뒤 실제로 나아졌는지 평가하기

[@oliviscusAI · X 원문](https://x.com/oliviscusAI/status/2079247143802687744) · 2026-07-21 · TwStalker

영어 원문 중 “an optimizer evaluates the output”

[SkillOpt](https://github.com/microsoft/SkillOpt)는 스킬을 수정할 때 감으로 개선 여부를 판단하는 수고를 덜어 준다. 기본 모델이 같은 유형의 과제를 풀면 별도의 최적화 모델이 성공한 과정과 실패한 과정을 비교한다. 차이를 단서로 지시문을 고쳐 보고, 평가 점수가 나아지지 않으면 변경을 채택하지 않는다.

> **편집자 확인**　글에서 강조한 모델 간 재사용 효과는 과제와 평가 환경에 따라 달라진다. 실제로 쓸 입력 중 일부는 수정 과정에서 빼 두고 마지막 비교에 쓰는 편이 좋다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 최근 세 번의 코드 리뷰에서 내가 반복한 지시를 찾아 공통 단계만 뽑아 줘. 기존 스킬과 겹치는지 먼저 확인하고, 새로 만들 필요가 있으면 적용할 예시 두 개와 적용하면 안 되는 예시 두 개를 작성해 줘. 파일은 아직 바꾸지 마.

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md)
