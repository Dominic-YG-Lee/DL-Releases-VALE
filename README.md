# VALE

[English](#english) · [한국어](#한국어)

Website: https://dl-vale-virgo.pages.dev/vale
Video: [On the Philosophy of VALE](https://youtu.be/w4Ax7MOnz3g) (English) · [베일의 철학에 관하여](https://youtu.be/vKPaUGlX79c) (한국어)

---

## English

VALE is a local desktop app — it runs on your own computer, not on a
server — for using AI models such as Claude and ChatGPT — chatting, writing,
coding, handing off longer tasks — with one long-term memory of the user
that is kept on the user's own computer. The model that answers can change;
the memory stays the same.

### Why memory works differently here
- In most AI chat apps, memory is a short list of notes or summaries kept
  inside one service. Long conversations get compressed or cut off, details
  are lost, and switching to another model means starting from zero.
- VALE keeps every conversation word for word and never replaces it with a
  summary. Before each answer it searches all past conversations and attaches
  only the parts relevant to the current message. The model can also dig
  further on its own — by topic, by ongoing story, by person or project, by
  date — and open the original text.
- What this changes in practice:
  - No re-explaining. Background from weeks or months ago comes back when it
    matters, without the user pasting it in.
  - Exact details survive: what was said, what was decided, and why.
    Corrections are kept as new memories linked to the old ones, so the
    history of a decision stays visible.
  - One memory across models. Claude and ChatGPT read the same memory, so
    the user can pick the model that suits a task without losing context.
  - The memory belongs to the user: it is a local file that can be backed up
    and moved, independent of any AI company.

### How memory is organised
- Memories are grouped automatically into a "universe": topics form
  nebulae, galaxies and clusters; ongoing stories become arcs; people,
  projects and things become entities, each with a running description.
- Life Galaxy shows the whole memory as a 3D map, with a time dial to watch
  how it grew.
- Separate universes keep separate memories (e.g. work, study, a persona).
- Black-hole mode: a conversation that can still use existing memory but
  leaves nothing behind, and is invisible from outside.

### Meetings: several AI models debating one question
- Pick which connected models join, and optionally give each a role
  (e.g. product planner, engineering lead, security reviewer).
- The models take turns over several rounds, read each other's arguments,
  and agree, disagree or refine. The user can step in to change direction
  or roles midway, add rounds, or stop.
- At the end a summary is produced and the full transcript is kept. VALE
  can read past meetings later and continue the work in a normal chat.
- Useful for getting a second opinion, comparing how different models
  reason, or stress-testing a plan before committing to it.

### Working with it
- Chat modes: general, thinking, and development (reads and edits files
  and runs commands in a chosen project folder). Web search and page reading.
- Several chat rooms can run at the same time on different models, all
  sharing one memory.
- Agents: long tasks are handed to a separate worker that reports back when
  done. Auto-continue lets a task carry on by itself over many turns.
- Library and room files: reference documents (PDF, Word, HWP, PowerPoint,
  Excel, text) kept in original form and searchable by the AI.
- Built-in browser that the AI can see and operate while the user watches.
- Ami: a small built-in assistant that acts instantly without calling a
  model — computer control (apps, windows, files, screenshots, timers), Mac
  apps (Calendar, Reminders, Notes, Contacts, Music, mail drafts), browser
  tabs and VALE itself. It wakes VALE when agents or timers finish.
- A floating orb for voice conversation.

### Runs locally
- VALE is installed and runs on the user's own computer. There is no VALE
  server and no account to create.
- Memory, files, settings and backups are ordinary local files. They can be
  backed up, moved to another computer, or deleted by the user.
- Nothing is collected. The only thing sent out is the text needed for each
  answer, which goes to the AI model the user chose.
- A phone or laptop can reach the same VALE over a private network
  (Tailscale), without going through any outside server.

### Requirements (current)
- macOS 13+ on Apple Silicon. Windows version in development.
- Runs on an AI subscription the user already has — currently Claude or
  ChatGPT plans that include Claude Code or Codex. More models, including
  image and video models, will be connected over time.

### Why it exists and why it's free
- Built first for my own use, after AI kept forgetting me and I kept moving
  between models. It became useful enough that I wanted to share it.
- The retrieval method was presented at ISAAC 2026; an extended version is
  accepted for publication in IJASC.

### How to install

**Download just one file: `VALE-<version>-mac-arm64.dmg`.**

1. Get that `.dmg` from the [latest release](https://github.com/Dominic-YG-Lee/DL-Releases-VALE/releases/latest)
2. Open it and drag **VALE** into **Applications**

That's all. The other files in a release are **used by the app's own updater**,
not by you. "Source code" is added automatically by GitHub, and this repository
contains nothing but installers — **the source code is not public.**

---

## 한국어

VALE는 서버가 아니라 내 컴퓨터에서 돌아가는 로컬 데스크톱 앱이다. Claude, ChatGPT
같은 AI 모델로 대화하고, 글을 쓰고, 코딩하고, 긴 일을 맡긴다. 사용자에 대한 하나의
장기 기억이 사용자 컴퓨터에 쌓인다. 답하는 모델은 바뀔 수 있어도 기억은 그대로다.

### 기억이 다르게 동작하는 이유
- 대부분의 AI 채팅 앱에서 기억은 한 서비스 안에 둔 짧은 메모나 요약 목록이다. 긴
  대화는 압축되거나 잘리고, 세부는 사라지며, 다른 모델로 옮기면 처음부터 다시 시작한다.
- VALE는 모든 대화를 원문 그대로 남기고 요약으로 바꾸지 않는다. 답하기 전에 지난 대화
  전체를 찾아, 지금 말과 관련된 부분만 붙인다. 모델이 스스로 더 찾아볼 수도 있다 —
  주제별, 이어지는 이야기별, 사람·프로젝트별, 날짜별로 찾고 원문을 연다.
- 그래서 달라지는 것:
  - 다시 설명할 필요가 없다. 몇 주, 몇 달 전 배경도 필요할 때 돌아온다. 사용자가
    붙여 넣지 않아도 된다.
  - 정확한 세부가 남는다. 무엇을 말했고, 무엇을 정했고, 왜 그랬는지. 고친 내용은
    옛 기억에 이어진 새 기억으로 남아, 결정이 바뀐 과정이 보인다.
  - 모델이 달라도 기억은 하나다. Claude와 ChatGPT가 같은 기억을 읽으니, 맥락을
    잃지 않고 일에 맞는 모델을 고를 수 있다.
  - 기억은 사용자의 것이다. 백업하고 옮길 수 있는 로컬 파일이고, 어느 AI 회사에도
    묶이지 않는다.

### 기억이 정리되는 방식
- 기억은 저절로 «우주»로 묶인다. 주제는 성운·은하·은하단이 되고, 이어지는 이야기는
  아크가, 사람·프로젝트·사물은 엔티티가 된다. 엔티티마다 이어 쓰는 소개가 붙는다.
- 라이프갤럭시는 기억 전체를 3D 지도로 보여 준다. 시간 다이얼로 자라 온 모습을 본다.
- 우주를 나누면 기억도 따로 쌓인다(예: 일, 공부, 페르소나).
- 블랙홀 모드: 있는 기억은 쓰지만 아무것도 남기지 않고, 밖에서도 보이지 않는 대화.

### 회의: 여러 AI 모델이 한 질문을 토론
- 참여할 모델을 고르고, 원하면 각자 역할을 준다(예: 기획자, 개발 책임자, 보안 검토자).
- 모델들이 여러 바퀴 돌아가며 서로의 주장을 읽고 동의하거나 반박하거나 다듬는다.
  사용자는 중간에 끼어들어 방향이나 역할을 바꾸고, 바퀴를 더하거나 멈출 수 있다.
- 끝에 정리본이 나오고 전체 기록이 남는다. VALE는 지난 회의를 나중에 읽고 일반
  채팅에서 일을 이어 간다.
- 다른 의견을 들어 보거나, 모델마다 어떻게 생각하는지 견주거나, 정하기 전에 계획을
  따져 볼 때 쓴다.

### 함께 일하기
- 채팅 모드: 일반, 생각, 개발(고른 프로젝트 폴더에서 파일을 읽고 고치고 명령을 돌린다).
  웹 검색과 페이지 읽기.
- 여러 채팅방을 서로 다른 모델로 동시에 돌리고, 모두 하나의 기억을 나눈다.
- 에이전트: 긴 일은 따로 일꾼에게 맡기고, 끝나면 보고가 온다. 이어가기를 걸면 여러
  차례에 걸쳐 스스로 일을 이어 간다.
- 서고와 방 자료함: 참고 문서(PDF, 워드, 한글, 파워포인트, 엑셀, 텍스트)를 원본
  그대로 두고 AI가 찾아 읽는다.
- 내장 브라우저: AI가 보고 조작하고, 사용자가 같은 화면을 본다.
- 아미: 모델을 부르지 않고 바로 움직이는 작은 내장 비서. 컴퓨터 조작(앱, 창, 파일,
  스크린샷, 타이머), 맥 앱(캘린더, 미리 알림, 메모, 연락처, 음악, 메일 초안), 브라우저
  탭과 VALE 자체를 다룬다. 에이전트나 타이머가 끝나면 VALE를 깨운다.
- 음성 대화를 하는 떠 있는 구체.

### 내 컴퓨터에서 돌아간다
- VALE는 사용자 컴퓨터에 설치되어 거기서 돌아간다. VALE 서버도, 만들 계정도 없다.
- 기억, 파일, 설정, 백업은 모두 평범한 로컬 파일이다. 사용자가 백업하고, 다른 컴퓨터로
  옮기고, 지울 수 있다.
- 아무것도 모으지 않는다. 밖으로 나가는 것은 답마다 필요한 글뿐이고, 사용자가 고른
  AI 모델로만 간다.
- 폰이나 노트북에서는 사설 네트워크(Tailscale)로 같은 VALE에 들어온다. 바깥 서버를
  거치지 않는다.

### 필요한 것 (지금 기준)
- Apple Silicon 맥, macOS 13 이상. 윈도우판은 만드는 중이다.
- 사용자가 이미 쓰는 AI 구독으로 돌아간다 — 지금은 Claude Code나 Codex가 포함된
  Claude 또는 ChatGPT 요금제. 그림·영상 모델을 포함해 다른 모델도 차차 연결한다.

### 왜 만들었고 왜 무료인지
- AI가 자꾸 나를 잊고, 나는 모델을 계속 옮겨 다녀서 먼저 나 혼자 쓰려고 만들었다.
  쓸 만해져서 나누고 싶어졌다.
- 기억을 찾아 붙이는 방법은 ISAAC 2026에서 발표했고, 확장판은 IJASC 게재가 확정됐다.

### 받는 법

**`VALE-<판>-mac-arm64.dmg` 하나만 받으면 된다.**

1. [최신 릴리스](https://github.com/Dominic-YG-Lee/DL-Releases-VALE/releases/latest)에서 그 `.dmg`를 받는다
2. 열고 **VALE**을 **응용 프로그램** 폴더로 끌어 넣는다

끝이다. 릴리스에 있는 **나머지 파일은 앱이 혼자 업데이트할 때 쓰는 것**이라
사람이 받을 것이 아니다. 「Source code」도 깃허브가 자동으로 붙이는 것이고,
이 저장소에는 설치 파일 말고 아무것도 없다 — **소스 코드는 공개하지 않는다.**
