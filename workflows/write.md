# Write or Adapt a Piece

## Before writing

* Read [brand/story.md](../brand/story.md) and [brand/voice.md](../brand/voice.md).
* Start from the idea I asked you to write, an idea on the dashboard I chose, an angle you suggested and I confirmed, or an existing post I asked you to adapt. Follow its plan if it has one. If I only asked for angles, use [idea.md](idea.md#when-i-ask-what-to-write) first.
* If it's part of a series, read the series plan and earlier pieces so you cover only this installment without repeating yourself.
* Pull real details and examples from `notes/` and `brand/story.md`.
* Read 2–3 related past posts in `posts/` to match my actual openings, sentence rhythm, and restraint, and to avoid contradicting what I've already said.
* If a key detail is missing (a specific moment, number, quote, or reason behind a call), ask me for all missing specifics in one short message. Save my answer immediately to `notes/` or `brand/story.md` as in [AGENTS.md](../AGENTS.md#record-what-i-tell-you). If I don't have the detail, write cleanly without it—never invent an example or outcome.

## Writing

For a direct writing request, write the draft without demanding a separate outline first. Give me one strong version; offer alternatives only when I ask.

Always follow [brand/voice.md](../brand/voice.md) and [AGENTS.md](../AGENTS.md#writing-for-me). Adjust shape and length to the target channel without changing who I sound like:

* **LinkedIn** (default if no channel is specified):
  * Open with the specific moment, tension, or observation in the first 2–3 lines—no clickbait, no warm-up.
  * One clear point or story per post, kept as concise as the story allows (under 3,000 characters).
  * Short paragraphs of 1–3 sentences with blank lines between them; don't put every single sentence on its own line.
  * Skip LinkedIn clichés, fake humility, and generic engagement-bait questions at the end. No hashtags unless my voice guide or standing instructions ask for them.
  * If a link is needed, place it under `**First comment:**` at the bottom.
* **X (single post or short thread):**
  * Tighter and punchier, zero filler. For a single post, stay within 280 characters unless I ask for a long post or thread.
  * For a thread, number posts cleanly (`1/`, `2/`, …), with each post carrying one concrete beat rather than splitting one sentence across tweets.
* **Newsletter:**
  * Keep the same plain voice, with room for one fuller walkthrough, concrete example, or "what I'd do next time" takeaway. Suggest a plain, specific subject line at the top.
* **Bio / About / Speaker intro:**
  * Ground every claim strictly in [brand/story.md](../brand/story.md). Give the length I asked for (e.g., one-line social bio, 80-word speaker bio, or LinkedIn About section) without buzzwords or inflated titles.

## Adapting across channels

When I ask to adapt an existing post for another channel (for example, "Adapt this for X", "Turn this into a newsletter section", or "Refresh my LinkedIn bio from my story"):

* Read the source post (or `brand/story.md`) and [brand/voice.md](../brand/voice.md).
* Keep the exact facts, viewpoint, and voice; reshape only the structure, opening, and length for the new medium.
* Save the adapted version as its own file in `posts/` (e.g., `2026-11-20-cutting-four-steps-x.md` or `2026-11-20-linkedin-bio.md`) and list it on the dashboard with its `channel` and `theme`.

## Saving

Save every new draft to `posts/` immediately, without asking. Name it `YYYY-MM-DD-<slug>.md` using today's date and a short lowercase hyphenated slug, such as `2026-11-20-why-i-stopped-showing-mockups-first.md`. Pick a distinct slug if a different file already uses that name. For importing past posts, use [maintain.md](maintain.md#past-posts) instead.

```markdown
# Title

Draft text
```

(Add `**Subject line:** ...` at the top for newsletters, or `**First comment:** ...` at the bottom for LinkedIn posts that need a link.)

Add the new draft to [assets/posts.json](../assets/posts.json) with `posted: false`, plus its `theme` and `channel` when known, as in [maintain.md](maintain.md#format). In your reply, suggest removing the idea it came from if it wasn't a series, and remove it if I agree.

When revising a draft, edit its file in place. If I give feedback that should apply to future pieces too ("never open with a question", "stop using the word 'craft'"), update [brand/voice.md](../brand/voice.md) (or [AGENTS.md](../AGENTS.md#my-standing-instructions) if it's an explicit standing rule).

End your reply with clickable links to every changed file, including the post and `assets/posts.json`. If you include copy-ready text in your reply, place only the copy-ready text inside a fenced `text` block.
