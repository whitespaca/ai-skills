# 문서와 지식 관리

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md) · 게시물 12편

파일 형식에 따라 도구를 고르는 방법과 읽은 자료를 다음 작업에서 다시 쓸 수 있게 정리하는 방법을 다룬다.

- [사무 업무에 자주 쓰는 스킬 열 가지](#ten) · 중국어
- [수집·정리·작성·전달과 두 가지 유지보수 작업](#workflow) · 중국어
- [여덟 개 정보원에서 관심 분야의 소식을 모으기](#news) · 중국어
- [검색만으로 부족한 웹 작업을 브라우저에 맡기기](#access) · 중국어
- [Obsidian에서 편집할 수 있는 마인드맵](#canvas) · 중국어
- [인물과 사건을 연결해 역사 공부하기](#history) · 중국어
- [한 주제를 여러 관점에서 검토하는 원탁 토론](#roundtable) · 중국어
- [자연어로 iOS 단축어 만들기](#shortcuts) · 중국어
- [개발부터 법무까지 일곱 팀의 업무에 맞춘 도구 모음](#teams) · 영어
- [프로젝트를 시작할 때 참고할 Anthropic 저장소 일곱 곳](#anthropic-seven) · 일본어
- [독일 법무 스킬을 가상 사건 기록으로 시험하기](#test-files) · 독일어
- [팀의 작업 방식과 예시를 Notion 페이지 한 장에 담기](#notion) · 영어

---

<a id="ten"></a>

## 사무 업무에 자주 쓰는 스킬 열 가지

[@shao__meng · X 원문](https://x.com/shao__meng/status/2035718125417591128) · 2026-03-22 · TwStalker

중국어 원문 중 “什么时候用什么？”

일을 시작할 때는 자료가 어떤 형태로 들어오고, 마지막에 무엇을 건네야 하는지부터 본다. 회의 녹음과 최종 보고서 사이에는 기록을 정리하고 동료와 내용을 맞추는 과정도 있다.

| 필요한 결과 | 스킬 | 원글의 활용 예 |
| --- | --- | --- |
| 발표 파일 | [pptx](https://github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md) | 기존 발표를 읽고 템플릿에 맞춰 내용 변경 |
| PDF | [pdf](https://github.com/anthropics/skills/blob/main/skills/pdf/SKILL.md) | 스캔 문서 문자 인식, 분할과 병합, 양식 처리 |
| Word 문서 | [docx](https://github.com/anthropics/skills/blob/main/skills/docx/SKILL.md) | 제안서, 보고서, 서신을 지정한 양식으로 작성 |
| 통합 문서 | [xlsx](https://github.com/anthropics/skills/blob/main/skills/xlsx/SKILL.md) | 수식과 서식, 차트가 들어간 스프레드시트 전달 |
| 회의 기록 | [transcribe](https://github.com/openai/skills/blob/main/skills/.curated/transcribe/SKILL.md) | 녹음과 인터뷰를 글로 옮기기 |
| 사내 공유 | [internal-comms](https://github.com/anthropics/skills/blob/main/skills/internal-comms/SKILL.md) | 주간 보고, 공지, 프로젝트 현황 작성 |
| 공동 집필 | [doc-coauthoring](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) | 흩어진 아이디어를 검토할 수 있는 초안으로 구성 |
| 지식 축적 | [notion-knowledge-capture](https://github.com/openai/plugins/blob/main/plugins/notion/skills/notion-knowledge-capture/SKILL.md) | 논의와 결정 사항을 Notion에서 다시 찾을 수 있게 정리 |
| 설명용 화면 | [screenshot](https://github.com/openai/skills/blob/main/skills/.curated/screenshot/SKILL.md) | 오류 재현, 사용 설명, 교육 자료에 화면 첨부 |
| 시각적 통일 | [theme-factory](https://github.com/anthropics/skills/blob/main/skills/theme-factory/SKILL.md) | 문서와 발표 자료에서 같은 색과 서체 사용 |

> **편집자 확인**　[openai/skills](https://github.com/openai/skills)는 이전 예시 저장소로, 현재는 [openai/plugins](https://github.com/openai/plugins)를 안내한다. transcribe와 screenshot은 원글이 소개한 옛 파일을, Notion은 새 경로를 연결했다.

---

<a id="workflow"></a>

## 수집·정리·작성·전달과 두 가지 유지보수 작업

[@lxfater · X 원문](https://x.com/lxfater/status/2044781079660482801) · 2026-04-16 · Thread Reader

중국어 원문 중 “收集 → 消化 → 产出 → 汇报”

추천 목록을 따라 도구 여섯 개를 설치해도 어디에 무엇을 쓸지 모르면 달라지는 게 별로 없다. 하루를 네 단계로 나누면 각자 맡을 일이 보인다.

1. **수집** — [Web Access](https://github.com/eze-is/web-access)로 브라우저에서 직접 읽어야 하는 자료를 찾는다.
2. **정리** — 읽은 내용을 다음 글에 쓸 수 있게 연결한다. Obsidian 중심이면 [Claude Obsidian](https://github.com/AgriciDaniel/claude-obsidian), 위키를 쌓으려면 [LLM Wiki](https://github.com/ekadetov/llm-wiki)나 [LLM Wiki Skills](https://github.com/vanillaflava/llm-wiki-skills)를 살펴본다.
3. **작성** — 문장에 반복되는 표현을 다듬는다. 영어 원고에는 [Humanizer](https://github.com/blader/humanizer), 중국어 원고에는 [Humanizer-zh](https://github.com/op7418/Humanizer-zh)를 쓴다.
4. **전달** — 위의 문서 스킬로 받는 사람이 원하는 형식을 만들고, 위챗 공식 계정에 올릴 원고는 [md2wechat](https://github.com/geekjourneyx/md2wechat-skill)으로 서식을 입혀 초안함에 보낸다.

작업 중 문제가 생기면 [Superpowers](https://github.com/obra/superpowers)의 디버깅 절차로 원인을 좁힌다. 자주 반복하는 과정이 생겼다면 [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)와 함께 스킬로 정리한다.

> **편집자 확인**　브라우저에 로그인한 계정의 권한이 필요할 수 있다. 초안 작성과 실제 발행은 별개로 확인한다.

---

<a id="news"></a>

## 여덟 개 정보원에서 관심 분야의 소식을 모으기

[@lanshu · X 원문](https://x.com/lanshu/status/2013401237262336302) · 2026-01-20 · TwStalker

중국어 원문 중 “可以获取来自多个来源的实时热点新闻”

[News Aggregator Skill](https://github.com/cclank/news-aggregator-skill) 첫 버전에서는 기술 소식은 Hacker News와 Product Hunt, 개발 커뮤니티는 GitHub Trending과 V2EX로 묶었다. 중국의 스타트업과 기술 동향은 36Kr와 텐센트 뉴스 기술면에서, 사회·경제 이슈는 웨이보 실시간 검색과 월스트리트견문에서 가져온다. 메뉴 예시에서 관심 있는 정보원을 고른 뒤 출력 형식을 바꿔 쓸 수 있다.

> **편집자 확인**　여덟 곳은 출시 당시 구성이다. 이후 저장소에는 추가 정보원과 사용자 지정 구독 방법도 문서화됐다.

---

<a id="access"></a>

## 검색만으로 부족한 웹 작업을 브라우저에 맡기기

[@eze_is_1 · X 원문](https://x.com/eze_is_1/status/2035907179652522324) · 2026-03-23 · TwStalker

중국어 원문 중 “自动总结站点操作经验”

[Web Access](https://github.com/eze-is/web-access)를 만든 이유는 자료를 찾을 때마다 검색과 페이지 읽기, 브라우저 조작을 사용자가 하나씩 지정하는 수고를 줄이기 위해서다. 여러 페이지를 비교하거나 웹앱을 실제로 조작해 테스트할 수 있다. 사이트에서 성공한 절차를 정리해 다음 작업에서 참고하는 기능도 넣었다.

---

<a id="canvas"></a>

## Obsidian에서 편집할 수 있는 마인드맵

[@LinearUncle · X 원문](https://x.com/LinearUncle/status/2009514546617307452) · 2026-01-09 · TwStalker

중국어 원문 중 “用来画各种精美的图形”

[Obsidian Skills](https://github.com/obsidianmd/obsidian-skills)의 [json-canvas](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/json-canvas/SKILL.md)를 설치한 뒤 보관함에서 Claude Code를 열었다. 주제 하나를 주고 개념 사이의 관계를 그려 달라고 하면 Obsidian의 캔버스에서 펼쳐 볼 수 있다. 원글에서는 자산을 모으는 방법을 주제로 삼았다.

> **편집자 확인**　원글의 kepano/obsidian-skills는 현재 obsidianmd 소유로 연결된다. 복사할 때는 현재 저장소의 폴더 구조를 기준으로 삼는다.

---

<a id="history"></a>

## 인물과 사건을 연결해 역사 공부하기

[@vista8 · X 원문](https://x.com/vista8/status/2009138313618477105) · 2026-01-08 · TwStalker

중국어 원문 중 “先搜索清朝的皇帝和故事”

[Canvas 스킬](https://github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/json-canvas/SKILL.md)을 쓰면서 청나라 황제들과 관련 일화를 먼저 찾아보고 전체 관계를 한 장에 그려 달라고 했다. 조사한 사실을 캔버스에 놓고 관계를 보면서 공부하는 방식이 인상적이었다.

> **편집자 확인**　앞 글이 파일을 만드는 방법을 다룬다면 이 글은 조사 결과를 배치하는 예다. 연결선이 재위 순서인지, 혈연인지, 사건과의 관련성인지 표시하면 읽기 편하다.

---

<a id="roundtable"></a>

## 한 주제를 여러 관점에서 검토하는 원탁 토론

[@lijigang · X 원문](https://x.com/lijigang/status/2036463085326905538) · 2026-03-25 · TwStalker

중국어 원문 중 “把「圆桌讨论」的skill 也添加进来了”

평소에 여러 번 써 보고 쓸 만하다고 판단한 스킬을 한 저장소에 모으고 있다. 이번에는 원탁 토론을 진행하는 스킬도 추가했다.

> **편집자 확인**　[LJG Skills](https://github.com/lijigang/ljg-skills)의 `ljg-roundtable`은 주제 하나에 관점이 다른 발언을 여러 차례 주고받고 토론 내용을 기록하는 방식이다. 실제 인물의 발언을 인용할 근거로 사용할 수는 없다.

---

<a id="shortcuts"></a>

## 자연어로 iOS 단축어 만들기

[@xin_pai88825 · X 원문](https://x.com/xin_pai88825/status/2011636241109041399) · 2026-01-15 · TwStalker

중국어 원문 중 “用语义的方式直接生成 ios快捷指令”

어떤 동작을 하고 싶은지 말로 설명하면 [Shortcuts Generator](https://github.com/drewocarr/generate-shortcuts-skill)가 iOS 단축어를 만들어 준다.

> **편집자 확인**　저장소는 macOS와 iOS용 `.shortcut` 파일 생성, 서명, 가져오기를 구분해 설명한다. 실행 전 단축어 편집기에서 파일 접근과 외부 전송 동작을 확인한다.

---

<a id="teams"></a>

## 개발부터 법무까지 일곱 팀의 업무에 맞춘 도구 모음

[@cyrilXBT · X 원문](https://x.com/cyrilXBT/status/2098652326248493447) · 2026-09-12 · TwStalker

영어 원문 중 “Every department, installable”

부서마다 자주 하는 일을 기준으로 Claude에서 사용할 도구를 정리했다.

| 팀 | 담당 작업과 도구 |
| --- | --- |
| 개발 | [Superpowers](https://github.com/obra/superpowers)로 개발 절차를 잡고 [Context7](https://github.com/upstash/context7)으로 문서를 찾는다. [Anthropic Skills](https://github.com/anthropics/skills)의 skill-creator, mcp-builder, webapp-testing과 [Claude-Mem](https://github.com/thedotmack/claude-mem)도 목록에 넣었다. |
| 디자인 | [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [Taste Skill](https://github.com/Leonxlnx/taste-skill), [Transitions](https://github.com/Jakubantalik/transitions.dev)와 Anthropic의 frontend-design, web-artifacts-builder, brand-guidelines를 조합한다. |
| 마케팅 | [Marketing Skills](https://github.com/coreyhaines31/marketingskills)로 광고 문구, 검색 최적화, 잠재 고객을 모을 자료와 캠페인을 준비한다. |
| 소셜 미디어 | [Social Media Skills](https://github.com/charlie947/social-media-skills)로 게시물과 릴스, 썸네일을 만들고 콘텐츠 운영을 관리한다. |
| 재무 | [Finance](https://claude.com/marketplace/plugins/finance)에서 재무제표 작성과 계정 대사, 감사 준비를 다룬다. |
| 소규모 사업 운영 | [Small Business](https://claude.com/marketplace/plugins/small-business)에서 현금 흐름과 급여, 청구서 업무를 다룬다. |
| 법무 | [Legal](https://claude.com/marketplace/plugins/legal)에서 계약서와 비밀유지계약 검토, 규정 준수 업무를 다룬다. |

---

<a id="anthropic-seven"></a>

## 프로젝트를 시작할 때 참고할 Anthropic 저장소 일곱 곳

[@edosan_ai · X 원문](https://x.com/edosan_ai/status/2126833798805586189) · 2026-11-29 · TwStalker

일본어 원문 중 “自分のプロジェクトにそのまま使える7つ”

Claude를 처음 설정할 때 이미 공개된 작업 사례 중 내 업무와 가까운 것을 골라 본다.

1. [Claude Code Playground](https://github.com/anthropics/claude-code-playground)에서 훅과 CLAUDE.md, 작업 절차를 살펴본다.
2. [Skills](https://github.com/anthropics/skills)에서 Word, PDF, 발표 자료와 Excel 파일을 다루는 지침을 찾는다.
3. [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official)에서 Telegram 같은 외부 서비스와 연결할 플러그인을 고른다.
4. [Launch Your Agent](https://github.com/anthropics/launch-your-agent)에서 만들고 싶은 도구에 관한 질문에 답해 전용 에이전트를 구성하고 일정을 설정한다.
5. [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins)에서 영업, 마케팅, 재무, 법무 등 직무별 플러그인을 찾는다.
6. [Claude Quickstarts](https://github.com/anthropics/claude-quickstarts)의 고객 지원 봇과 재무 데이터 분석 예제를 내 프로젝트에 맞게 바꾼다.
7. [Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)로 지시문 작성법을 연습한다.

나라면 네 번째를 먼저 시험해 보겠다.

> **편집자 확인**　공개된 코드로 에이전트를 배포하거나 일정을 실행할 때는 연결할 서비스의 계정 요건과 사용료를 따로 확인해야 한다.

---

<a id="test-files"></a>

## 독일 법무 스킬을 가상 사건 기록으로 시험하기

[@Klotzkette · X 원문](https://x.com/Klotzkette/status/2060391897919635842) · 2026-05-30 · TwStalker

독일어 원문 중 “mit Testakten zuhauf”

[독일 법무용 플러그인과 스킬](https://github.com/Klotzkette/claude-fuer-deutsches-recht)을 공개하면서 실습용 사건 기록도 여럿 넣었다. 실제 업무에서 만날 법한 까다로운 상황을 가상으로 만들었고 정해진 모범 답안은 없다. 각자 쓰는 AI가 자료에서 어떤 쟁점을 찾아내고 어떻게 처리하는지 시험해 볼 수 있다.

이어지는 글에서는 이웃 간 분쟁, 공동주택 관리, 독일연구재단 연구비 신청 등에 쓸 수 있는 자료를 소개한다.

---

<a id="notion"></a>

## 팀의 작업 방식과 예시를 Notion 페이지 한 장에 담기

[@NotionHQ · X 원문](https://x.com/NotionHQ/status/2090500028393726026) · 2026-08-21 · Thread Reader

영어 원문 중 “Add your process, examples, references, and preferred format”

팀에서 잘 마무리한 작업 하나를 골라 Notion 에이전트에게 스킬로 정리해 달라고 한다. 스킬 페이지에 진행 순서와 예시, 참고 자료, 원하는 결과 형식을 적는다. 다른 페이지처럼 공유하면 동료들이 같은 절차를 쓰면서 함께 개선할 수 있다.

자동 사용을 켜면 에이전트가 작업에 맞는 스킬을 고른다. Notion에서 원본을 관리하면서 데스크톱 앱을 통해 SKILL.md와 승인한 첨부 파일을 받아 Claude Code나 Codex, Cursor 등에서도 쓸 수 있다.

> **편집자 확인**　[Notion의 스킬 관리 안내](https://www.notion.com/help/create-and-manage-skills)에서 공유와 내보내기 설정을 확인할 수 있다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 회의 전사문에서 결정된 사항, 아직 의견이 갈리는 사항, 담당자와 기한을 분리해 줘. 각 항목에 근거 발언의 시각을 붙이고 담당자가 명시되지 않은 곳은 미정으로 남겨 줘. 공유 전 검토용 Markdown으로만 작성해 줘.

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md)
