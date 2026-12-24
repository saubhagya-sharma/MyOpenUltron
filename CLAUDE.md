# CLAUDE.md — MyOpenUltron project brief

This repo is my personal fork of Open Ultron (codeWithNitish01/OpenUltron), itself built on
Stanford's OpenJarvis. I'm customising it into my own college assistant. Read this before
doing anything in the repo.

## Who I am
- MSc Data Analytics student at the University of Galway. Semester 2 starts **11 January 2027**.
- Data engineer by background (Python, PySpark, Azure, SQL). Comfortable with Python, VS Code,
  Azure app registrations. New to AI/LLM tooling, so explain AI-specific steps briefly.
- I'm a busy student: the assistant exists to take mundane tasks off my plate.

## My machine
- ASUS TUF Gaming A15 (FA506NCG), Windows 11 Home, 64-bit
- AMD Ryzen 7 7445HS, 16 GB RAM, ~127 GB free storage
- NVIDIA RTX 3050 Laptop GPU, **4 GB VRAM** (plus AMD Radeon 740M iGPU)
- Phone: Android (the Ultron Android app is optional and NOT in scope yet)

## Decisions already made (don't revisit unless asked)
- **Keep the name "Ultron".** Don't rename anything. UI polish is welcome later, renaming isn't.
- **Fully local.** Use the "Local only: Ollama on this PC, no cloud" setup. Do NOT set up
  OmniRoute, NVIDIA, OpenRouter, Gemini or any cloud key. My emails must not leave the laptop.
  If a feature only works with a cloud model, tell me and let me decide.
- **Models:** 4 GB VRAM is the hard limit. A small model (~2–4B) for everyday chat and commands;
  an ~8B model is acceptable for slow, unattended jobs (the 6 AM briefing, email summaries).
- **Pilot stays.** I want it, but point out where a local model makes it unreliable.
  Pilot's default model is cloud (`ULTRON_PILOT_MODEL`): it must be pointed at a local model.
- **Wake word "Ultron"** is fine. A hotkey is fine as a backup.
- **Phone access via Telegram** (already built in). Restrict it to my own chat ID.
- **Google Calendar is the single source of truth.** My Canvas assignment calendar is already
  subscribed in Google Calendar (read-only, never write to it).

## Already in the codebase (verify, don't rebuild)
Local mode via Ollama, wake word + offline STT + TTS, Voice ID, typed chat, morning brief,
Google Calendar read/add, Gmail read/draft (one account, never sends), Telegram with voice
notes, Pilot (approval-gated), reminders, weather/news/web search, memory, PC controls,
local "what's on my screen", Outlook connector (IMAP + app password).

## What we're adding, in priority order
1. **Get it running** on my laptop in local-only mode, with Gmail (primary), Calendar, Telegram.
2. **Trim** what I don't use so less can break: self-dev mode (`server/self_dev.py`),
   bug-bounty tools (`server/bugbounty.py`), unused messaging channels. Disable via config
   where possible rather than deleting, to keep merging from upstream easy.
3. **Multiple Gmail accounts (4).** Each labelled, summarised separately on request
   ("summarise my primary Gmail", "summarise all my Gmails"). **Last 24 hours only.**
4. **Calendar: confirm before adding.** Ultron suggests events and waits for my "yes".
   Not every event is worth adding, so it should say why it thinks one is.
5. **Clash detection in code, not by the model.** Before proposing an event, check overlaps
   deterministically; the model only explains the clash and suggests options.
6. **Student profile / priorities.** Lecture times, assignment deadlines and lecturer/Canvas
   emails matter most; promotions and newsletters don't.
7. **6 AM morning briefing** (Europe/Dublin time): today's classes, upcoming deadlines,
   important emails from the last 24h. Delivered via Telegram (and spoken if the PC is awake).
8. **College Outlook (stretch goal).** It's a University of Galway Microsoft 365 account.
   Forwarding is disabled, and IMAP app passwords are very likely blocked. Next step: test
   Microsoft Graph with my own app registration (delegated, Mail.Read) and see if the
   university tenant asks for admin approval. If blocked, discuss fallbacks with me first.
9. **Semester 2 timetable import** from an Excel file I'll get later → recurring Google
   Calendar events (confirm before writing).
10. **UI polish** (frontend/ is React) only if time allows.

## Timeline
- By ~28 Dec: running locally; Gmail + Calendar + Telegram connected; extras trimmed.
- By ~3 Jan: multi-Gmail, confirm + clash detection, student profile, 6 AM briefing.
- By ~8 Jan: Outlook / Graph test, buffer for fixes.
- 9–10 Jan: UI polish, full "college morning" dry run.

## How to work with me
- **Explain before running anything that installs, deletes, or touches my accounts.**
  Read any install script before running it.
- Keep email **read-only**. Nothing sends, deletes or archives mail.
- Never weaken the existing approval gates, owner-voice checks or secret redaction.
- Work on a branch per feature, small commits, and tell me what to test. I push to GitHub myself.
- Keep changes upstream-friendly: prefer config, new modules and small patches over rewrites.
- Ask me when a requirement is unclear. I'd rather answer a question than undo a guess.
