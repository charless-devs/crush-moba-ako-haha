# crush moba ako haha 🥰➡️🤡

**AKA:** *"Do you even like me?" — the game you cannot win (unless you say yes).*

---

## What kind of fun is this?

This is a **lighthearted, harmless prank app** — a fake "confession quiz" built with
Python's `tkinter`. You open it expecting a cute little love survey, and instead you
get trolled by your own buttons.

It's the digital version of holding a snack above your friend's head while they
jump for it. No viruses, no data collection, no jump scares — just pure, goofy,
 Filipino-crush-energy trolling.

## The Troll Explained 🎣

You are greeted by a very serious question in big Arial 24pt:

> **"GUSTO MOBA TALAGA AKO??"**
> *(Do you really like me??)*

Three buttons await your answer:

| Button | What you think happens | What ACTUALLY happens |
|--------|------------------------|------------------------|
| 🔴 **Yes** | Picked normally | ✅ Works — and immediately plays `Tagumpay.mp4` (Victory!) |
| 🔵 **No** | Picked normally | 🏃 Runs away randomly the moment your cursor gets close |
| 🟢 **Maybe** | Picked normally | 🏃 Also runs away. Coward. |

The **No** and **Maybe** buttons teleport to a new random spot on the button bar
every time you hover over them, so the only way to finish the app is to admit your
feelings and press **Yes**.

**Yes is the only escape.** You will click it eventually. Everyone does.

## The Payoff 🎬

Clicking **Yes** swaps the placeholder image (`OIP (1).jpg`) for `Tagumpay.mp4` —
a celebration video that plays right in the window. The app has essentially said:
*"Finally. Correct answer."*

## Files

| File | Role |
|------|------|
| `FunGUI.py` | The whole troll — GUI, runaway buttons, video player |
| `OIP (1).jpg` | Initial image shown before you confess |
| `Tagumpay.mp4` | Your reward for saying Yes (Tagalog for "Victory") |

## Requirements

```bash
pip install pillow python-vlc
```

You'll also need [VLC media player](https://www.videolan.org/) installed, since
`python-vlc` uses it as the video backend.

## Run It

```bash
python FunGUI.py
```

## How to Play

1. Open the app.
2. Try to click **No**.
3. Fail.
4. Try to click **Maybe**.
5. Fail again.
6. Click **Yes**.
7. Receive victory video.
8. Question your life choices.

---

*Made for laughs. No crushes were harmed in the making of this program — only
their denials were denied.*
