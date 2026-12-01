# Personal Brand Kit

Building a personal brand gets much easier when your story, writing voice, and past work live in one place instead of scattered chat threads.

Tell the Agent who you are, drop in a few past posts that sound like you, and share observations or stories as they happen. It extracts your voice into files you can actually read and edit, helps you stay consistent across your core themes, and writes posts you can reuse across LinkedIn, X, newsletters, and your bio.

## Getting started

Open this project in StashBase and tell the Agent:

1. **"Set me up."** It asks a few short questions, one at a time: what you do, who you want to reach, the 2–3 themes you want to be known for, and how you want to sound. Each answer is saved immediately to [brand/story.md](brand/story.md) and [brand/voice.md](brand/voice.md), with clickable links so you can review or edit right away.
2. **Share 3–5 past posts to learn your voice (or skip).** Paste posts, threads, or short articles that feel most like you. Each goes in `posts/` as published. The Agent studies your openings, sentence rhythm, tone, and habits, and writes a clear, editable voice guide in [brand/voice.md](brand/voice.md).
3. **Share a story, observation, or idea.** Setup finishes by asking what's been on your mind lately—a client moment, an opinion you keep repeating, or a lesson from recent work. It saves the raw account in `notes/` and updates your story if anything lasting came up.
4. **"What should I write about next?"** The Agent looks across your themes, saved notes, ideas, and past posts, then suggests two or three angles with short outlines. Pick one and it writes the draft in your voice, saves it to `posts/`, and adds it to the dashboard. From there you can say **"Adapt this for X"** or **"Update my bio from my story."**

You can jump in anywhere. **"Note: …"** saves a raw observation or story. **"I have an idea: …"** adds an idea to the board. **"Learn my voice from these posts."** imports past work anytime. **"Write about …"** drafts directly from your saved context.

Open the [dashboard](index.html) to see your themes, ideas, drafts, and published pieces—with one-click links to `My story`, `My voice`, and `Notes`.

The template ships with an illustrative example: Maya Lin, an independent product designer writing about design decisions, working solo, and product craft across LinkedIn, X, and her newsletter. First setup removes only verified, untouched example files and records using [assets/setup-examples.json](assets/setup-examples.json). Anything you add or edit stays untouched. Running setup again only updates what your answers change.

## The dashboard

Everything works in Chat, and the dashboard gives you a clear view of your brand pipeline, kept current by the Agent:

* **Themes:** Your core content pillars at a glance, showing how many pieces you've written under each so you can spot what's under-covered.
* **Ideas:** Ideas waiting to be written. Click any card to view its outline; hover to drop it.
* **Drafts:** Written pieces waiting to go out, with optional theme and channel tags. Click the title to open the Markdown file.
* **Published:** What's already out, newest first, past posts included. Tick a draft's circle once you've published it, or tell the Agent.

Switch to **All posts** to see every piece in a table with its theme, channel, status, and date. Use the top buttons to open **My story** (`brand/story.md`), **My voice** (`brand/voice.md`), or **Notes** (`notes/index.md`).

## Make it yours

* **Your positioning, story, and themes** live in [brand/story.md](brand/story.md). Edit it directly or tell the Agent what changed.
* **Your writing voice and rules to avoid** live in [brand/voice.md](brand/voice.md). Whenever you tell the Agent "don't write openings like that," it updates your voice rules for future drafts.
* **Your standing instructions** live in [AGENTS.md](AGENTS.md#my-standing-instructions), alongside the general rules.
* **Your notes and stories** live in `notes/`, one file per day, indexed newest first in [notes/index.md](notes/index.md).
* **Your posts** live in `posts/`, one file per piece, named like `2026-11-14-cutting-four-steps-from-onboarding.md`.

## Files

* `AGENTS.md`: the Agent's persona, general rules, your standing instructions, the task table, and file rules.
* `CLAUDE.md`: points Claude Code to `AGENTS.md`.
* `brand/story.md`: who you are, who you reach, your core themes (pillars), and recurring views.
* `brand/voice.md`: how you write, habits learned from past posts, and what to avoid.
* `notes/`: raw stories, client moments, and observations, one file per day, with `index.md`.
* `posts/`: past posts and new drafts across channels, one file each.
* `workflows/setup.md`: setup questions, voice extraction, and safe SHA-256 example cleanup.
* `workflows/note.md`: capturing raw stories and observations without forcing them into posts yet.
* `workflows/idea.md`: saving ideas and suggesting balanced angles across your themes.
* `workflows/write.md`: drafting, revising, and adapting posts across channels or bios.
* `workflows/maintain.md`: updating `assets/posts.json`, importing past posts, and the data schema.
* `index.html`: the interactive dashboard.
* `assets/posts.json`: dashboard data (themes, ideas, and posts).
* `assets/setup-examples.json`: fixed SHA-256 reference for safely cleaning untouched template examples at first setup.
* `assets/banner.svg`: dashboard illustration banner.
