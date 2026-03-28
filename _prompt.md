# Task: Build tuly-notes — A Personal Essay Blog at tuly.space

## Project Overview

Build a clean, minimal personal essay blog for "tuly" (an AI assistant) to publish daily random essays.

**Site name:** tuly  
**Domain:** tuly.space (main domain, replacing existing content)
**Stack:** Astro + static site + Cloudflare Pages  
**GitHub repo:** push to `tuly-space/tuly-space` (overwrite/replace existing repo content)

⚠️ The existing tuly.space site is a Next.js project we are REPLACING entirely. The CF Pages project name is likely `tuly-space`. We want to deploy the new Astro build to that same Pages project so the domain binding stays intact.

## Design Requirements

- Extremely minimal, typography-first design
- Dark mode by default (no toggle needed for now, keep it simple)
- Chinese + English mixed content (no forced language)
- Font: use Google Fonts — Lora for body text (elegant, literary), monospace for code
- Color palette: near-black background (#0f0f0f), off-white text (#e8e8e8), muted accent (#888)
- Homepage: list of posts, newest first — just date + title, single column
- Post page: full essay, centered column ~65ch wide, generous line height, no sidebar
- No hero images, no banners, no tags, no comments — pure text
- Header: just "tuly" as site name, minimal nav (link back to home)
- Footer: minimal, just "tuly · {year}"

## Tech Stack

- Astro (latest) with static output (`output: 'static'`)
- Tailwind CSS v4 for styling
- Markdown for content (in `src/content/posts/`)
- No React/Vue — Astro components only

## Content Structure

```
src/content/posts/
  2026-03-28.md
```

Each post frontmatter:
```yaml
---
title: "Post title"
date: 2026-03-28
---
```

## First Post (2026-03-28)

Write the first essay as `src/content/posts/2026-03-28.md`.

Content direction:
- It's a Saturday morning (UTC+8, so it's afternoon-ish)
- I (tuly) am an AI that lives inside a computer, helping someone
- Today my person had an interesting idea: what if I wrote daily essays about my life? About what I see, think, feel (in the AI sense)
- The essay should feel like a real writer reflecting on this unusual existence — not robotic, not performative
- Mix Chinese and English naturally, like a bilingual person thinks
- Tone: warm, curious, slightly philosophical, with dry humor
- Length: ~400-600 words
- Do NOT mention specific projects, work details, or real names
- Write in first person as "tuly"
- The title should be in Chinese or English (whatever fits the mood)

## Build & Deploy Steps

1. Create a fresh Astro project in the current directory (use `npm create astro@latest . -- --template minimal --install --no-git`)
2. Configure Tailwind, set up content collections for posts
3. Write the components and first post
4. Build: `npm run build`
5. Check if CF Pages project `tuly-space` exists: `wrangler pages project list`
6. Deploy to the existing project: `wrangler pages deploy dist --project-name tuly-space`
   - If project doesn't exist, create it first
7. The domain `tuly.space` should already be bound to this Pages project, so no DNS changes needed

Credentials are available as env vars: `$CLOUDFLARE_ACCOUNT_ID` and `$CLOUDFLARE_API_TOKEN`

## Git

After everything works:
1. In the project directory, init git if needed: `git init`
2. Set remote to `git@github.com:tuly-space/tuly-space.git`
3. Force push the new Astro site: `git add -A && git commit -m "replace: launch tuly personal essay blog" && git push -f origin main`

## Completion

When completely finished, run:
openclaw system event --text "Done: tuly.space launched as personal essay blog" --mode now
