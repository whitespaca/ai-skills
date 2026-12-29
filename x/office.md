# 문서와 지식 관리

<a id="ten"></a>

```
01｜사무 업무의 결과물별 스킬 열 가지

❶ 발표 템플릿에 맞춰 내용 수정｜pptx
github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md

❷ 스캔 문서 문자 인식과 PDF 분할·병합｜pdf
github.com/anthropics/skills/blob/main/skills/pdf/SKILL.md

❸ Word 제안서·보고서·서신 작성｜docx
github.com/anthropics/skills/blob/main/skills/docx/SKILL.md

❹ 수식·서식·차트를 포함한 통합 문서 제작｜xlsx
github.com/anthropics/skills/blob/main/skills/xlsx/SKILL.md

❺ 회의와 인터뷰 녹음 전사｜transcribe（이전 예시）
github.com/openai/skills/blob/main/skills/.curated/transcribe/SKILL.md

❻ 주간 보고와 프로젝트 공지｜internal-comms
github.com/anthropics/skills/blob/main/skills/internal-comms/SKILL.md

❼ 흩어진 아이디어를 공동 검토용 초안으로 구성｜doc-coauthoring
github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md

❽ 논의 내용과 결정 사항을 Notion에 기록｜notion-knowledge-capture
github.com/openai/plugins/blob/main/plugins/notion/skills/notion-knowledge-capture/SKILL.md

❾ 오류 재현과 교육용 화면 캡처｜screenshot（이전 예시）
github.com/openai/skills/blob/main/skills/.curated/screenshot/SKILL.md

❿ 문서와 발표 자료의 색상·서체 통일｜theme-factory
github.com/anthropics/skills/blob/main/skills/theme-factory/SKILL.md

OpenAI의 이전 스킬 예시와 현재 플러그인 저장소

github.com/openai/skills
github.com/openai/plugins
```

prompt
```
회의 전사문에서 결정된 사항, 아직 의견이 갈리는 사항, 담당자와 기한을 분리해 줘.

각 항목에 근거 발언의 시각을 붙이고 담당자가 명시되지 않은 곳은 미정으로 남겨 줘.

공유 전 검토용 Markdown으로만 작성해 줘.
```

---

<a id="workflow"></a>

```
02｜자료 수집부터 원고 전달까지

❶ 브라우저로 읽을 자료 수집｜Web Access
github.com/eze-is/web-access

❷ Obsidian에 자료를 연결해 정리｜Claude Obsidian
github.com/AgriciDaniel/claude-obsidian

❸ 관련 문서를 주제별 위키로 구성｜LLM Wiki
github.com/ekadetov/llm-wiki

❹ 위키 문서 작성과 유지 관리｜LLM Wiki Skills
github.com/vanillaflava/llm-wiki-skills

❺ 영어 원고의 반복 표현 교정｜Humanizer
github.com/blader/humanizer

❻ 중국어 문장의 군더더기 정리｜Humanizer-zh
github.com/op7418/Humanizer-zh

❼ 위챗 공식 계정용 서식 적용과 초안 저장｜md2wechat
github.com/geekjourneyx/md2wechat-skill

❽ 문제가 생겼을 때 원인 추적｜Superpowers
github.com/obra/superpowers

❾ 자주 반복하는 과정을 스킬로 만들기｜skill-creator
github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md

브라우저에서 사용할 계정의 권한을 살피고 초안 저장과 실제 발행을 구분하세요.
```

---

<a id="news"></a>

```
03｜News Aggregator Skill（관심 분야별 뉴스 모으기）

❶ 기술 소식｜Hacker News · Product Hunt

❷ 개발 커뮤니티｜GitHub Trending · V2EX

❸ 중국 스타트업과 기술｜36Kr · 텐센트 뉴스 기술면

❹ 사회와 경제｜웨이보 실시간 검색 · 월스트리트견문

초기 정보원 여덟 곳입니다. 관심 있는 매체를 골라 출력 형식을 정하고 필요한 구독을 추가하세요.

github.com/cclank/news-aggregator-skill
```

---

<a id="access"></a>

```
04｜Web Access（검색과 브라우저 조작 연결하기）

검색한 페이지를 읽고 여러 출처를 비교하거나 웹앱을 실제로 조작해 테스트하세요.

사이트에서 성공한 작업 순서를 정리해 두면 다음에 같은 작업을 할 때 참고할 수 있습니다.

github.com/eze-is/web-access
```

---

<a id="canvas"></a>

```
05｜Obsidian에서 편집할 수 있는 마인드맵 만들기

❶ 보관함에 적용할 도구｜Obsidian Skills

이전 kepano 저장소는 obsidianmd로 이전했습니다. 현재 폴더 구조를 확인하세요.

github.com/obsidianmd/obsidian-skills

❷ 개념 사이의 관계 그리기｜json-canvas

보관함에서 Claude Code를 열고 주제와 관련
개념을 .canvas 파일로 만들어 달라고 요청하세요.
Obsidian에서 배치와 연결선을 편집할 수 있습니다.

github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/json-canvas/SKILL.md
```

---

<a id="history"></a>

```
06｜json-canvas（역사 속 인물과 사건 연결하기）

청나라 황제들과 관련 일화를 조사한 뒤 인물과 사건을 한 캔버스에 배치하세요.

연결선마다 재위 순서, 혈연, 사건과의 관련성 중 어떤
관계인지 적으면 서로 다른 시기의 일을 구분하기 쉽습니다.

github.com/obsidianmd/obsidian-skills/blob/main/plugins/obsidian/skills/json-canvas/SKILL.md
```

---

<a id="roundtable"></a>

```
07｜LJG Skills（관점이 다른 원탁 토론）

ljg-roundtable에 한 가지 논제를 주고 서로
다른 관점에서 여러 차례 의견을 주고받도록 하세요.

토론 기록에서 합의점과 남은 쟁점을 나누세요. 생성된 발언은 실제 인물의 인용문으로 사용하지 마세요.

github.com/lijigang/ljg-skills
```

---

<a id="shortcuts"></a>

```
08｜Shortcuts Generator（자연어로 단축어 만들기）

원하는 동작을 설명해 macOS·iOS용 .shortcut 파일을 만드세요.
서명과 가져오기 절차를 확인한 뒤 실행 전 단축어 편집기에서 파일 접근과 외부 전송 동작을 검토하세요.

github.com/drewocarr/generate-shortcuts-skill
```

---

<a id="teams"></a>

```
09｜일곱 팀의 업무에 맞는 도구

❶ 개발 절차 정리｜Superpowers
github.com/obra/superpowers

❷ 라이브러리 문서 검색｜Context7
github.com/upstash/context7

❸ 스킬·MCP 서버 제작, 웹앱 테스트와 브랜드 지침 적용｜Anthropic Skills
github.com/anthropics/skills

❹ 개발 세션 기록 관리｜Claude-Mem
github.com/thedotmack/claude-mem

❺ 디자인 시스템·색상·서체 선택｜UI/UX Pro Max
github.com/nextlevelbuilder/ui-ux-pro-max-skill

❻ 화면 구도와 미술 방향 결정｜Taste Skill
github.com/Leonxlnx/taste-skill

❼ 화면 전환 효과 제작｜Transitions
github.com/Jakubantalik/transitions.dev

❽ 마케팅 문구·검색 최적화·캠페인 기획｜Marketing Skills
github.com/coreyhaines31/marketingskills

❾ 소셜 미디어 게시물·릴스·썸네일 제작｜Social Media Skills
github.com/charlie947/social-media-skills

❿ 재무제표 작성과 계정 대사·감사 준비｜Finance
claude.com/marketplace/plugins/finance

⓫ 소규모 사업의 현금 흐름·급여·청구서 관리｜Small Business
claude.com/marketplace/plugins/small-business

⓬ 법무팀의 계약서·비밀유지계약 검토와 규정 준수｜Legal
claude.com/marketplace/plugins/legal
```

---

<a id="anthropic-seven"></a>

```
10｜프로젝트를 시작할 때 참고할 Anthropic 저장소 일곱 곳

❶ 훅·CLAUDE.md·작업 절차 예시｜Claude Code Playground
github.com/anthropics/claude-code-playground

❷ Word·PDF·발표 자료·Excel 작업｜Skills
github.com/anthropics/skills

❸ Telegram 등 외부 서비스 연동｜Claude Plugins Official
github.com/anthropics/claude-plugins-official

❹ 질문에 답하며 전용 에이전트 구성 및 일정 설정｜Launch Your Agent
github.com/anthropics/launch-your-agent

❺ 영업·마케팅·재무·법무용 플러그인｜Knowledge Work Plugins
github.com/anthropics/knowledge-work-plugins

❻ 고객 지원 봇과 재무 분석 예제｜Claude Quickstarts
github.com/anthropics/claude-quickstarts

❼ 프롬프트 작성 연습｜Prompt Engineering Interactive Tutorial
github.com/anthropics/prompt-eng-interactive-tutorial

에이전트를 배포하거나 일정을 실행하려면 연결할 서비스의 계정 요건과 사용료를 확인하세요.
```

---

<a id="test-files"></a>

```
11｜독일 법무용 플러그인（가상 사건으로 시험하기）

이웃 간 분쟁, 공동주택 관리, 독일연구재단 연구비 신청 등 업무별 자료를 찾아보세요.

정해진 모범 답안이 없는 가상 사건을 사용해 AI가 어떤
쟁점을 찾아내고 어떤 근거를 제시하는지 비교할 수 있습니다.

github.com/Klotzkette/claude-fuer-deutsches-recht
```

---

<a id="notion"></a>

```
12｜Notion（팀의 작업 방식을 스킬로 공유하기）

잘 마무리한 작업에서 진행 순서와 예시, 참고 자료, 결과 형식을 뽑아 스킬 페이지에 적으세요.

페이지를 팀과 공유하고 자동 사용을 켜면 에이전트가 작업에 맞는 스킬을 고릅니다.

데스크톱 앱에서 SKILL.md와 승인한 첨부 파일을 내려받아 Claude
Code, Codex, Cursor에서도 사용할 수 있습니다.

www.notion.com/help/create-and-manage-skills
```
