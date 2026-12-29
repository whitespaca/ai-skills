# 개발과 코드 검토

<a id="tickets"></a>

```
01｜Matt Pocock의 개발 스킬 다섯 단계

명세와 이슈를 보관할 곳부터 정하세요.
팀에서는 Jira나 Linear를 쓰거나 로컬 Markdown 파일로 시작할 수 있습니다.

github.com/mattpocock/skills

❶ 문서를 읽고 설계에서 모호한 부분 질문｜grill-with-docs
github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md

❷ 합의한 답을 명세로 정리｜to-spec
github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md

❸ 명세를 독립적으로 처리할 이슈로 분할｜to-tickets
github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md

❹ 이슈 단위로 코드 구현｜implement
github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md

❺ 변경 사항을 다시 읽고 문제점 검토｜code-review
github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md
```

---

<a id="tests"></a>

```
02｜테스트 네 개를 통과한 버그 찾아내기

요구사항 정의부터 구현, 독립 검토, 인수 확인까지 따라가는 개발 교재입니다.

Python 실습에서는 결함이 있는 코드가 테스트 네 개를 모두 통과합니다.
따로 기록한 실제 동작과 테스트의 예상값을 대조해 빠진 조건을 찾으세요.

❶ 개발 교재｜Prompt Engineering and Agentic Software Development
github.com/O2eg/prompt-and-agent-engineering

❷ 실습 절차를 프로젝트에 적용하기｜개발 스킬 16개
github.com/O2eg/prompt-and-agent-engineering/blob/main/skills/README.md

❸ Python 실습 따라 하기｜한국어판 교재
o2eg.github.io/prompt-and-agent-engineering/ko/book.html
```

prompt
```
최근 수정한 버그 하나를 고르고, 수정 전 코드에서도 지금 테스트가 통과하는지 확인해 줘.

원본 브랜치는 그대로 두고 별도 작업 공간에서 재현한
뒤, 실패해야 하는 조건과 실제 관찰값을 함께 적어 줘.
```

---

<a id="questions"></a>

```
03｜개발 전후에 던질 질문 열 가지

❶ 관찰한 현상을 일으킨 가장 근본적인 원인은 무엇인가?

❷ 아직 정하지 않은 선호를 묻고 세 가지 대안을 제시할 수 있는가?

❸ 지금 해결하려는 문제가 실제 목표를 담고 있는가? 증상과 원인, 수단과 목적을 구분해 보자.

❹ 다른 모듈과 사용자 행동, 장기 유지 비용에는 어떤 영향이 있을까?

❺ 다른 분야에서 비슷한 문제를 어떻게 풀었는가?

❻ 가장 유력한 안이 틀렸다면 어떤 반례나 경계 조건이 있을까?

❼ 커밋과 PR을 따라가면 지금도 필요한 설계와 사라진 요구사항의 흔적을 구별할 수 있는가?

❽ 새 개발자가 가장 오래 헤맬 이름이나 추상화, 책임 구분은 무엇인가?

❾ 최근 오래 걸린 PR은 어느 단계에서 지연됐는가?

❿ 버그와 재작업, 롤백의 공통 원인을 어떤 규칙이나 자동화로 줄일 수 있을까?

반복 작업을 스킬로 만드는 방법

github.com/whitespaca/ai-skills/blob/main/x/tools.md#qiaomu
```

---

<a id="jev"></a>

```
04｜Jev로 에이전트의 작은 판단 분리하기

큰 모델이 목표와 계획을 세우고, 작은 모델이 다음 동작을
고르고, 프로그램이 실행과 검증을 맡는 사례입니다.

❶ 모델·스킬·저장할 기억 고르기｜Hermes Jev Skills
github.com/kerpopule/hermes-jev-skills

❷ 파일 경로와 오류 메시지를 보존하며 도구 기록 압축｜fast-jev-compaction
github.com/tamaratran/fast-jev-compaction

❸ 실행 중인 앱에서 성공·실패·판단 불가 구분｜Reticle
github.com/reticlehq/reticle

❹ 변경분에서 검토할 코드와 근거 선별｜Jev Review
github.com/devagrawal09/jev-review

❺ 로컬 모델로 후보 선택｜Kev
github.com/jaredpalmer/kev

❻ 작은 모델로 후보 점수 계산｜NanoJev
github.com/TianyuCodings/NanoJev

❼ Android 화면에서 다음 동작 선택｜mobile-jev（현재 mobilerun-agents）
github.com/droidrun/mobilerun-agents

❽ 게임 상태에서 가능한 행동 고르기｜Minecraft Agent
github.com/rmalde/minecraft-agent

❾ PDF 각 쪽의 양식 종류와 분류 확신도 표시｜tax-doc-classifier
github.com/kyotofin/tax-doc-classifier

❿ 시장 상태 분류 실험（연구·모의 실험용）｜QuantDinger
github.com/OpenByteInc/QuantDinger
```

---

<a id="memory"></a>

```
05｜Claude-Mem（지난 대화에서 해결한 버그 찾기）

Claude Code의 도구 사용 내역과 코드 변경을 기록해 다음 세션에서 참고할 수 있게 합니다.

인증 오류를 다시 만났다면 키워드로 후보를 좁히고, 당시
작업을 시간순으로 살핀 뒤 필요한 기록만 열어 보세요.

팀에서 사용할 때는 저장 범위와 민감한 파일의 제외 설정을 먼저 확인하세요.

github.com/thedotmack/claude-mem
```

---

<a id="gemini"></a>

```
06｜Gemini API 예제와 현재 모델 맞추기

❶ 작업별 API 예제｜Gemini API Skills

텍스트·미디어 처리, 검색 결과를 활용하는 RAG, 실시간
음성·영상에 맞춰 모델 이름과 매개변수를 확인하세요.

github.com/google-gemini/gemini-skills

❷ vertex-ai-api-dev의 새 경로｜Google gemini-api
github.com/google/skills/blob/main/skills/cloud/gemini-api/SKILL.md
```

---

<a id="dev-ten"></a>

```
07｜개발할 때 자주 쓰는 스킬 열 가지

❶ 설계 대안과 장단점 비교｜Brainstorming
github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md

❷ 화면의 시각적 완성도와 사용성 개선｜Frontend Design
github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md

❸ 레이아웃과 정보 위계, 컴포넌트 설계｜Interface Design
github.com/dammyjay93/interface-design

❹ React 코드의 구현 패턴 검토｜React Best Practices
github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/SKILL.md

❺ 일관된 API 설계｜API Design Principles
github.com/wshobson/agents/blob/main/plugins/backend-development/skills/api-design-principles/SKILL.md

❻ PostgreSQL 테이블 구조와 쿼리 검토｜PostgreSQL
github.com/wshobson/agents/blob/main/plugins/database-design/skills/postgresql-table-design/SKILL.md

❼ 오류 처리 방식 정하기｜Error Handling Patterns
github.com/wshobson/agents/blob/main/plugins/developer-essentials/skills/error-handling-patterns/SKILL.md

❽ 가설을 세우고 단계별로 버그 원인 검증｜Systematic Debugging
github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md

❾ 복잡한 모델 요청을 단계별로 구성｜Prompt Engineering Patterns
github.com/wshobson/agents/blob/main/plugins/llm-application-dev/skills/prompt-engineering-patterns/SKILL.md

❿ 커밋에서 변경 내역 작성｜Changelog Generator
github.com/ComposioHQ/awesome-claude-skills/blob/master/changelog-generator/SKILL.md
```

---

<a id="ecc"></a>

```
08｜ECC（수정 전에 실패하는 테스트 만들기）

구현 계획을 검토한 다음 버그를 재현하는 테스트를 먼저 작성하세요.
수정한 코드는 작성 기록이 없는 새 세션에서 검토하세요.

작은 저장소에서 계획 담당 에이전트와 주 언어의 규칙부터 적용하세요.
이후 빌드 복구, 설계 검토, 종단 간 테스트, 문서 작업 중 필요한 기능을 추가하세요.

github.com/affaan-m/ecc
```

---

<a id="addy"></a>

```
09｜Agent Skills（명세부터 배포까지）

명세 작성 → 계획 수립 → 구현 → 테스트 → 코드 검토 → 배포

Addy Osmani가 정리한 개발 절차에서 테스트 주도 개발, 보안 검토, 웹 성능 개선
등 필요한 작업을 골라 Claude Code, Cursor, Codex에 적용하세요.

github.com/addyosmani/agent-skills
```

---

<a id="gstack"></a>

```
10｜gstack（자주 막히는 개발 단계 개선하기）

기획 검토 → 설계 → 구현 → 코드 리뷰 → 브라우저 테스트 → 배포 → 결과 확인

제품 기획과 아키텍처, 브라우저 품질 검토, 배포 후 모니터링 중 가장 자주 막히는 단계부터 고르세요.
기존 프로젝트 규칙이나 MCP 도구와 겹치는지 살피고 한 가지씩 적용해 결과를 비교하세요.

github.com/garrytan/gstack
```

---

<a id="pocock-update"></a>

```
11｜Matt Pocock의 질문·시제품·문서 작성 스킬

1.2 버전에서 추가되거나 바뀐 스킬입니다.
Codex용 설정은 agents/openai.yaml에 있습니다.

github.com/mattpocock/skills

❶ 관련 설계 질문을 묶어서 여러 차례 묻기｜grilling
github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md

❷ 바로 답하지 못한 질문을 동료와 논의할 문서로 정리｜to-questionnaire
github.com/mattpocock/skills/blob/main/skills/productivity/to-questionnaire/SKILL.md

❸ 동작을 시험하고 공유할 HTML 시제품 만들기｜prototype
github.com/mattpocock/skills/blob/main/skills/engineering/prototype/SKILL.md

❹ 인프라 설정을 안내하는 터미널 화면 제작｜wizard
github.com/mattpocock/skills/blob/main/skills/engineering/wizard/SKILL.md

❺ AGENTS.md·시스템 프롬프트·스킬 지침 작성｜writing-for-agents（이전 writing-great-skills）
github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md

❻ 모델의 설명을 팀에서 쓰는 용어로 쉽게 풀어 쓰기｜wait-what
github.com/mattpocock/skills/blob/main/skills/productivity/wait-what/SKILL.md
```

---

<a id="merge-risk"></a>

```
12｜merge-risk（병합 전에 확인할 다섯 가지）

❶ 목적｜변경 내용이 PR 설명이나 이슈의 요구사항과 맞는가?

❷ 영향｜다른 기능이나 주의가 필요한 코드까지 바뀌었는가?

❸ 증거｜테스트 결과와 함께 화면 녹화나 수정 전후 스크린샷이 있는가?

❹ 복구｜배포 후 문제가 생기면 바로 되돌릴 수 있는가?

❺ 관찰｜실패했을 때 오류 기록이 남는가?

근거가 부족한 항목을 기준으로 직접 검토할 코드와 추가 테스트를 정하세요.

github.com/warpdotdev/common-skills/blob/main/.agents/skills/merge-risk/SKILL.md
```

---

<a id="one-at-a-time"></a>

```
13｜Matt Pocock의 스킬 모음（한 가지씩 도입하기）

요구사항이 자주 바뀐다면 설계 질문과 업무 용어부터 정리하세요.
버그가 반복되면 테스트 주도 개발과 원인 진단을, 검토가 늦어지면 변경분 리뷰를 먼저 시험하세요.

한 가지를 적용한 뒤 빠뜨린 요구사항이나 재작업이 실제로 줄었는지 확인하고 다음 스킬을 추가하세요.

github.com/mattpocock/skills
```
