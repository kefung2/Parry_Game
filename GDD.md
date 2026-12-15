# Parry Game — Game Design Document

Mobile-first timing combat: tap to parry, swipe to attack. Survive waves. Every 5th fight is a boss.

## High concept

You face one enemy at a time. They telegraph an attack. Tap during the short parry window to block. Swipe to deal damage. A parry opens a riposte (bonus damage). Miss the window and you take a hit. Last until your HP is gone.

**Feel:** a focus game, not a brawler. Timing and restraint matter more than mashing.

## Platform

- Desktop prototype: Python + pygame-ce (mouse click = tap, drag = swipe)
- Browser: same game compiled with pygbag (WebAssembly), hosted on GitHub Pages
- Target form: portrait phone (canvas ~480×800)

v1 does not include inventory, online play, a pixel-art pipeline, or a native Android APK.

## Core loop

```mermaid
flowchart TD
  spawn[Spawn enemy or boss]
  telegraph[Enemy telegraphs attack]
  waitInput[Player input]
  parry{Tap in parry window?}
  swipe{Swipe attack?}
  hit[Player takes damage]
  dmg[Enemy takes damage]
  dead{Enemy HP 0?}
  playerDead{Player HP 0?}
  next[Next fight; every 5th is boss]
  go[Game over]

  spawn --> telegraph
  telegraph --> waitInput
  waitInput --> parry
  waitInput --> swipe
  parry -->|yes| telegraph
  parry -->|missed window| hit
  swipe -->|yes| dmg
  hit --> playerDead
  dmg --> dead
  playerDead -->|yes| go
  playerDead -->|no| telegraph
  dead -->|yes| next
  dead -->|no| telegraph
  next --> spawn
```

Flow of a run: **title → fight → game over → retry**.

## Combat

- **Telegraph:** enemy winds up. Readable. Player should not tap yet.
- **Parry window:** after the telegraph, a short “NOW” window. Tap/click here to **parry**. Successful parry blocks the hit and stuns briefly so a swipe is safer.
- **Missed parry** or no input: player takes damage.
- **Swipe:** minimum travel distance, any direction in v1. Deals damage.
- **Riposte:** swipe after a successful parry deals bonus damage.
- Swiping during the enemy’s active hit (too late to parry) still leaves you open unless you already parried.

### Waves

- Waves 1–4: one regular enemy.
- Every 5th fight (5, 10, 15…): **boss** — more HP, tighter parry window, 2–3 hit combo. Each swing must be parried.
- Optional: +1 HP after beating a boss. Same run HP otherwise; no mid-wave healing.

### Numbers (tune in play)

| Thing | Regular | Boss |
| --- | --- | --- |
| Telegraph | ~0.6s wind-up | slightly faster |
| Parry window | ~180ms | ~120ms |
| Enemy HP | 3 hits | 8+ hits |
| Player HP | 5 hearts | same run; maybe +1 after a boss |

### Feedback text

HUD last result: `PARRY` / `RIPOSTE` / `HIT` / `MISS` (plus struck / down as needed). Also show player HP, enemy HP, wave number.

## Input

Single pointer module, same mapping on mouse and touch:

- Finger/mouse **down + small movement + up** = **tap (parry)**
- Finger/mouse **down + travel past a pixel threshold** = **swipe (attack)** once, then ignore until release

Desktop uses mouse. Touch laptops and future mobile reuse the same events (`MOUSEBUTTON` vs `FINGER`).

## Presentation

Portrait canvas so it already looks like a phone.

**Camera:** third-person diagonal. Player stick figure in the **lower left**. Enemy in the **upper right**, charging down the lane toward the player on attack.

**Art:** stick figures (circle head, line body, sword). No sprite sheets in v1. Timing is shown with pose, color, and a “WATCH” / “NOW” cue.

**HUD:** wave + enemy type, enemy HP bar, player HP bar / hearts, hint: “TAP to parry · SWIPE to attack”.

## Scenes

1. **Menu** — title, short instructions, tap to start
2. **Battle** — one enemy at a time, wave counter
3. **Game over** — wave reached, tap to retry

## How to play (local)

```bash
pip install -r requirements.txt
python main.py
```

Click during the flash to parry; drag to attack. Survive waves; wave 5, 10, 15… are bosses.

Browser build: pygbag → GitHub Pages (`gh-pages`). The live site updates when `master` is rebuilt via the `pygbag_build` action (or a push to `master` / `main`). Day-to-day work lives on `Staging`.

## Later (not v1)

Sound, directional swipes, richer art, native APK. Combat feel first.
