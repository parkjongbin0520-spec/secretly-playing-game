# 몰래 게임하기 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **이 프로젝트는 자동화 테스트 프레임워크와 git을 사용하지 않습니다.** 각 태스크의 "테스트" 단계는 `jest` 같은 자동화 도구 대신, **브라우저에서 `index.html`을 열어 직접 동작을 확인**하는 방식으로 대체합니다. 커밋 단계도 없습니다(로컬 파일 저장으로 충분).
>
> 계단식 구성: Task 1~7은 매 단계가 브라우저에서 눈으로 확인 가능한 결과물을 내도록 순서를 짰다. Task 1(빈 화면) → Task 2(노트 1개 맞히기) → Task 3(노트 시퀀스+페이지) → Task 4(타이머) → Task 5(선생님 상태머신, 아직 페널티 없음) → Task 6(입력 분기+의심치 게이지) → Task 7(게임오버 화면 통합) → Task 8(통합 QA). 각 Task는 이전 Task 위에서 바로 이어서 작업한다.

**Goal:** 선생님 몰래 방향키 노트 게임을 하다가 들키지 않고 최대한 오래 버티는 생존·하이스코어형 Phaser 3 게임을 만든다.

**Architecture:** `index.html` 하나에 Phaser 3(CDN)와 인라인 `<script>`를 포함하는 vanilla 웹앱. 이미지 에셋 없이 도형(Rectangle)과 텍스트(Text)만으로 렌더링한다. `TitleScene → GameScene → GameOverScene` 3개 씬으로 구성하며, `GameScene` 안에 "노트 시퀀스", "타이머", "선생님 상태 머신", "의심치 게이지" 네 가지 시스템을 점진적으로 쌓아 올린다.

**Tech Stack:** HTML5, JavaScript(ES6+), Phaser 3(CDN, `https://cdn.jsdelivr.net/npm/phaser@3.70.0/dist/phaser.min.js`), 외부 라이브러리·이미지 에셋 없음.

## Global Constraints

- 결과물은 `D:\Claude\2026-07-22_학교생활게임\index.html` 단일 파일 (Phaser 3 CDN, 빌드 도구 없음).
- 그래픽은 도형(Rectangle)/텍스트(Text)만 사용한다. 이미지·스프라이트 에셋은 이번 스코프에서 다루지 않는다 (설치된 `phaserjs/phaser@sprites-and-images` 스킬은 추후 실제 이미지 에셋을 입히는 후속 작업에서 사용한다).
- 전체 제한시간은 120초에서 시작하며, 1초마다 자연 감소한다. 오답 시 -1초, 페이지 클리어 시 +30초.
- 페이지별 노트 수: 10, 12, 15, 20, 이후 +5씩 증가(25, 30, ...).
- 선생님 상태: 안 봄(AWAY) → 경고(WARNING, 0.5초) → 봄(LOOKING) 순으로 전환되거나, 안 봄 상태가 9초 이상 지속되면 경고 없이 곧바로 봄으로 전환될 수 있다(초당 15% 확률). 봄으로 전환된 직후 0.7초는 안전 버퍼. 봄 상태 지속시간은 2~4초 랜덤.
- 의심치 게이지: 봄 상태(버퍼 제외)에서 입력할 때마다 18%p 누적, 안 봄(경고·버퍼 포함) 상태에서는 초당 5%p 감소. 100%에 도달하면 "들킴" 게임오버.
- 승리 조건 없음. 게임오버(시간 종료 또는 들킴) 시점까지 클리어한 노트 총 개수가 최종 점수.
- 코드 내 설명은 한국어 주석을 사용한다 (워크스페이스 CLAUDE.md 지침).

---

## Task 1: Phaser 골격 + 3개 씬 스켈레톤

**Files:**
- Create: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Produces: 씬 키 `'TitleScene'`, `'GameScene'`, `'GameOverScene'`. 이후 모든 태스크가 `GameScene`의 `create()`/`update()` 안에 코드를 추가하는 방식으로 진행한다.

- [ ] **Step 1: `index.html` 전체 골격 작성**

아래 전체 내용으로 파일을 생성한다 (타이틀 화면 → 빈 게임 화면 → 빈 게임오버 화면으로 전환만 되는 최소 골격):

```html
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>몰래 게임하기</title>
<style>
  body { margin:0; background:#111827; display:flex; justify-content:center; align-items:center; height:100vh; }
</style>
</head>
<body>
<div id="game-container"></div>
<script src="https://cdn.jsdelivr.net/npm/phaser@3.70.0/dist/phaser.min.js"></script>
<script>
// ---- TitleScene ----
class TitleScene extends Phaser.Scene {
  constructor() { super('TitleScene'); }

  create() {
    this.add.text(400, 250, '몰래 게임하기', { fontSize: '48px', color: '#ffffff' }).setOrigin(0.5);
    this.add.text(400, 330, '클릭하거나 스페이스바를 눌러 시작', { fontSize: '20px', color: '#cbd5e1' }).setOrigin(0.5);
    this.input.once('pointerdown', () => this.scene.start('GameScene'));
    this.input.keyboard.once('keydown-SPACE', () => this.scene.start('GameScene'));
  }
}

// ---- GameScene ----
class GameScene extends Phaser.Scene {
  constructor() { super('GameScene'); }

  create() {
    this.add.text(400, 300, '게임 화면 (준비 중)', { fontSize: '28px', color: '#ffffff' }).setOrigin(0.5);
  }
}

// ---- GameOverScene ----
class GameOverScene extends Phaser.Scene {
  constructor() { super('GameOverScene'); }

  create() {
    this.add.text(400, 300, '게임 오버 화면 (준비 중)', { fontSize: '28px', color: '#ffffff' }).setOrigin(0.5);
    this.input.once('pointerdown', () => this.scene.start('TitleScene'));
  }
}

// ---- 게임 설정 ----
const config = {
  type: Phaser.AUTO,
  width: 800,
  height: 600,
  backgroundColor: '#2b2d42',
  parent: 'game-container',
  scene: [TitleScene, GameScene, GameOverScene],
};

new Phaser.Game(config);
</script>
</body>
</html>
```

- [ ] **Step 2: 브라우저에서 확인**

`index.html`을 더블클릭하거나 브라우저에 드래그해서 연다.

기대 결과:
- "몰래 게임하기" 제목과 "클릭하거나 스페이스바를 눌러 시작" 안내문이 보인다.
- 화면을 클릭하거나 스페이스바를 누르면 "게임 화면 (준비 중)" 텍스트로 전환된다.
- 개발자 도구(F12) 콘솔에 에러가 없어야 한다.
- 콘솔에서 `game.scene.keys.GameScene.scene.start('GameOverScene')`를 실행하면 "게임 오버 화면 (준비 중)" 텍스트로 전환되고, 클릭하면 다시 타이틀 화면으로 돌아간다.

---

## Task 2: 노트 1개 표시 + 방향키로 맞히기

**Files:**
- Modify: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Consumes: 없음 (독립적으로 동작)
- Produces: 전역 상수 `DIRECTIONS`, `ARROW_SYMBOLS`, `KEY_TO_DIRECTION`. `GameScene`의 `this.currentNote`, `this.awaitingAdvance`, `pickNextNote()`, `handleKeyInput(event)`. 정답 입력 시 초록색 피드백이 실제로 눈에 보이도록 150ms 지연 후 다음 노트로 넘어간다(`this.awaitingAdvance`로 그 사이 중복 입력을 막는다). Task 3에서 이 로직을 노트 큐 방식으로 교체한다.

- [ ] **Step 1: 상수 추가**

old_string:
```js
// ---- TitleScene ----
```

new_string:
```js
// ---- 상수 ----
const DIRECTIONS = ['LEFT', 'UP', 'DOWN', 'RIGHT'];
const ARROW_SYMBOLS = { LEFT: '←', UP: '↑', DOWN: '↓', RIGHT: '→' };
const KEY_TO_DIRECTION = { ArrowLeft: 'LEFT', ArrowUp: 'UP', ArrowDown: 'DOWN', ArrowRight: 'RIGHT' };

// ---- TitleScene ----
```

- [ ] **Step 2: `GameScene`에 노트 표시 + 입력 판정 추가**

old_string:
```js
class GameScene extends Phaser.Scene {
  constructor() { super('GameScene'); }

  create() {
    this.add.text(400, 300, '게임 화면 (준비 중)', { fontSize: '28px', color: '#ffffff' }).setOrigin(0.5);
  }
}
```

new_string:
```js
class GameScene extends Phaser.Scene {
  constructor() { super('GameScene'); }

  create() {
    this.currentNote = null;
    this.awaitingAdvance = false;
    this.noteText = this.add.text(400, 300, '', { fontSize: '96px', color: '#ffffff' }).setOrigin(0.5);
    this.pickNextNote();
    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }

  pickNextNote() {
    this.currentNote = Phaser.Utils.Array.GetRandom(DIRECTIONS);
    this.noteText.setText(ARROW_SYMBOLS[this.currentNote]);
    this.noteText.setColor('#ffffff');
  }

  handleKeyInput(event) {
    if (this.awaitingAdvance) return;
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;
    if (direction === this.currentNote) {
      this.noteText.setColor('#4ade80');
      this.awaitingAdvance = true;
      this.time.delayedCall(150, () => {
        this.awaitingAdvance = false;
        this.pickNextNote();
      });
    } else {
      this.noteText.setColor('#f87171');
    }
  }
}
```

- [ ] **Step 3: 브라우저에서 확인**

새로고침 후 타이틀에서 게임 화면으로 진입한다.

기대 결과:
- 화면 중앙에 방향키 화살표(← ↑ ↓ →) 중 하나가 흰색으로 크게 보인다.
- 맞는 방향키를 누르면 잠깐 초록색으로 바뀌고, 곧이어 다른(랜덤) 화살표가 흰색으로 나타난다.
- 틀린 방향키를 누르면 화살표가 빨간색으로 바뀌지만, 같은 화살표가 유지된다(맞는 키를 누를 때까지).

---

## Task 3: 노트 시퀀스 + 페이지 진행

**Files:**
- Modify: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Consumes: `DIRECTIONS`, `ARROW_SYMBOLS`, `KEY_TO_DIRECTION` (Task 2)
- Produces: 상수 `FIRST_PAGE_NOTE_COUNTS`, `PREVIEW_COUNT`, 함수 `getPageNoteCount(pageIndex)`. `GameScene`의 `this.pageIndex`, `this.notesClearedInPage`, `this.noteQueue`, `fillNoteQueue()`, `refreshNoteDisplay()`, `updatePageText()`, `advanceNote()`, `onPageCleared()`, `onWrongNote()`. Task 4가 `onPageCleared()`/`onWrongNote()`의 내용을 채우고 `advanceNote()`에 점수 증가 코드를 추가한다.

- [ ] **Step 1: 페이지 관련 상수/함수 추가**

old_string:
```js
const KEY_TO_DIRECTION = { ArrowLeft: 'LEFT', ArrowUp: 'UP', ArrowDown: 'DOWN', ArrowRight: 'RIGHT' };
```

new_string:
```js
const KEY_TO_DIRECTION = { ArrowLeft: 'LEFT', ArrowUp: 'UP', ArrowDown: 'DOWN', ArrowRight: 'RIGHT' };

const FIRST_PAGE_NOTE_COUNTS = [10, 12, 15, 20];
const PREVIEW_COUNT = 3;

function getPageNoteCount(pageIndex) {
  if (pageIndex < FIRST_PAGE_NOTE_COUNTS.length) return FIRST_PAGE_NOTE_COUNTS[pageIndex];
  const extraPages = pageIndex - FIRST_PAGE_NOTE_COUNTS.length + 1;
  return FIRST_PAGE_NOTE_COUNTS[FIRST_PAGE_NOTE_COUNTS.length - 1] + extraPages * 5;
}
```

- [ ] **Step 2: `GameScene`을 노트 큐 + 페이지 방식으로 교체**

old_string:
```js
  create() {
    this.currentNote = null;
    this.noteText = this.add.text(400, 300, '', { fontSize: '96px', color: '#ffffff' }).setOrigin(0.5);
    this.pickNextNote();
    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }

  pickNextNote() {
    this.currentNote = Phaser.Utils.Array.GetRandom(DIRECTIONS);
    this.noteText.setText(ARROW_SYMBOLS[this.currentNote]);
    this.noteText.setColor('#ffffff');
  }

  handleKeyInput(event) {
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;
    if (direction === this.currentNote) {
      this.noteText.setColor('#4ade80');
      this.pickNextNote();
    } else {
      this.noteText.setColor('#f87171');
    }
  }
}
```

new_string:
```js
  create() {
    this.pageIndex = 0;
    this.notesClearedInPage = 0;
    this.noteQueue = [];

    this.pageText = this.add.text(20, 20, '', { fontSize: '18px', color: '#ffffff' });
    this.currentNoteText = this.add.text(400, 320, '', { fontSize: '96px', color: '#ffffff' }).setOrigin(0.5);
    this.previewTexts = [];
    for (let i = 0; i < PREVIEW_COUNT; i++) {
      const previewText = this.add.text(560 + i * 50, 340, '', { fontSize: '32px', color: '#94a3b8' }).setOrigin(0.5);
      this.previewTexts.push(previewText);
    }

    this.fillNoteQueue();
    this.refreshNoteDisplay();
    this.updatePageText();

    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }

  fillNoteQueue() {
    while (this.noteQueue.length < PREVIEW_COUNT + 1) {
      this.noteQueue.push(Phaser.Utils.Array.GetRandom(DIRECTIONS));
    }
  }

  refreshNoteDisplay() {
    this.currentNoteText.setText(ARROW_SYMBOLS[this.noteQueue[0]]);
    this.currentNoteText.setColor('#ffffff');
    for (let i = 0; i < PREVIEW_COUNT; i++) {
      this.previewTexts[i].setText(ARROW_SYMBOLS[this.noteQueue[i + 1]]);
    }
  }

  updatePageText() {
    this.pageText.setText(`페이지 ${this.pageIndex + 1} (${this.notesClearedInPage}/${getPageNoteCount(this.pageIndex)})`);
  }

  advanceNote() {
    this.noteQueue.shift();
    this.fillNoteQueue();
    this.notesClearedInPage++;

    if (this.notesClearedInPage >= getPageNoteCount(this.pageIndex)) {
      this.notesClearedInPage = 0;
      this.pageIndex++;
      this.onPageCleared();
    }

    this.refreshNoteDisplay();
    this.updatePageText();
  }

  onPageCleared() {
    // Task 4에서 제한시간 +30초 보너스 로직이 추가된다.
  }

  onWrongNote() {
    // Task 4에서 제한시간 -1초 페널티 로직이 추가된다.
  }

  handleKeyInput(event) {
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;
    if (direction === this.noteQueue[0]) {
      this.currentNoteText.setColor('#4ade80');
      this.advanceNote();
    } else {
      this.currentNoteText.setColor('#f87171');
      this.onWrongNote();
    }
  }
}
```

- [ ] **Step 3: 브라우저에서 확인**

새로고침 후 게임 화면에 진입한다.

기대 결과:
- 좌측 상단에 "페이지 1 (0/10)"이 보이고, 중앙에 현재 노트(크게), 우측에 다음 노트 3개(작게)가 보인다.
- 맞는 키를 누르면 진행 상태 숫자가 "1/10", "2/10"...로 올라가고, 큰 노트와 작은 미리보기가 한 칸씩 당겨진다.
- 10개를 모두 맞히면 "페이지 2 (0/12)"로 바뀐다(페이지별 노트 수가 10→12로 늘어남 확인).
- 틀린 키를 눌러도 진행 상태 숫자는 그대로다(오답 페널티는 아직 없음).

---

## Task 4: 전체 제한시간 타이머 + 게임오버(임시)

**Files:**
- Modify: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Consumes: `advanceNote()`, `onPageCleared()`, `onWrongNote()` (Task 3)
- Produces: `this.isGameOver`, `this.totalNotesCleared`, `this.timeRemaining`, `applyTimeDelta(deltaSeconds)`, `updateTimerText()`, `triggerGameOver(reason)`. Task 5/6이 각 상태 전환/입력 함수 시작 부분에 `if (this.isGameOver) return;` 가드를 추가하며 그대로 사용하고, Task 7이 `triggerGameOver()`의 내용을 씬 전환 방식으로 교체한다.

- [ ] **Step 1: 타이머/점수/게임오버 상태 변수 및 HUD 추가**

old_string:
```js
  create() {
    this.pageIndex = 0;
    this.notesClearedInPage = 0;
    this.noteQueue = [];

    this.pageText = this.add.text(20, 20, '', { fontSize: '18px', color: '#ffffff' });
    this.currentNoteText = this.add.text(400, 320, '', { fontSize: '96px', color: '#ffffff' }).setOrigin(0.5);
    this.previewTexts = [];
    for (let i = 0; i < PREVIEW_COUNT; i++) {
      const previewText = this.add.text(560 + i * 50, 340, '', { fontSize: '32px', color: '#94a3b8' }).setOrigin(0.5);
      this.previewTexts.push(previewText);
    }

    this.fillNoteQueue();
    this.refreshNoteDisplay();
    this.updatePageText();

    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }
```

new_string:
```js
  create() {
    this.isGameOver = false;
    this.pageIndex = 0;
    this.notesClearedInPage = 0;
    this.totalNotesCleared = 0;
    this.timeRemaining = 120;
    this.noteQueue = [];

    this.pageText = this.add.text(20, 20, '', { fontSize: '18px', color: '#ffffff' });
    this.timerText = this.add.text(780, 20, '', { fontSize: '18px', color: '#ffffff' }).setOrigin(1, 0);
    this.currentNoteText = this.add.text(400, 320, '', { fontSize: '96px', color: '#ffffff' }).setOrigin(0.5);
    this.previewTexts = [];
    for (let i = 0; i < PREVIEW_COUNT; i++) {
      const previewText = this.add.text(560 + i * 50, 340, '', { fontSize: '32px', color: '#94a3b8' }).setOrigin(0.5);
      this.previewTexts.push(previewText);
    }

    this.fillNoteQueue();
    this.refreshNoteDisplay();
    this.updatePageText();
    this.updateTimerText();

    this.timerEvent = this.time.addEvent({
      delay: 1000,
      loop: true,
      callback: () => this.applyTimeDelta(-1),
    });

    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }
```

- [ ] **Step 2: 점수 증가, 타이머 로직, 게임오버(임시) 추가**

old_string:
```js
  advanceNote() {
    this.noteQueue.shift();
    this.fillNoteQueue();
    this.notesClearedInPage++;

    if (this.notesClearedInPage >= getPageNoteCount(this.pageIndex)) {
      this.notesClearedInPage = 0;
      this.pageIndex++;
      this.onPageCleared();
    }

    this.refreshNoteDisplay();
    this.updatePageText();
  }

  onPageCleared() {
    // Task 4에서 제한시간 +30초 보너스 로직이 추가된다.
  }

  onWrongNote() {
    // Task 4에서 제한시간 -1초 페널티 로직이 추가된다.
  }

  handleKeyInput(event) {
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;
    if (direction === this.noteQueue[0]) {
      this.currentNoteText.setColor('#4ade80');
      this.advanceNote();
    } else {
      this.currentNoteText.setColor('#f87171');
      this.onWrongNote();
    }
  }
}
```

new_string:
```js
  advanceNote() {
    this.noteQueue.shift();
    this.fillNoteQueue();
    this.notesClearedInPage++;
    this.totalNotesCleared++;

    if (this.notesClearedInPage >= getPageNoteCount(this.pageIndex)) {
      this.notesClearedInPage = 0;
      this.pageIndex++;
      this.onPageCleared();
    }

    this.refreshNoteDisplay();
    this.updatePageText();
  }

  onPageCleared() {
    this.applyTimeDelta(30);
  }

  onWrongNote() {
    this.applyTimeDelta(-1);
  }

  applyTimeDelta(deltaSeconds) {
    if (this.isGameOver) return;
    this.timeRemaining = Math.max(0, this.timeRemaining + deltaSeconds);
    this.updateTimerText();
    if (this.timeRemaining <= 0) {
      this.triggerGameOver('시간 종료');
    }
  }

  updateTimerText() {
    this.timerText.setText(`남은 시간: ${this.timeRemaining}초`);
  }

  handleKeyInput(event) {
    if (this.isGameOver) return;
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;
    if (direction === this.noteQueue[0]) {
      this.currentNoteText.setColor('#4ade80');
      this.advanceNote();
    } else {
      this.currentNoteText.setColor('#f87171');
      this.onWrongNote();
    }
  }

  triggerGameOver(reason) {
    if (this.isGameOver) return;
    this.isGameOver = true;
    this.timerEvent.remove();
    this.add.text(400, 470, `게임 오버: ${reason} (새로고침 후 다시 플레이하세요)`, { fontSize: '16px', color: '#fca5a5' })
      .setOrigin(0.5)
      .setDepth(10);
  }
}
```

- [ ] **Step 3: 브라우저에서 확인 — 정상 진행**

새로고침 후 게임 화면에 진입한다.

기대 결과:
- 우측 상단에 "남은 시간: 120초"가 보이고 1초마다 119, 118...로 줄어든다.
- 오답을 입력하면 남은 시간이 즉시 1초 더 줄어든다.
- 페이지 1(10개)을 클리어하면 남은 시간이 30초만큼 늘어난다(예: 95초 → 125초).

- [ ] **Step 4: 브라우저 콘솔로 시간 종료 게임오버 확인**

콘솔에서 아래를 실행해 강제로 시간을 0에 가깝게 만든다:

```js
game.scene.keys.GameScene.applyTimeDelta(-999);
```

기대 결과: 화면 하단에 "게임 오버: 시간 종료 (새로고침 후 다시 플레이하세요)" 텍스트가 나타나고, 이후 방향키를 눌러도 노트가 더 이상 반응하지 않는다(콘솔 에러 없이 조용히 무시됨).

---

## Task 5: 선생님 상태 머신 (시각적 전환만)

**Files:**
- Modify: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Consumes: `this.isGameOver` (Task 4)
- Produces: 상수 `TEACHER_STATE`, `WARNING_EARLIEST_MS`, `SURPRISE_THRESHOLD_MS`, `TRANSITION_CHANCE_PER_SEC`, `WARNING_DURATION_RANGE`, `LOOKING_DURATION_RANGE`, `LOOKING_BUFFER_MS`. `GameScene`의 `this.teacherState`, `this.lookingBufferActive`, `update(time, delta)`, `enterWarning()`, `enterLooking()`, `enterAway()`. 이번 태스크에서는 아직 입력에 영향을 주지 않는다(시각 확인용). Task 6이 `this.teacherState`/`this.lookingBufferActive`를 읽어 의심치 게이지에 연결한다.
- **전환 타이밍 규칙** (spec/몰래게임하기-DESIGN.md 3.1 갱신 반영): "안 봄" 진입 후 3초 전에는 어떤 전환도 없다. 3초 이후 매초 `TRANSITION_CHANCE_PER_SEC`(15%) 확률로 전환이 발동한다 — 9초 미만이면 무조건 "경고 후 전환", 9초 이상이면 "경고 후 전환"과 "예고 없는 전환" 중 50:50으로 하나를 고른다. 별도의 `scheduleWarning()` 타이머 없이 `update()`의 매 프레임 확률 판정 하나로 두 전환 경로를 모두 처리한다(원래 계획의 `WARNING_DELAY_RANGE` 타이머 스케줄링 방식은 9초 임계값보다 먼저 항상 발동해 "예고 없는 전환"이 발생 불가능해지는 결함이 있어 폐기됨).

- [ ] **Step 1: 선생님 상태 상수 추가**

old_string:
```js
function getPageNoteCount(pageIndex) {
  if (pageIndex < FIRST_PAGE_NOTE_COUNTS.length) return FIRST_PAGE_NOTE_COUNTS[pageIndex];
  const extraPages = pageIndex - FIRST_PAGE_NOTE_COUNTS.length + 1;
  return FIRST_PAGE_NOTE_COUNTS[FIRST_PAGE_NOTE_COUNTS.length - 1] + extraPages * 5;
}
```

new_string:
```js
function getPageNoteCount(pageIndex) {
  if (pageIndex < FIRST_PAGE_NOTE_COUNTS.length) return FIRST_PAGE_NOTE_COUNTS[pageIndex];
  const extraPages = pageIndex - FIRST_PAGE_NOTE_COUNTS.length + 1;
  return FIRST_PAGE_NOTE_COUNTS[FIRST_PAGE_NOTE_COUNTS.length - 1] + extraPages * 5;
}

const TEACHER_STATE = { AWAY: 'AWAY', WARNING: 'WARNING', LOOKING: 'LOOKING' };
const WARNING_EARLIEST_MS = 3000;
const SURPRISE_THRESHOLD_MS = 9000;
const TRANSITION_CHANCE_PER_SEC = 0.15;
const WARNING_DURATION_RANGE = [200, 1000];
const LOOKING_DURATION_RANGE = [1000, 2000];
const LOOKING_BUFFER_MS = 700;
```

- [ ] **Step 2: 선생님 도형/상태 변수 추가**

old_string:
```js
    this.timeRemaining = 120;
    this.noteQueue = [];

    this.pageText = this.add.text(20, 20, '', { fontSize: '18px', color: '#ffffff' });
```

new_string:
```js
    this.timeRemaining = 120;
    this.noteQueue = [];
    this.teacherState = TEACHER_STATE.AWAY;
    this.awayElapsedMs = 0;
    this.lookingBufferActive = false;

    this.teacherBox = this.add.rectangle(400, 60, 160, 60, 0x22c55e).setStrokeStyle(4, 0x16a34a);
    this.teacherLabel = this.add.text(400, 60, '선생님 (안 봄)', { fontSize: '16px', color: '#ffffff' }).setOrigin(0.5);

    this.pageText = this.add.text(20, 20, '', { fontSize: '18px', color: '#ffffff' });
```

- [ ] **Step 3: `update()`/상태 머신 함수 추가**

old_string:
```js
    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }

  fillNoteQueue() {
```

new_string:
```js
    this.input.keyboard.on('keydown', (event) => this.handleKeyInput(event));
  }

  update(time, delta) {
    if (this.isGameOver) return;

    if (this.teacherState === TEACHER_STATE.AWAY) {
      this.awayElapsedMs += delta;
      if (this.awayElapsedMs >= WARNING_EARLIEST_MS) {
        const chanceThisFrame = TRANSITION_CHANCE_PER_SEC * (delta / 1000);
        if (Math.random() < chanceThisFrame) {
          const canSurprise = this.awayElapsedMs >= SURPRISE_THRESHOLD_MS;
          if (canSurprise && Math.random() < 0.5) {
            this.enterLooking();
          } else {
            this.enterWarning();
          }
        }
      }
    }
  }

  enterWarning() {
    if (this.isGameOver || this.teacherState !== TEACHER_STATE.AWAY) return;
    this.teacherState = TEACHER_STATE.WARNING;
    this.teacherBox.setFillStyle(0xfacc15).setStrokeStyle(4, 0xca8a04);
    this.teacherLabel.setText('선생님 (경고!)');
    const warningDuration = Phaser.Math.Between(WARNING_DURATION_RANGE[0], WARNING_DURATION_RANGE[1]);
    this.time.delayedCall(warningDuration, () => this.enterLooking());
  }

  enterLooking() {
    if (this.isGameOver || this.teacherState === TEACHER_STATE.LOOKING) return;
    this.teacherState = TEACHER_STATE.LOOKING;
    this.teacherBox.setFillStyle(0xef4444).setStrokeStyle(4, 0xb91c1c);
    this.teacherLabel.setText('선생님 (봄!)');
    this.lookingBufferActive = true;
    this.time.delayedCall(LOOKING_BUFFER_MS, () => { this.lookingBufferActive = false; });
    const lookDuration = Phaser.Math.Between(LOOKING_DURATION_RANGE[0], LOOKING_DURATION_RANGE[1]);
    this.time.delayedCall(lookDuration, () => this.enterAway());
  }

  enterAway() {
    if (this.isGameOver) return;
    this.teacherState = TEACHER_STATE.AWAY;
    this.awayElapsedMs = 0;
    this.teacherBox.setFillStyle(0x22c55e).setStrokeStyle(4, 0x16a34a);
    this.teacherLabel.setText('선생님 (안 봄)');
  }

  fillNoteQueue() {
```

- [ ] **Step 4: 브라우저에서 30초 이상 관찰하며 확인**

새로고침 후 게임 화면을 30초 이상 지켜본다 (아직 노트를 맞히지 않아도 된다).

기대 결과:
- 상단 선생님 박스가 기본적으로 초록색("안 봄")이다.
- "안 봄" 진입 후 최소 3초 동안은 어떤 전환도 일어나지 않는다.
- 3~9초 구간에서는 노란색("경고!")으로 짧게(0.2~1초) 바뀌었다가 빨간색("봄!")으로 전환되는 패턴만 관찰된다.
- 빨간색 상태가 1~2초 정도 유지된 뒤 다시 초록색("안 봄")으로 돌아간다.
- 이 사이클이 반복되며, 안 봄 상태가 9초 이상 유지된 경우에는 노란색 경고 없이 곧바로 빨간색으로 바뀌는 경우도 절반 정도의 확률로 관찰된다.
- 이 상태 전환은 아직 노트 입력에 아무 영향을 주지 않는다(오답 처리도, 게임오버도 없음).

---

## Task 6: 입력 분기 + 의심치 게이지

**Files:**
- Modify: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Consumes: `this.teacherState`, `this.lookingBufferActive` (Task 5), `this.isGameOver`, `triggerGameOver()` (Task 4)
- Produces: 상수 `SUSPICION_GAIN_PER_HIT`, `SUSPICION_DECAY_PER_SEC`, `SUSPICION_BAR_WIDTH`. `GameScene`의 `this.suspicion`, `isBeingWatched()`, `addSuspicion(amount)`, `decaySuspicion(delta)`, `updateSuspicionBar()`. Task 7은 이 함수들을 그대로 사용한다.

- [ ] **Step 1: 의심치 상수 추가**

old_string:
```js
const LOOKING_DURATION_RANGE = [1000, 2000];
const LOOKING_BUFFER_MS = 700;
```

new_string:
```js
const LOOKING_DURATION_RANGE = [1000, 2000];
const LOOKING_BUFFER_MS = 700;

const SUSPICION_GAIN_PER_HIT = 18;
const SUSPICION_DECAY_PER_SEC = 5;
const SUSPICION_BAR_WIDTH = 200;
```

- [ ] **Step 2: 의심치 상태 변수 추가**

old_string:
```js
    this.timeRemaining = 120;
    this.noteQueue = [];
    this.teacherState = TEACHER_STATE.AWAY;
```

new_string:
```js
    this.timeRemaining = 120;
    this.suspicion = 0;
    this.noteQueue = [];
    this.teacherState = TEACHER_STATE.AWAY;
```

- [ ] **Step 3: 의심치 게이지 바 UI 추가**

old_string:
```js
    this.fillNoteQueue();
    this.refreshNoteDisplay();
    this.updatePageText();
    this.updateTimerText();
```

new_string:
```js
    this.suspicionBarBg = this.add.rectangle(400, 560, SUSPICION_BAR_WIDTH, 16, 0x334155).setOrigin(0.5);
    this.suspicionBarFill = this.add.rectangle(
      400 - SUSPICION_BAR_WIDTH / 2, 560, SUSPICION_BAR_WIDTH, 16, 0xf87171
    ).setOrigin(0, 0.5);
    this.suspicionBarFill.scaleX = 0;

    this.fillNoteQueue();
    this.refreshNoteDisplay();
    this.updatePageText();
    this.updateTimerText();
    this.updateSuspicionBar();
```

- [ ] **Step 4: `update()`에서 의심치 감소 호출**

old_string:
```js
        if (Math.random() < chanceThisFrame) {
          const canSurprise = this.awayElapsedMs >= SURPRISE_THRESHOLD_MS;
          if (canSurprise && Math.random() < 0.5) {
            this.enterLooking();
          } else {
            this.enterWarning();
          }
        }
      }
    }
  }
```

new_string:
```js
        if (Math.random() < chanceThisFrame) {
          const canSurprise = this.awayElapsedMs >= SURPRISE_THRESHOLD_MS;
          if (canSurprise && Math.random() < 0.5) {
            this.enterLooking();
          } else {
            this.enterWarning();
          }
          return;
        }
      }
    }

    this.decaySuspicion(delta);
  }
```

- [ ] **Step 5: 의심치 관련 함수 추가 + 입력 분기 수정**

old_string:
```js
  updateTimerText() {
    this.timerText.setText(`남은 시간: ${this.timeRemaining}초`);
  }

  handleKeyInput(event) {
    if (this.isGameOver) return;
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;
    if (direction === this.noteQueue[0]) {
```

new_string:
```js
  updateTimerText() {
    this.timerText.setText(`남은 시간: ${this.timeRemaining}초`);
  }

  isBeingWatched() {
    return this.teacherState === TEACHER_STATE.LOOKING && !this.lookingBufferActive;
  }

  addSuspicion(amount) {
    if (this.isGameOver) return;
    this.suspicion = Math.min(100, this.suspicion + amount);
    this.updateSuspicionBar();
    if (this.suspicion >= 100) {
      this.triggerGameOver('들킴');
    }
  }

  decaySuspicion(delta) {
    if (this.isGameOver) return;
    if (!this.isBeingWatched()) {
      this.suspicion = Math.max(0, this.suspicion - SUSPICION_DECAY_PER_SEC * (delta / 1000));
      this.updateSuspicionBar();
    }
  }

  updateSuspicionBar() {
    this.suspicionBarFill.scaleX = this.suspicion / 100;
  }

  handleKeyInput(event) {
    if (this.isGameOver) return;
    const direction = KEY_TO_DIRECTION[event.code];
    if (!direction) return;

    if (this.isBeingWatched()) {
      this.addSuspicion(SUSPICION_GAIN_PER_HIT);
      if (this.isGameOver) return;
    }

    if (direction === this.noteQueue[0]) {
```

- [ ] **Step 6: 브라우저에서 확인**

새로고침 후 게임 화면에 진입한다.

기대 결과:
- 하단에 회색 배경의 의심치 게이지 바가 보이며, 평소(선생님이 "안 봄"일 때)에는 비어 있다.
- 선생님이 "봄!" 상태일 때 방향키를 누르면 게이지가 눈에 띄게 차오른다(약 5~6회 입력하면 가득 참).
- 게이지가 가득 차면 화면 하단에 "게임 오버: 들킴 (새로고침 후 다시 플레이하세요)"가 나타난다.
- 선생님이 "봄" 상태일 때 입력을 참고 기다리면(안 봄으로 돌아갈 때까지), 게이지가 서서히 줄어든다.
- 선생님이 "봄" 상태로 바뀐 직후 아주 짧은 순간(0.7초)에 입력해도 게이지가 즉시 오르지 않는 것을 여러 번 시도해 확인한다(버퍼 구간).

---

## Task 7: 게임오버 화면 통합

**Files:**
- Modify: `D:\Claude\2026-07-22_학교생활게임\index.html`

**Interfaces:**
- Consumes: `triggerGameOver(reason)`, `this.totalNotesCleared` (Task 4), `'GameOverScene'` 씬 키 (Task 1)
- Produces: `GameOverScene`가 `{ reason, score }` 데이터를 받아 결과를 표시하고, 재시작 시 `'GameScene'`으로 돌아간다.

- [ ] **Step 1: `triggerGameOver()`를 씬 전환 방식으로 교체**

old_string:
```js
  triggerGameOver(reason) {
    if (this.isGameOver) return;
    this.isGameOver = true;
    this.timerEvent.remove();
    this.add.text(400, 470, `게임 오버: ${reason} (새로고침 후 다시 플레이하세요)`, { fontSize: '16px', color: '#fca5a5' })
      .setOrigin(0.5)
      .setDepth(10);
  }
}
```

new_string:
```js
  triggerGameOver(reason) {
    if (this.isGameOver) return;
    this.isGameOver = true;
    this.timerEvent.remove();
    this.scene.start('GameOverScene', { reason, score: this.totalNotesCleared });
  }
}
```

- [ ] **Step 2: `GameOverScene`을 결과 화면으로 교체**

old_string:
```js
class GameOverScene extends Phaser.Scene {
  constructor() { super('GameOverScene'); }

  create() {
    this.add.text(400, 300, '게임 오버 화면 (준비 중)', { fontSize: '28px', color: '#ffffff' }).setOrigin(0.5);
    this.input.once('pointerdown', () => this.scene.start('TitleScene'));
  }
}
```

new_string:
```js
class GameOverScene extends Phaser.Scene {
  constructor() { super('GameOverScene'); }

  init(data) {
    this.reason = data.reason;
    this.score = data.score;
  }

  create() {
    this.add.text(400, 250, `게임 오버: ${this.reason}`, { fontSize: '32px', color: '#ffffff' }).setOrigin(0.5);
    this.add.text(400, 310, `최종 점수(클리어한 노트 수): ${this.score}`, { fontSize: '22px', color: '#cbd5e1' }).setOrigin(0.5);
    const restartText = this.add.text(400, 380, '클릭하거나 스페이스바를 눌러 다시 시작', { fontSize: '18px', color: '#94a3b8' })
      .setOrigin(0.5)
      .setInteractive();

    const restart = () => this.scene.start('GameScene');
    restartText.on('pointerdown', restart);
    this.input.keyboard.once('keydown-SPACE', restart);
  }
}
```

- [ ] **Step 3: 브라우저에서 확인**

새로고침 후 플레이하다가 시간 종료 또는 들킴으로 게임오버를 유도한다(빠르게 확인하려면 Task 4 Step 4의 콘솔 명령 `game.scene.keys.GameScene.applyTimeDelta(-999)` 활용 가능).

기대 결과:
- "게임 오버: 시간 종료" 또는 "게임 오버: 들킴"과 함께 "최종 점수(클리어한 노트 수): N"이 표시된 결과 화면으로 전환된다.
- "클릭하거나 스페이스바를 눌러 다시 시작"을 클릭(또는 스페이스바)하면 곧바로 `GameScene`이 처음부터 다시 시작된다 (남은 시간 120초, 페이지 1, 의심치 0으로 초기화됨을 확인).
- 재시작 후에도 방향키 입력, 페이지 진행, 타이머, 선생님 상태, 의심치 게이지가 모두 정상 동작한다.

---

## Task 8: 통합 점검 (수동 QA)

새 코드를 추가하지 않고, Task 1~7에서 만든 기능이 함께 정상 동작하는지 최종 확인하는 태스크.

**Files:**
- 없음 (검증만 수행)

- [ ] **Step 1: 처음부터 끝까지 정상 플레이**

타이틀 → 게임 시작 → 여러 페이지 클리어 → 게임오버(시간 종료 또는 들킴) → 재시작까지 한 번에 이어서 플레이한다.

기대 결과: 중간에 콘솔 에러 없이 위 흐름이 자연스럽게 이어진다. 페이지 번호(1→2→3...)와 페이지별 노트 수(10→12→15→20→25...)가 정확히 늘어난다.

- [ ] **Step 2: 동시 발생 엣지 케이스 확인**

의심치가 거의 가득 찬 상태에서 시간도 거의 0에 가깝게 만든 뒤(`game.scene.keys.GameScene.suspicion = 95; game.scene.keys.GameScene.timeRemaining = 1;`을 콘솔에서 실행), 선생님이 "봄" 상태(버퍼 제외)일 때 아무 방향키나 누른다.

기대 결과: "게임 오버: 들킴"으로 표시된다("들킴"이 "시간 종료"보다 우선 처리되는지 확인 — `handleKeyInput`에서 의심치 체크가 노트 판정보다 먼저 실행되기 때문).

- [ ] **Step 3: `DEVELOPMENT.md`/`CLAUDE.md` 갱신 여부 확인**

`D:\Claude\2026-07-22_학교생활게임\DEVELOPMENT.md`의 plan 색인에 `PLAN.md`가 등록되어 있는지, `CLAUDE.md`의 "구현 현황" 섹션이 실제 완성된 게임 내용과 맞게 갱신되어야 하는지 확인하고, 필요하면 수정한다.

- [ ] **Step 4: `reports/` 완료 보고서 작성 (워크스페이스 세션/보고서 관례)**

이 프로젝트의 `CLAUDE.md`에 명시된 "세션 및 보고서 관리" 규칙에 따라, `reports/PLAN-완료보고서.md`(완료 일자 / 완료된 Task 목록 / 계획과 달라진 점·이슈 / 다음 계획과의 연결)를 작성하고 `reports/README.md` 색인에 한 줄을 추가한다.
