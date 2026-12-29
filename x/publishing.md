# 글쓰기와 콘텐츠 운영

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md) · 게시물 12편

글감 선정부터 채널별 발행까지의 작업 순서를 살펴본다. 중국어와 일본어, 튀르키예어 글에서 어색한 표현과 의미 변화를 찾는 사례도 다룬다.

- [글감 선정에서 발표 자료까지 이어지는 일곱 단계](#pipeline) · 중국어
- [중국어 콘텐츠 제작자가 추천한 열 가지와 먼저 써 볼 다섯 가지](#starter) · 중국어
- [한 제품을 깊게 이해하려면 과거와 경쟁사를 함께 본다](#khazix) · 중국어
- [문장을 고치기 전에 점검 보고서부터 받는 이유](#tone) · 중국어
- [X 단문과 장문, 위챗, 샤오훙수에 맞춰 다시 구성하기](#channels) · 중국어
- [블로그에서 직접 만든 스킬이 유용했던 순간](#blog) · 중국어
- [검색어를 고른 뒤 실제 방문 데이터로 다시 검토하기](#seo) · 중국어
- [열 단계에 등장한 도구는 아홉 개였다](#feedback) · 중국어
- [첫 줄에 할 일을 쓰고 설명은 다섯 단계 안에 끝내기](#short-answers) · 스페인어
- [상투적인 화면과 글을 다듬는 데 쓰는 스킬 열다섯 가지](#editing-list) · 영어
- [문법은 맞아도 영어 번역처럼 읽히는 튀르키예어 고치기](#turkish) · 튀르키예어
- [일본어를 읽기 쉽게 다듬으면서 의미가 바뀐 곳 찾기](#yomiyasu) · 일본어

---

<a id="pipeline"></a>

## 글감 선정에서 발표 자료까지 이어지는 일곱 단계

[@cnyzgkc · X 원문](https://x.com/cnyzgkc/status/2107498419099209806) · 2026-10-07 · TwStalker

중국어 원문 중 “从选题到排版”

글 하나를 쓸 때 내가 주로 쓰는 순서다. 각 단계에서 다음 도구에 무엇을 넘길지 정해 두면 원고가 불필요하게 바뀌는 일이 줄어든다.

1. [dbskill](https://github.com/dontbesilent2025/dbskill)로 누가 이 주제를 읽고 왜 클릭할지 묻는다. 답하기 어렵다면 소재 목록으로 돌려놓는다.
2. [Khazix Skills](https://github.com/KKKKhazix/khazix-skills)에서 긴 글의 첫머리를 여는 법과 중간에 다시 독자의 관심을 끄는 방식을 참고한다.
3. dbskill의 `dbs-ai-check`로 의심스러운 문장만 표시한 보고서를 받는다.
4. [Humanizer-zh](https://github.com/op7418/Humanizer-zh)에는 내가 바꾸기로 고른 문장만 넘긴다. 통째로 맡기면 자연스러운 연결까지 지워질 수 있다.
5. [Baoyu Skills](https://github.com/JimLiu/baoyu-skills)로 표지, 인포그래픽, 본문 삽화를 준비한다.
6. [gzh-design](https://github.com/isjiamu/gzh-design-skill)으로 Markdown의 장 번호와 코드 블록을 위챗 공식 계정 편집기에 붙일 수 있는 HTML로 바꾼다.
7. [Guizang PPT](https://github.com/op7418/guizang-ppt-skill)로 글의 요지를 골라 잡지풍이나 스위스 스타일의 웹 발표 자료로 다시 구성한다.

---

<a id="starter"></a>

## 중국어 콘텐츠 제작자가 추천한 열 가지와 먼저 써 볼 다섯 가지

[@369Serena · X 원문](https://x.com/369Serena/status/2061306852990931229) · 2026-06-01 · TwStalker

중국어 원문 중 “让 AI 按你的创作流程干活”

처음부터 전부 갖출 필요는 없다. 문장을 고치는 **Humanizer-zh**, 주제를 좁히는 **dbskill**, 자료를 엮는 **content-research-writer**로 글을 준비한다. 본문 삽화와 공유용 카드가 필요해지면 **Ian Xiaohei Illustrations**와 **Guizang Social Card**를 더한다.

| 단계 | 글쓴이가 뽑은 도구 | 작업의 차이 |
| --- | --- | --- |
| 기획과 집필 | [dbskill](https://github.com/dontbesilent2025/dbskill), [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/content-research-writer/SKILL.md), [Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 소재와 제목을 점검하고 근거·개요·초안을 만든 뒤 중국어의 군더더기를 다듬는다. |
| 자료 중심 장문 | [NotebookLM Skill](https://github.com/PleasePrompto/notebooklm-skill), [Khazix Skills](https://github.com/KKKKhazix/khazix-skills) | 보유한 자료를 활용하거나 한 주제를 긴 보고서로 풀어낸다. |
| 본문과 표지 | [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations), [Baoyu Skills](https://github.com/JimLiu/baoyu-skills) | 글 속 비유를 일러스트로 옮기거나 구조도와 표지를 만든다. |
| 재구성 | [Guizang Social Card](https://github.com/op7418/guizang-social-card-skill), [Guizang PPT](https://github.com/op7418/guizang-ppt-skill), [html-anything](https://github.com/nexu-io/openmotion) | 같은 원고에서 연속 카드와 발표 자료, 공유할 웹페이지를 만든다. |

> **편집자 확인**　NotebookLM Skill의 유지보수는 종료됐다. html-anything의 이전 주소는 현재 영상 제작 중심의 OpenMotion으로 연결된다. 위 표는 게시 당시의 설명이다.

---

<a id="khazix"></a>

## 한 제품을 깊게 이해하려면 과거와 경쟁사를 함께 본다

[@chenchengpro · X 원문](https://x.com/chenchengpro/status/2044063181610594722) · 2026-04-14 · TwStalker

중국어 원문 중 “横纵分析法”

[Khazix Skills](https://github.com/KKKKhazix/khazix-skills)의 `hv-analysis`는 대상을 두 방향에서 조사한다. 시간 순서로 볼 때는 언제 등장했고 어느 결정이 성장이나 변화를 불렀는지 추적한다. 같은 시점의 경쟁 대상을 나란히 놓을 때는 무엇이 다르고 사용자가 왜 하나를 고르는지 묻는다. 둘을 겹치면 지금의 강점이 몇 년 전의 사소해 보이던 결정에서 출발했다는 사실을 발견할 수 있다.

함께 들어 있는 `khazix-writer`도 흥미롭다. 직접 시험해 본 이야기, 제품 사용기, 현상 분석, 도구 소개, 방법론처럼 글의 종류마다 전개 방식을 달리한다. 초안을 쓴 뒤에는 명시된 규칙을 지켰는지, 문체가 일정한지, 내용이 충실한지, 소리 내어 읽어도 자연스러운지 차례로 살핀다.

---

<a id="tone"></a>

## 문장을 고치기 전에 점검 보고서부터 받는 이유

[@liyuuuing · X 원문](https://x.com/liyuuuing/status/2123391338234224926) · 2026-11-19 · TwStalker

중국어 원문 중 “先出一份检测报告”

[Lieflat Less AI Tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone)은 중국어 글에서 대조 구문이 지나치게 되풀이되는 부분, 길이가 너무 일정한 단락, 어색할 만큼 매끈한 연결 문장을 표시한다. 먼저 해당 문장과 이유를 보여 준 다음 사용자의 반응을 기다린다. 괜찮았던 문장까지 한꺼번에 바뀌는 일을 줄일 수 있다는 점이 마음에 들었다.

> **편집자 확인**　저장소가 설명하는 기준은 중국어 말뭉치에서 얻은 문체 특성이다. 표시 결과만으로 글의 작성 주체를 판정할 수 없다.

---

<a id="channels"></a>

## X 단문과 장문, 위챗, 샤오훙수에 맞춰 다시 구성하기

[@qihang_zeng6688 · X 원문](https://x.com/qihang_zeng6688/status/2082134534116581572) · 2026-07-29 · TwStalker

중국어 원문 중 “X、小红书、公众号、抖音”

X에서 짧게 답하거나 연재 일정을 잡을 때는 [x-skills](https://github.com/sergebulaev/x-skills)를, 긴 Markdown 원고에는 [X Article Publisher](https://github.com/wshuyi/x-article-publisher-skill)를 고른다. 기존 글의 구조와 문체를 정리해 다시 쓰려면 [X User Skill Creator](https://github.com/EwingYangs/x-user-skill-creator)가 있다.

긴 글을 준비할 때는 [content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/blob/master/content-research-writer/SKILL.md)와 [Khazix Skills](https://github.com/KKKKhazix/khazix-skills)로 자료를 엮는다. [NotebookLM Skill](https://github.com/PleasePrompto/notebooklm-skill)은 보유 자료에 대한 질문에, [dbskill](https://github.com/dontbesilent2025/dbskill)은 표현과 제목 점검에, [Humanizer-zh](https://github.com/op7418/Humanizer-zh)는 중국어 교정에 쓴다. 발행 채널에 맞게 [Guizang Social Card](https://github.com/op7418/guizang-social-card-skill)와 [Baoyu Skills](https://github.com/JimLiu/baoyu-skills)로 표지와 카드를 만든다.

> **편집자 확인**　원글 10번의 Baoyu 설명에는 Guizang 주소가 붙어 있어 이름에 맞는 저장소로 연결했다. X Article Publisher는 초안까지만 저장한다. NotebookLM Skill은 유지보수가 끝났다.

---

<a id="blog"></a>

## 블로그에서 직접 만든 스킬이 유용했던 순간

[@bozhou_ai · X 원문](https://x.com/bozhou_ai/status/2011309102279114802) · 2026-01-14 · TwStalker

중국어 원문 중 “从日常的一些工作流开始”

내 블로그에서는 [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)로 화면을 만들고 [seo-review](https://github.com/leonardomso/33-js-concepts/blob/master/.claude/skills/seo-review/SKILL.md)로 검색 노출을 점검한다. [content-creator](https://github.com/davila7/claude-code-templates/blob/main/cli-tool/components/skills/business-marketing/content-creator/SKILL.md)는 키워드로 글을 만드는 데, [Skill Prompt Generator](https://github.com/huangserva/skill-prompt-generator)는 이미지 지시문을 준비하는 데 쓴다. 여러 단계에 걸친 작업은 [Planning with Files](https://github.com/OthmanAdi/planning-with-files)로 추적한다.

내게 특히 유용했던 건 직접 만든 `ai-image-generator`였다. API로 그림을 만들고 WebP로 압축해 R2에 올리는 과정을 한 번에 묶었다. 자주 하는 일을 에이전트와 한 번 끝까지 해 본 다음 [skill-creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)로 그 과정을 정리하고 실행 결과를 보며 고쳐 나가길 권한다.

> **편집자 확인**　글쓴이 개인의 이미지 생성 스킬에는 공개 주소가 제시되지 않았다. seo-review는 JavaScript 개념 문서용으로 작성돼 대상 사이트에 맞게 기준을 조정할 필요가 있다.

---

<a id="seo"></a>

## 검색어를 고른 뒤 실제 방문 데이터로 다시 검토하기

[@yan_ai_labs · X 원문](https://x.com/yan_ai_labs/status/2090785456774689270) · 2026-08-21 · TwStalker

중국어 원문 중 “从选词 → 建站”

[Yan Skills](https://github.com/yan-labs/yan-skills)에서 `rankup`은 한 단어의 검색량과 경쟁 난도를 살핀 뒤 좀 더 구체적인 검색어를 찾는다. 검색 결과 상단에는 어떤 사이트가 있고 무엇을 제공하는지 비교한 다음 새 페이지를 기획한다.

사이트를 열고 나면 Search Console 등의 데이터로 어떤 검색어가 유입을 만들었는지 확인하고 다음 수정 계획을 프로젝트에 남긴다. `backlink`는 다른 사이트의 유입 경로와 외부 링크를 살피는 데 쓴다. 오래된 추천 목록은 직접 들어가 보면 주소가 사라졌거나 전혀 다른 페이지가 된 경우도 있었다.

> **편집자 확인**　분석과 실제 배포·외부 게시를 구분해서 쓴다. 원글에 등장하는 외부 분석 서비스는 본인이 접근 권한을 가진 데이터 범위에서만 활용한다.

---

<a id="feedback"></a>

## 열 단계에 등장한 도구는 아홉 개였다

[@iluciddreaming · X 원문](https://x.com/iluciddreaming/status/2077030863062323505) · 2026-07-14 · TwStalker

중국어 원문 중 “从选题到复盘”

처음엔 [Agent Reach](https://github.com/Panniantong/Agent-Reach)로 소재를 찾고 [Horizon](https://github.com/Thysrael/Horizon)으로 그날의 흐름을 읽는다. MediaCrawler로 게시물과 반응을 살핀 뒤 [Huashu Design](https://github.com/alchaincyf/huashu-design)으로 웹페이지나 발표 자료를 만들고, [Auto-Redbook-Skills](https://github.com/comeonzhj/Auto-Redbook-Skills)와 [Generative Media Skills](https://github.com/SamurAIGPT/Generative-Media-Skills)로 문구와 미디어를 준비한다.

[Nuwa Skill](https://github.com/alchaincyf/nuwa-skill)로 채널의 문체를 정리하고 [Guizang Social Card](https://github.com/op7418/guizang-social-card-skill)로 표지를 만든다. [social-auto-upload](https://github.com/dreammis/social-auto-upload)로 발행한 뒤 다시 MediaCrawler로 독자의 반응을 확인하는 구성이다.

> **편집자 확인**　원문은 세 번째와 열 번째에 같은 도구를 적었다. [MediaCrawler 원 저장소](https://github.com/NanmiCoder/MediaCrawler)는 유지보수와 배포를 종료하고 코드를 삭제했다. 나머지 링크는 원문에 적힌 프로젝트명과 용도를 바탕으로 대조한 참고 경로다.

---

<a id="short-answers"></a>

## 첫 줄에 할 일을 쓰고 설명은 다섯 단계 안에 끝내기

[@midudev · X 원문](https://x.com/midudev/status/2098427672439222506) · 2026-09-12 · TwStalker

스페인어 원문 중 “Primera línea = la acción”

[I Have ADHD](https://github.com/ayghri/i-have-adhd)는 에이전트의 설명 방식에 세 가지 규칙을 적용한다. 첫 줄에 곧바로 할 일을 쓴다. 절차에는 번호를 붙이고 다섯 단계 안에 정리한다. 서론과 의미 없이 분량을 늘리는 말을 덜어 낸다. Claude Code, Cursor, Codex, OpenCode 등에서 쓸 수 있다.

---

<a id="editing-list"></a>

## 상투적인 화면과 글을 다듬는 데 쓰는 스킬 열다섯 가지

[@RoundtableSpace · X 원문](https://x.com/RoundtableSpace/status/2093318933151658245) · 2026-08-28 · TwStalker

영어 원문 중 “15 FREE SKILLS THAT KILL AI SLOP”

원글은 AI가 만든 결과물에서 흔한 표현을 줄이는 데 쓸 도구 열다섯 가지를 모았다.

| 용도 | 소개된 도구 |
| --- | --- |
| 디자인 기준과 화면 검토 | [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [Awesome Design MD](https://github.com/VoltAgent/awesome-design-md), [Taste Skill](https://github.com/Leonxlnx/taste-skill), [Impeccable](https://github.com/pbakaus/impeccable), [DESIGN.md](https://github.com/google-labs-code/stitch-skills), [Hallmark](https://github.com/Nutlope/hallmark) |
| 코드 구조 설명과 시각화 | [Understand Anything](https://github.com/KnowifyLab/Understand-Anything), [Frontend Slides](https://github.com/zarazhangrui/frontend-slides), [Diagram Design](https://github.com/cathrynlavery/diagram-design), [Archify](https://github.com/tt-a1i/archify) |
| 문장 교정과 답변 순서, 말투 | [Humanizer](https://github.com/blader/humanizer), [I Have ADHD](https://github.com/ayghri/i-have-adhd), [Stop Slop](https://github.com/hardikpandya/stop-slop), [Answer First](https://github.com/charlie947/answer-first), [Voiceprint](https://github.com/charlie947/voiceprint) |

> **편집자 확인**　원글에는 이름과 배포 링크가 열거돼 있다. 용도에 따라 세 묶음으로 나누고 원본 저장소를 연결했다. Understand Anything은 기존 Egonex-AI 경로에서 이동했다.

---

<a id="turkish"></a>

## 문법은 맞아도 영어 번역처럼 읽히는 튀르키예어 고치기

[@oguzhankayancom · X 원문](https://x.com/oguzhankayancom/status/2098747525859610749) · 2026-09-12 · TwStalker

튀르키예어 원문 중 “İngilizceden çevrilmiş gibi kokuyor”

언어 모델이 쓴 튀르키예어는 문법에 맞더라도 영어식 문장 구조와 어색한 동사 선택 때문에 번역투가 남는다. 소프트웨어 서비스의 안내 문구와 과장된 마케팅 문장에서 자주 보이는 문제다.

이런 표현을 튀르키예어 어법에 맞게 고치려고 [Turkish Native](https://github.com/oguzhankayan/turkish-native)를 만들었다. 공개할 때 표현 유형 48가지와 평가 사례 72개, 실제 사용 예시를 함께 담았다.

---

<a id="yomiyasu"></a>

## 일본어를 읽기 쉽게 다듬으면서 의미가 바뀐 곳 찾기

[@oga_aiichiro · X 원문](https://x.com/oga_aiichiro/status/2112295222403121325) · 2026-10-20 · TwStalker

일본어 원문 중 “読みやすく直したときに起こる意味のずれ”

AI가 쓴 일본어를 교정하는 [yomiyasu](https://github.com/nanaism/yomiyasu) 2.1.0을 공개했다. 읽기 편하게 고치는 과정에서 원래 뜻이 달라지는 부분을 이전보다 더 많이 찾도록 개선했다. 평소 쓰던 문장으로 시험해 보길 권한다.

> **편집자 확인**　저장소는 기술 문서, 사양서, PR 설명 등을 예로 든다. 부자연스러운 비유와 주어·서술어 관계 등을 살피고 수정 전후의 차이를 검토하는 절차가 있다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 이 초안에서 근거 없는 주장, 같은 형태로 반복되는 문장, 뜻이 모호한 표현을 각각 표시해 줘. 원문을 남기고 수정 제안을 옆에 적어 줘. 내가 고른 문장만 나중에 고칠 수 있도록 번호를 붙여 줘.

[전체 목차](../README.md) · [저장소별 색인](README.md) · [언어별 색인](languages.md)
