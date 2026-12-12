[← Back to portfolio](../README.md) · Built & Shipped

# Plural

**Agentic Voice · Guardrails · Human Consent · Hackathon Build**

▶ **[Watch the demo video](https://youtu.be/qvPU-Giw9rY)**

*You can't be at every event. Your persona can.* Plural is an AI persona that attends the events you can't make, holds six conversations at once, finds the people worth meeting, and brings back a one-minute call — while you stay in control of every memory and every meeting. Built in a day for **JustBuildLah Singapore** (December 2026) on Gemini and Google Cloud.

## The Problem
In Singapore there is now an AI event almost every week — sometimes three on the same day. Anyone with a day job and a family misses most of them, and even at the ones they attend, they can talk to only one person at a time. The useful conversations are the ones that never happen.

The obvious fix — an agent that networks for you — is also an obvious risk. It could pretend to be you, promise things on your behalf, share your contact details, or remember things nobody said.

## What I Built
A live web demo that tells the story in five steps: too many events, your persona goes, it finds who you should meet, a one-minute call, and you both say yes.

- **Six conversations at once, planned by code.** The planner is a directed acyclic graph (DAG) in code; it picks every step, and Gemini only writes the line. The page shows the live plan graph, so visitors can watch each turn, check and decision happen.
- **A two-stage guardian on every line.** Instant code rules run first — phone numbers, email addresses, links, and words such as "booked" or "confirmed", in English and Hindi. Then **Gemini Decision 1** checks the meaning and blocks at a score of 0.8 or higher. The model can add a block but never remove one. A "Test guardian" button lets visitors try any line live.
- **One fast judgement model for every decision.** Gemini Decision 1 answers all the questions about a line in a single request, in about 0.3 seconds: *is it safe?*, *is it worth remembering?*, and *how well does this person fit so far?* After the conversations, it picks the exact line that decided each match, so every recommendation shows its evidence.
- **Safe live voice.** On the voice call, each spoken clause is held on the server until the guardian clears its transcript (0.5-second time limit), so no blocked word is ever heard. If a clause is blocked, playback stops and the reason is shown.
- **Mixed-language understanding.** The visitor can speak English and Hindi in one sentence; the persona understands and replies in English.
- **Memory that cannot be invented.** The memory card stores the exact words spoken, with their source line. A note is saved automatically only above a 0.9 score and only if it is not sensitive; otherwise it waits for the visitor to tap **Keep**. "That's wrong" corrects a note.
- **People decide.** A persona says what it is in its first words and never claims to be human. It never books or promises anything. A meeting needs two yeses; only then does the calendar invite unlock, pre-filled with the call's discussion points and action items.
- **Honest about the model.** Only one module talks to Gemini, so the model bar along the bottom of every screen always shows which model was actually used — including the automatic fallback from one live-voice model to another.
- **Built to survive a live demo.** One instance on Cloud Run, per-visitor state in memory, run limits per visitor and per day, automatic fallback from voice to text, and a labelled recorded run if the model fails.

## Which model does what

| Job | Model |
|---|---|
| Writes the six conversations and the call summary | Gemini 4 Hydrogen |
| Runs the live voice call, mixed languages and interruptions | Gemini 4 Live (automatic fallback: Gemini 3.8 Live) |
| Safety check on every line (after the code rules) | **Gemini Decision 1** |
| Worth remembering? — what goes on the memory card | **Gemini Decision 1** |
| Live fit score for each person | **Gemini Decision 1** |
| Picks the line that decided each match | **Gemini Decision 1** |

**Stack:** Python · FastAPI (HTTP, server-sent events, WebSockets) · Gemini 4 Hydrogen · Gemini 4 Live · Gemini Decision 1 · Google Cloud Run · plain HTML, CSS and JavaScript

<p align="center"><img src="../images/shipped-plural.png" alt="Plural architecture" width="860"></p>

---

← [InsideEdge](insidedge.md) · [Home](../README.md)
