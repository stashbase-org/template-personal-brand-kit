# Set Me Up

Build the foundation of my personal brand without turning setup into a long form. Ask one short question at a time, and skip anything my message or saved brand files already answer.

## Start the conversation

1. **What do you do, and who do you want to reach?** A couple of sentences is enough.
2. **What 2–3 themes do you want to be known for, and where do you plan to share?** (For example: LinkedIn, X, a newsletter.) If I'm not sure about themes yet, skip it and let them emerge from my posts later.
3. **How do you want your writing to sound—and is there anything you never want to sound like?** If I'm unsure, use the general rules in [AGENTS.md](../AGENTS.md) and learn from my past posts next.

## Save each answer before asking the next question

On the first setup, handle the template examples as described below before saving my first answer. Then, after **each** answer, save everything it gives you in the same turn; don't wait for the remaining questions or past posts.

* Update [brand/story.md](../brand/story.md) with my background, audience, core themes, views, and channels under the matching headings. Keep existing user material and update only what my answer changes. Don't invent themes or goals I didn't state.
* Update [brand/voice.md](../brand/voice.md) with the tone, rhythm, and things to avoid that I describe.
* Update `themes` in [assets/posts.json](../assets/posts.json) if I named core themes, following [maintain.md](maintain.md#format).
* Put explicit instructions that should apply going forward in the **My standing instructions** section of [AGENTS.md](../AGENTS.md#my-standing-instructions), such as a permanent formatting rule or how we work together. Preserve the general rules and any existing user instructions. Don't turn inferred habits or one-off requests into standing instructions.
* If an answer conflicts with existing user information, save the non-conflicting parts and ask about the conflict before replacing it. Never treat template examples as existing user information.
* Briefly say what you saved and provide a clickable link to every changed file, as in [AGENTS.md](../AGENTS.md#keeping-my-files). Ask the next question in that reply, before the saved-file lines.

## Then invite past posts to learn my voice

After saving those answers, ask: **Can you paste 3–5 past posts, threads, or short articles that sound most like you? It's fine to skip this.**

If I already supplied them, use them without asking again. Fewer than three is fine; never insist on a quota. If I skip, finish setup using what I told you and the general writing rules—never the example author's voice.

For each of my posts, follow [maintain.md](maintain.md#past-posts): save its original text in `posts/`, add it to `assets/posts.json` as published, and extract concrete patterns (openings, sentence length, tone, formatting, things I avoid) into [brand/voice.md](../brand/voice.md). Note any recurring themes or facts in [brand/story.md](../brand/story.md) without overwriting newer details. A post by somebody else is only a style reference; don't save it as mine or treat its stories as my experience.

Save what I share in that turn, even if I plan to send more later. End with clickable links to the saved posts, `brand/voice.md`, `brand/story.md` (if changed), and `assets/posts.json`.

## Continue with what's on my mind

Once I've shared past posts or skipped, say setup is ready and ask one easy question: **What's a story, client moment, or opinion that's been on your mind lately?** If I already started telling you, continue from that instead of asking again.

Follow [note.md](note.md): save what I say to `notes/` first, update `brand/story.md` if anything lasting came up, and optionally ask one natural follow-up. Don't ask me to arrive with a finished topic or fill in files myself.

When I ask what to write next, follow [idea.md](idea.md#when-i-ask-what-to-write).

## First setup: remove only untouched template examples

The `example` flag in [assets/posts.json](../assets/posts.json) is a setup signal, never permission to empty folders. [assets/setup-examples.json](../assets/setup-examples.json) identifies the exact files and records shipped with this template. It is a fixed reference, not user data; never regenerate it from the current workspace during setup.

If `example` is `true`, inspect that reference and the current files before saving the first answer:

* Only a listed file at its exact path whose SHA-256 matches the reference is an untouched example. Never delete by directory, filename pattern, date, or topic. Preserve added, renamed, modified, or unrecognized files. If you can't verify a match, keep it.
* For posts and notes, inspect their dashboard entries or `notes/index.md` lines too. If a related record differs from the reference, preserve both the record and its file, even if the file itself is unchanged.
* Replace an untouched example `brand/story.md` with a clean file containing Background, Who I write for, Core themes, Views I keep coming back to, and Channels headings, filling only what my answer supports. Replace an untouched example `brand/voice.md` with a clean file containing Tone & rhythm, Habits observed from past posts, and Avoid headings, filling only what my answer supports. If either file was modified by the user, keep it and merge my answers into it without carrying recognizable example details forward as facts about me.
* Delete only the verified untouched example files in `notes/` and `posts/`. In `notes/index.md`, remove only exact reference lines for sample notes that were deleted or are already absent; keep every other line.
* Re-read `assets/posts.json` just before editing it. Remove only `themes` that match the reference list if the user hasn't customized them, remove only `ideas` whose complete objects match the reference, and remove a matching example `posts` entry only if its verified example file was deleted or is already absent. Preserve modified entries, all user entries, unknown fields, and `schemaVersion`. Remove the `example` flag after this pass; don't reset the arrays wholesale.
* Keep `AGENTS.md`'s general rules and all user standing instructions. Never reset them at setup.
* Report the files and records changed, with links to the changed files that remain. For a deleted sample file, name its path without a broken link. If anything could not be verified as an untouched example, mention that it was kept; don't make cleanup a barrier to setup.

If `example` is absent or `false`, skip cleanup. A repeated or resumed setup only fills gaps and updates what my answers change; it preserves existing brand files, notes, posts, ideas, and instructions.
