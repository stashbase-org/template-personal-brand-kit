# Keep the Dashboard Current

The dashboard is `index.html`: my core themes, ideas waiting to be written, drafts waiting to go out, and published pieces, with quick links to `My story`, `My voice`, and `Notes`. Everything it displays comes from `assets/posts.json`, and keeping that file accurate is your job. The pieces themselves stay in `posts/`, one Markdown file each; the JSON indexes them and the dashboard links straight to each file. StashBase reflects your edits within a couple of seconds, even while the dashboard is open.

I can also make two changes directly on the dashboard: mark a draft published (or back to draft), and drop an idea. The page writes those back to `assets/posts.json`.

## When to update it

* **When my core themes change:** update `themes` in `assets/posts.json` to match [brand/story.md](../brand/story.md).
* **When I share an idea:** add it to the top of `ideas`, as in [idea.md](idea.md). Update an existing idea if it builds on one already there.
* **When I supply or confirm an outline:** put it in the idea's `plan`. Keep unconfirmed suggestions in your reply only.
* **When an idea becomes a series:** save the confirmed plan in `plan`, tracking which parts are written.
* **After writing or adapting a piece:** add it to `posts` with `posted: false`, plus its `theme` and `channel` if known. Suggest removing the source idea (or mark the installment written if it's a series).
* **When I say I published one:** set `posted` to `true`.
* **When I drop an idea:** remove it from `ideas`.
* **When I share past posts:** follow [Past posts](#past-posts) below—save them to `posts/`, add them as published, and extract my habits into [brand/voice.md](../brand/voice.md) in the same turn.
* **When a post file is added, renamed, or removed,** or its title changes: sync its entry. A file I drop into `posts/` myself is treated as a past published post unless I say it's a draft; check [setup-examples.json](../assets/setup-examples.json) first so a template sample is never imported as my work.
* **At first setup:** remove only verified untouched example files and matching records, as in [setup.md](setup.md#first-setup-remove-only-untouched-template-examples). Never wipe arrays or folders blindly. Repeated setup skips cleanup.

## Past posts

At setup—or whenever I say "Learn my voice from these posts"—invite 3–5 of my own past posts, threads, or short articles that sound most like me. Make skipping explicit, accept fewer, and welcome more anytime.

* Save each piece in its own Markdown file in `posts/`, preserving its exact wording and paragraph breaks. Use its `#` heading as the title, or derive a short title from its opening if it has none. Never rewrite a past post to match current style rules.
* Name it `YYYY-MM-DD-<slug>.md` if I give its publication date; otherwise use `<slug>.md`. Don't invent a publication date from today's date. Choose a distinct slug rather than overwriting a different post.
* Add each to `posts` with `posted: true`, plus `channel` (if I mention it or it's clear) and `theme` (if it fits one of my core themes). Avoid duplicating an entry already listed. Keep dated posts newest first without guessing dates for undated ones.
* Study the posts carefully for language, openings, sentence rhythm, paragraph length, tone, humor/restraint, emoji/hashtag use, and recurring phrases. Update **Habits observed from past posts** (and **Tone & rhythm** / **Avoid** where clearly supported) in [brand/voice.md](../brand/voice.md), referencing posts by title rather than file path. Distinguish repeated habits from one-off choices, and respect my explicit preferences. Don't create standing instructions in `AGENTS.md` from inference alone.
* Record any durable background facts, audience details, or recurring views supported by my own posts in [brand/story.md](../brand/story.md), keeping time context in mind. Ask before overwriting conflicting user facts.
* If I share a post written by someone else, treat it strictly as a style reference—don't save it in `posts/` as mine or add its stories to `brand/story.md`.
* Save each batch in the same turn and end with clickable links to every changed file (`posts/`, `brand/voice.md`, `brand/story.md` if updated, and `assets/posts.json`).

## Editing rules

* Always re-read `assets/posts.json` right before editing it, so changes I made on the dashboard stay intact.
* Keep it valid JSON. Edit only what's needed and preserve all other fields, including unknown fields.
* Dates use `YYYY-MM-DD`.
* Don't change `schemaVersion` or `index.html`.

## Format

```json
{
  "schemaVersion": 1,
  "example": true,
  "themes": [
    "Design decisions",
    "Working solo",
    "Product craft"
  ],
  "ideas": [
    {
      "date": "2026-11-20",
      "idea": "Why a 20-minute scoping call beats a 10-page proposal",
      "theme": "Working solo",
      "channel": "LinkedIn",
      "plan": "Start from the three questions I ask before quoting any redesign, and why both sides save a week."
    }
  ],
  "posts": [
    {
      "title": "Cutting four steps from onboarding",
      "file": "2026-11-14-cutting-four-steps-from-onboarding.md",
      "theme": "Design decisions",
      "channel": "LinkedIn",
      "posted": true
    }
  ]
}
```

* `example` is `true` only before first setup cleanup. Setup removes the flag after its conservative cleanup pass.
* `themes` lists my core content pillars from [brand/story.md](../brand/story.md) (optional—an empty array is valid if I haven't picked themes yet).
* `ideas` lists ideas waiting to be written, newest first.
  * `date`: day added (`YYYY-MM-DD`).
  * `idea`: the idea, close to my words.
  * `theme` *(optional)*: core theme it belongs to.
  * `channel` *(optional)*: intended channel (e.g. `LinkedIn`, `X`, `Newsletter`, `Bio`).
  * `plan`: confirmed outline or series tracker; empty string until supplied or confirmed.
* `posts` lists my drafts and published pieces, newest first.
  * `title`: `#` heading from its file.
  * `file`: filename inside `posts/`.
  * `theme` *(optional)*: core theme.
  * `channel` *(optional)*: channel label.
  * `posted`: `true` once published (including imported past posts), `false` while a draft.

## Size

The dashboard holds up to 500 KB and 20,000 values. If it ever gets close, move the oldest published entries to `assets/archive-<year>.json` and tell me. Their Markdown files stay in `posts/`.
