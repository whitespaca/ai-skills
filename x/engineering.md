# 개발과 코드 검토

[전체 목차](../README.md) · [저장소별 색인](README.md) · 게시물 6편

설계 질문을 명세와 이슈로 바꾸고 구현 결과를 확인하는 과정에 쓰는 스킬과 검토 방법을 모았다.

- [설계 질문부터 코드 리뷰까지 이어지는 다섯 단계](#tickets)
- [테스트 네 개가 모두 통과해도 결함이 남는 이유](#tests)
- [최근 두 달 동안 자주 쓴 개발 질문 열 가지](#questions)
- [에이전트가 계속 내리는 작은 결정들을 분리하기](#jev)
- [지난 대화에서 고친 버그를 다시 찾는 방법](#memory)
- [모델이 예전 Gemini API 예제를 계속 쓸 때](#gemini)

---

<a id="tickets"></a>

## 설계 질문부터 코드 리뷰까지 이어지는 다섯 단계

[@yibie · X 원문](https://x.com/yibie/status/2075224692345254356) · 2026-07-09 · TwStalker

중국어 원문 중 “核心五步流”

Matt Pocock이 빈 디렉터리에서 시작해 [자신의 스킬 모음](https://github.com/mattpocock/skills)을 쓰는 과정을 시연했다. 먼저 명세와 이슈를 어디에 둘지 정한다. 팀이 쓰는 Jira나 Linear에 맞춰도 되고 로컬 Markdown으로 시작해도 된다.

| 순서 | 스킬 | 다음 단계로 넘기는 것 |
| --- | --- | --- |
| 1 | [grill-with-docs](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md) | 설계 문서를 읽으며 애매한 부분을 질문하고 합의한 내용 |
| 2 | [to-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md) | 질문과 답을 정리한 명세 |
| 3 | [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) | 독립적으로 처리할 수 있게 쪼갠 작업 |
| 4 | [implement](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md) | 작업 단위로 구현한 코드 |
| 5 | [code-review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md) | 구현을 다시 읽고 발견한 문제와 개선점 |

팀의 공통 규칙은 프로젝트 범위에서 관리하고, 혼자 쓰는 스킬은 개인 환경에 두는 식으로 설치 범위도 나눴다.

---

<a id="tests"></a>

## 테스트 네 개가 모두 통과해도 결함이 남는 이유

[@GitHub_Daily · X 원문](https://x.com/GitHub_Daily/status/2134861436077986039) · 2026-12-21 · X指数榜

중국어 원문 중 “四项测试却全过了”

에이전트 덕분에 구현 시간을 줄였는데 빠뜨린 조건을 찾아 고치는 데 시간을 다시 쓰는 일이 많다. [Prompt Engineering and Agentic Software Development](https://github.com/O2eg/prompt-and-agent-engineering)는 기능 하나를 요구사항 정의부터 작은 단위의 구현, 독립 검토, 인수 확인까지 따라간다.

특히 Python 실습에는 결함이 있는 코드가 테스트 네 개를 모두 통과하는 상황이 나온다. 별도로 기록한 관찰 결과와 대조해 테스트가 놓친 부분을 찾아본다. 책의 방식을 [16개 스킬](https://github.com/O2eg/prompt-and-agent-engineering/blob/main/skills/README.md)로도 써 볼 수 있다.

> **편집자 확인**　[한국어판 교재](https://o2eg.github.io/prompt-and-agent-engineering/ko/book.html)도 공개돼 있다.

---

<a id="questions"></a>

## 최근 두 달 동안 자주 쓴 개발 질문 열 가지

[@Khazix0918 · X 원문](https://x.com/Khazix0918/status/2122268349707219333) · 2026-11-16 · TwStalker

중국어 원문 중 “不要默认我提出的问题定义就是正确的”

요청에 담긴 전제를 확인하는 일부터 작업이 끝난 뒤 같은 문제가 재발하는 이유를 찾는 일까지, 자주 쓰던 질문을 묶어 봤다.

1. 관찰한 현상을 일으킨 가장 근본적인 원인은 무엇인가?
2. 아직 정해지지 않은 선호를 먼저 물어본 뒤 세 가지 안을 제시할 수 있는가?
3. 지금 설명한 문제가 실제 목표를 제대로 담고 있는가? 증상과 원인, 수단과 목적을 구분해 보라.
4. 이 변경이 다른 모듈, 사용자 행동, 장기 유지비에 어떤 연쇄 효과를 미칠까?
5. 다른 분야에서는 비슷한 문제를 어떻게 풀었는가?
6. 가장 유력한 안이 틀렸다고 가정하면 어떤 반례나 경계 조건이 드러나는가?
7. 커밋과 PR을 따라가면 지금도 필요한 설계와 사라진 요구사항의 흔적을 구별할 수 있는가?
8. 내일 새 개발자가 맡는다면 어느 이름이나 추상화, 책임 구분 때문에 오래 헤맬까?
9. 최근 PR 중 유독 오래 걸린 건 무엇이며 어느 단계에서 지연됐는가?
10. 버그와 재작업, 롤백에 공통된 원인이 있다면 어떤 규칙이나 자동화, 스킬로 재발을 막을 수 있을까?

> **편집자 확인**　이 글은 재사용할 질문 모음이다. 마지막 질문의 결과를 스킬로 정리하려면 [스킬 제작 사례](tools.md#qiaomu)를 참고할 수 있다.

---

<a id="jev"></a>

## 에이전트가 계속 내리는 작은 결정들을 분리하기

[@zhouluobo · X 원문](https://x.com/zhouluobo/status/2101923724098163103) · 2026-09-21 · Thread Reader

중국어 원문 중 “给 Agent 加一个快速判断层”

큰 모델이 목표와 계획을 세우고, Jev가 후보 중 하나를 고르거나 다음 단계를 진행할지 판단한다. 프로그램은 실행과 검증, 기록을 맡는다. 이런 역할 분담이 가능한 사례를 모았다.

| 판단할 일 | 원글의 사례 |
| --- | --- |
| 어떤 모델과 도구를 쓸까? | [Hermes Jev Skills](https://github.com/kerpopule/hermes-jev-skills)는 요청에 맞는 모델과 스킬, 남겨 둘 기억을 고른다. |
| 어떤 기록을 남길까? | [fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)은 도구 호출 기록을 골라 남긴다. 파일 경로나 오류 메시지를 원문 그대로 보존하는 데 의미가 있다. |
| 정말 끝났나? | [Reticle](https://github.com/reticlehq/reticle)은 실행 중인 앱을 확인하고 성공, 실패, 판단 불가를 구분한다. |
| 어느 코드를 깊이 읽을까? | [Jev Review](https://github.com/devagrawal09/jev-review)는 변경 사항에서 검토할 부분과 근거를 골라 후속 검토에 넘긴다. |
| 작은 판단을 로컬에서 처리할까? | [Kev](https://github.com/jaredpalmer/kev)와 [NanoJev](https://github.com/TianyuCodings/NanoJev)는 선택·점수화 같은 작업을 작은 모델로 실험한다. |
| 다음 동작은 무엇인가? | [mobile-jev](https://github.com/droidrun/mobilerun-agents)는 Android 화면에서, [Minecraft Agent](https://github.com/rmalde/minecraft-agent)는 게임 상태에서 할 수 있는 동작을 고른다. |
| 문서를 어디로 보낼까? | [tax-doc-classifier](https://github.com/kyotofin/tax-doc-classifier)는 PDF 각 쪽의 양식 종류와 분류 확신도를 구분한다. |
| 판단을 어디까지 맡길까? | [QuantDinger](https://github.com/OpenByteInc/QuantDinger)의 시장 상태 분류를 들며, 글쓴이는 연구와 모의 실험 범위에서 살피라고 권했다. |

> **편집자 확인**　첫 항목은 스킬 묶음이고 나머지는 플러그인, 모델, 응용 프로젝트도 포함한다. mobile-jev의 저장소 이름은 mobilerun-agents로 바뀌었다.

---

<a id="memory"></a>

## 지난 대화에서 고친 버그를 다시 찾는 방법

[@shao__meng · X 원문](https://x.com/shao__meng/status/2009995883321159882) · 2026-01-10 · TwStalker

중국어 원문 중 “跨会话的连续记忆”

[Claude-Mem](https://github.com/thedotmack/claude-mem)은 Claude Code 세션 중 도구를 쓴 내역과 코드 변경을 기록해 요약하는 플러그인이다. 다음 대화가 시작되면 관련 기록을 불러온다.

지난번 인증 오류를 어떻게 고쳤는지 궁금하다면 먼저 검색 목록에서 후보를 좁힌다. 이어서 그 무렵의 작업을 시간순으로 보고 마지막에 필요한 기록만 자세히 읽는다. 이렇게 하면 긴 대화 전체를 다시 붙여 넣을 필요가 줄어든다.

> **편집자 확인**　작업 기록을 저장하는 도구다. 팀 프로젝트에 연결하기 전에는 저장 범위와 민감한 파일의 제외 설정을 확인한다.

---

<a id="gemini"></a>

## 모델이 예전 Gemini API 예제를 계속 쓸 때

[@foxbaby666 · X 원문](https://x.com/foxbaby666/status/2133811215940108780) · 2026-12-18 · X指数榜

중국어 원문 중 “编模型名、编参数”

코딩 에이전트가 없는 모델 이름을 쓰거나 예전 매개변수를 넣으면 코드는 실행할 때 막힌다. [Gemini API Skills](https://github.com/google-gemini/gemini-skills)는 작업에 맞는 API 사용법을 그때그때 참고하게 한다. 일반 텍스트와 미디어 처리, 검색 결과를 넣어 답하는 RAG, 실시간 음성·영상처럼 필요한 예제가 서로 다른 작업을 구분한다.

> **편집자 확인**　기존 `vertex-ai-api-dev`는 [Google의 gemini-api 스킬](https://github.com/google/skills/blob/main/skills/cloud/gemini-api/SKILL.md)로 이동했다. 원문에서 소개한 나머지 스킬은 각 저장소의 지원 목록을 확인하면 된다.

---

## 직접 써 볼 요청 예시

아래는 이 문서를 위해 작성한 예시다.

> 최근 수정한 버그 하나를 고르고, 수정 전 코드에서도 지금 테스트가 통과하는지 확인해 줘. 원본 브랜치는 그대로 두고 별도 작업 공간에서 재현한 뒤, 실패해야 하는 조건과 실제 관찰값을 함께 적어 줘.

[전체 목차](../README.md) · [저장소별 색인](README.md)
