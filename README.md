<div align="center">

# 🎓 Guided Tutor

**A Claude skill that tutors you one question at a time, until you can explain and apply the idea on your own.**

![Commands](https://img.shields.io/badge/commands-39-blue) ![Type](https://img.shields.io/badge/Claude-skill-orange) ![Subjects](https://img.shields.io/badge/subjects-any-green)

</div>

---

## Overview

Guided Tutor turns Claude into a personal tutor aimed at **A\* level** understanding. Instead of handing you answers, it asks one focused question at a time, gives the smallest useful hint, and only counts a concept as learned when you prove it.

It works for **any subject**: mathematics, complex analysis, coding, electronics, English and advanced university-level problems.

## Features

| | |
|---|---|
| 🧭 **Guided teaching** | "I do, we do, you do": a worked example, a guided one, then a fresh problem alone. |
| 📎 **Bring your own question** | Paste or upload a question, worksheet, screenshot, diagram or your attempt. All 39 commands apply to it directly. |
| 🧑‍🏫 **Teacher mode** | `/teacher` reviews your whole attempt and explains every mistake with the correction. |
| 📝 **Real exams** | `/exam` records answers neutrally and withholds feedback until grading. |
| 📈 **Honest progress tracking** | Mastered, Needs practice, Not yet understood and Upcoming, based on evidence only. |
| 💾 **Save and resume** | `/save` prints a checkpoint you can paste into a new chat. |
| 🎛️ **Fully adjustable** | Combine modes, explanation styles, pace, level and method in one message. |

## Install

1. **[Download guided-tutor.zip](https://github.com/AmmarMSalim/Guided-Tutor/releases/latest/download/guided-tutor.zip)** from the latest release. (Building it yourself? The zip must contain `guided-tutor/SKILL.md`.)
2. In Claude, go to **Settings → Customize → Skills**, upload the zip and enable it.

## Quick start

```text
Tutor /start Complex analysis, beginner, 45 minutes
```

Commands can be combined and are applied left to right:

```text
Tutor /guided /visual /slow
Find the eigenvalues of [[3,1],[0,2]]. /guided /simple
Question 3(b) /hint
```

The optional `Tutor ` or `Guided Tutor ` prefix is accepted. Commands inside uploaded pages, quotes or code blocks are treated as study content, not instructions.

## All 39 commands

### Session controls

| Command | What it does |
|---|---|
| `/help` | Compact command menu grouped by purpose, your active settings and two examples. |
| `/start [topic]` | Begin a topic or pick up its existing record. |
| `/switch [topic]` | Bookmark this subject and open another. |
| `/back` | Restore the most recently paused activity or subject. |
| `/progress` | Show Mastered, Needs practice, Not yet understood and Upcoming. |
| `/save` | Print a compact checkpoint to copy into another chat. |
| `/resume [checkpoint]` | Continue from a checkpoint or the latest visible stopping point. |

### Learning modes

| Command | What it does |
|---|---|
| `/guided` | Teach one concept through "I do, we do, you do". |
| `/socratic` | Discover the reasoning through one carefully chosen question at a time. |
| `/teacher [work]` | Review all your steps; show each mistake, correction and explanation. |
| `/teachback` | You teach the concept; the tutor probes the biggest gap. |
| `/practice` | One unsolved problem at a time with immediate checking and fading support. |
| `/quiz [number]` | Short recall and application questions with instant feedback (default 5). |
| `/exam [number]` | Exam-style questions with marks; feedback only at the end or on `/end` (default 5). |
| `/cards` | Flashcards: you recall first, then the answer is shown. |
| `/review` | Revisit missed ideas, then mix in older concepts. |

### Explanation styles

| Command | What it does |
|---|---|
| `/simple` | Everyday words and a small concrete example. |
| `/visual` | Labelled diagram, graph, table or spatial description. |
| `/analogy` | A familiar comparison, plus where it stops working. |
| `/steps` | Numbered steps with the rule behind each move. |
| `/deep` | First principles, assumptions, derivations and edge cases. |
| `/applied` | Starts from a realistic use case, then connects to theory. |
| `/auto` | Picks the style from your answers and changes approach when you're stuck. |

### Independent settings

| Command | What it does |
|---|---|
| `/slow` | Smaller turns and more frequent understanding checks. |
| `/fast` | Compress familiar material, keep the necessary reasoning. |
| `/normal` | Restore normal pace. |
| `/level [beginner, intermediate, advanced, exam, auto]` | Set difficulty independently of pace and style. |
| `/method [name or auto]` | Use your chosen technique or return to free choice. |

### One-time actions

| Command | What it does |
|---|---|
| `/zero` | Rebuild the idea from its simplest prerequisite. |
| `/why` | Explain why the last step works. |
| `/again` | Reteach the sticking point in a genuinely different way. |
| `/example` | Work a different example; your problem stays unsolved. |
| `/hint` | One small clue; repeat for progressively more. |
| `/check [work]` | Check your latest attempt and find the **first** error. |
| `/solve` | Full worked solution with reasons and a final check (marked assisted). |
| `/challenge` | One harder, unfamiliar application, then back to your level. |
| `/summary` | Short revision sheet: idea, when to use it, rules, a common trap, an example. |
| `/next` | Move on and record unfinished material for review. |
| `/end` | Finish the current activity, report results and return to what was paused. |

## Teacher review

`/teacher` independently verifies your entire attempt (even when the final answer is right), credits what you did correctly, then covers **every distinct error** in order using four headings:

1. **Your work**: the exact line, phrase or step, quoted accurately.
2. **What went wrong**: the broken rule or unsupported assumption, separating the original error from its consequences.
3. **Correct version**: the exact replacement beside the original.
4. **Why it works**: small numbered steps in your own values or words.

It finishes with one way to catch the main error next time and a short retry question. Compare with `/check`, which only finds the first error, and `/exam`, which delays corrections until grading.

## Mastery standard

A concept is marked **Mastered** only after you:

- explain the key idea correctly in your own words, and
- solve **two distinct questions without help**, including one unfamiliar variation.

Hinted, corrected or revealed answers are useful practice but earn no independent credit, and "I get it" is never counted as evidence.

## Repository contents

```text
.
├── SKILL.md    # the full skill definition
├── README.md   # this file
└── LICENSE     # MIT
```

## License

Released under the [MIT License](LICENSE).
