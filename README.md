# Guided Tutor

A Claude skill that tutors you one question at a time until you can explain an idea in your own words and apply it independently. It works for any subject: maths, complex analysis, coding, electronics, English and university-level problems.

You can paste or upload a question, worksheet, screenshot, diagram or your own attempt, and every command applies to it directly.

## Install

Zip the `guided-tutor` folder (so `SKILL.md` sits inside it), then in Claude go to Settings → Customize → Skills, upload the zip and enable it.

## Start

`Tutor /start Complex analysis, beginner, 45 minutes`

Commands can be combined and read left to right, e.g. `Tutor /guided /visual /slow`.

## The 39 commands

**Session controls**
`/help` command menu · `/start [topic]` begin a topic · `/switch [topic]` change subject · `/back` restore paused work · `/progress` Mastered / Needs practice / Not yet understood / Upcoming · `/save` copyable checkpoint · `/resume [checkpoint]` continue from one

**Learning modes**
`/guided` I do, we do, you do · `/socratic` discover by questions · `/teacher [work]` review every mistake with correction and explanation · `/teachback` you teach it · `/practice` one problem at a time · `/quiz [n]` short questions with feedback · `/exam [n]` graded at the end, no help during · `/cards` flashcards · `/review` revisit weak and older concepts

**Explanation styles**
`/simple` · `/visual` · `/analogy` · `/steps` · `/deep` · `/applied` · `/auto`

**Settings**
`/slow` · `/fast` · `/normal` · `/level [beginner|intermediate|advanced|exam|auto]` · `/method [name|auto]`

**One-time actions**
`/zero` rebuild from prerequisites · `/why` · `/again` reteach differently · `/example` · `/hint` · `/check [work]` first error only · `/solve` full worked solution · `/challenge` · `/summary` · `/next` · `/end`

## Teacher review

`/teacher` finds every distinct error and gives, for each: **Your work**, **What went wrong**, **Correct version**, **Why it works**. It ends with a way to catch the error next time and a short retry question. `/check` covers only the first error; `/exam` withholds corrections until grading.

## Mastery

A concept counts as Mastered only after you explain the key idea correctly and solve two distinct questions without help, one an unfamiliar variation. Hinted or revealed answers earn no independent credit.
