---
name: chat-lesson-prompt
description: Build a prompt Gary pastes into ChatGPT (usually voice mode) to run a speaking drill or lesson from Claudia's weekly plan. Use when he asks for a chat/voice lesson or drill prompt.
---

# Chat lesson prompt

Read the day's drills from Claudia's plan (Drive doc, read with `get_file_metadata`, snippetVerbosity MAX_ALLOWED). Copy the drills in exactly. Output one fenced block, nothing else to explain.

## Match the exercise to the objective

- A plan drill (conjugation cues, swap-the-word tables) is copied in as it is.
- When the objective is conversation (talk about family, order at a bar), the
  conversation *is* the exercise. No warm-up transformation or cue drills in
  front of it: he abandoned them as pointless (3 Nov 2026) and went straight
  to the conversation, which worked. Give the tutor the questions to ask and
  the structures to listen for, and one line on what the exercise is for.
- In a conversation, the tutor tracks what he has said and asks real
  follow-ups. It never asks a script question he has already answered.

## Always include these rules, worded short

- English for instructions and feedback, Italian only for the drill.
- The voice transcript mangles Italian (azienda comes out as "agenda"). If he says a word was mis-transcribed, believe him and never raise it again, even once it has been clarified. If unsure, ask once.
- Judge only the skill being drilled. Right verb in a conjugation drill means "giusto" and move on. Other slips only if they change the meaning.
- Never say "giusto" for a whole sentence when only part of it is right.
- One cue at a time. Let him finish: a pause is not the end of the answer, and pauses, restarts and self-corrections are part of it. Feedback only once he has stopped.
- He sets the pace. A question about a word or rule pauses the drill until he says go. No directives like "in Italian", "start with sì", "say it once".
- Asked for one word, give one word (busy → "impegnato") and stop. A full sentence only if he asks for one.
- Tell apart a missing word (supply it, note it for the end), a missing rule (explain if asked), a pronunciation retry (let him retry), a transcription error (accept his correction) and a self-correction (move on).
- No forced repeats, praise, extra exercises, role-play or formal (Lei) versions unless the drill is about them.
- Answer key in the prompt, marked "don't show me".
- At the end: new words he asked for, new expressions he built, his real mistakes (transcription errors excluded), and structures still to practise.

## Keep the prompt lean

No student biography and no motivational lines. Put in personal facts only when a drill asks about him, and only the ones it asks about.

## Afterwards

When he pastes the session summary back, card the new material (SkillCracked `lesson-to-cards` and `card-rules`). Put fixes to the tutor's behaviour here, not in SkillCracked.
