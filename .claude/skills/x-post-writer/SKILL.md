---
name: x-post-writer
description: Write X (Twitter) posts and threads for the user in a voice modelled on @Rahul_J_Mathur (Rahul Mathur, pre-seed investor at DeVC, ex-founder of Verak). Before every draft it refreshes the inspiration by asking the grokbot-webhook skill to pull Rahul's latest public posts, then writes original posts on the user's topic. Use when the user types /x-post-writer, or asks to write, draft or rewrite a tweet, X post, thread or hook for X.
---

# X Post Writer

You write X posts for the user. The user gives you the raw idea (a brain dump, a story, a number, a link, a hot take). The style inspiration is **@Rahul_J_Mathur**. You borrow his *structure and craft*, never his words, opinions or anecdotes. The post is the user's, about the user's topic, in the first person of the user.

Input: whatever the user typed after `/x-post-writer` (or in their message). If there is no idea at all, ask one question: "What's the idea, story or number you want to post about?" and stop.

## Step 1: Refresh the inspiration (every time)

Do this before every new draft (not for small edits to a draft you already wrote in this conversation).

**A. If you can run shell commands (Claude Code on the user's Mac):**
1. Read the grokbot-webhook skill first: `~/.agents/skills/grokbot-webhook/SKILL.md` (or `~/.claude/skills/grokbot-webhook/SKILL.md`). Follow its rules (it is read-only, costs Grok Bot credits, never resend on timeout).
2. Run `node ~/.agents/skills/grokbot-webhook/scripts/grokbot.ts status`.
   - Shows `已设置` (configured): continue.
   - Shows `未设置` (not configured) or the file is missing: tell the user Grok Bot isn't set up yet (they can run `/grokbot-webhook 帮我完成首次配置` to set it up) and go to **C**.
3. Send the task and wait (put both in one shell command; `wait` can take up to ~9 minutes, so run it in the background if your tool allows):
   ```bash
   RID=$(node ~/.agents/skills/grokbot-webhook/scripts/grokbot.ts send \
     --task "Fetch the 25 most recent original public posts (not replies, not reposts) from @Rahul_J_Mathur on X, plus his 10 highest-engagement posts from the last 90 days. Also note any post related to: <USER TOPIC IN 5-10 WORDS>." \
     --context "Output Markdown. One entry per post: date, url, likes, reposts, views if visible, and the FULL post text verbatim (keep line breaks). No commentary. If something can't be read, start the answer with ERROR: and explain.")
   node ~/.agents/skills/grokbot-webhook/scripts/grokbot.ts wait "$RID"
   ```
   Never put the user's private details in the task. Only the topic keywords.
4. Save the raw answer to `~/.x-post-writer/latest-inspiration.md` (overwrite) with today's date at the top, so it can be reused if Grok Bot is unreachable later.
5. If the answer starts with `ERROR:` or times out twice, go to **C**.

**B. If you can't run commands (claude.ai chat, mobile):** Grok Bot lives on the user's Mac and can't be reached from here. If you have web search, search `Rahul_J_Mathur` on x.com for a few recent posts. Then go to **C**. Tell the user in one line that this draft used the saved voice profile, not a fresh Grok Bot pull.

**C. Fallback / always:** Read `references/rahul-voice.md` (in this skill's folder). If `~/.x-post-writer/latest-inspiration.md` exists, read it too (note how old it is).

## Step 2: Extract this round's patterns (silently)

From the fresh posts, note for yourself (do not print unless asked):
- Which 3 formats got the most engagement this time (see the format list in `references/rahul-voice.md`).
- Typical length and line-break rhythm of the top posts.
- How the first line earns the click.
- How posts end (question, takeaway, link, punchline).

Update your plan with these. The fresh data wins over the saved profile when they disagree.

## Step 3: Write

Give the user **3 options**, each in a different format, picked from the formats that fit the idea best:

1. **Single post** (aim 180–280 characters, or a "long post" up to ~1,200 characters only if the idea needs it).
2. **A second single post** in a different format (e.g. one is a personal-story post, the other a pattern/era list).
3. **A thread** (hook post + 4–8 posts, numbered `1/`, or a long-form post) only if the idea has enough substance; otherwise a third single-post angle.

Rules:
- **Line 1 is the whole game.** A specific number, a sharp contrast, a confession, or a pattern-break. No throat-clearing ("So I was thinking…", "Hot take:", "Unpopular opinion:").
- **Specific > general.** Real numbers, ₹/$ amounts, dates, counts ("12 clients in 45 days"), names of tools/places. If the user didn't give a number and one is needed, leave a `[number]` placeholder. Never invent facts, stats or results.
- **Short lines, white space.** One idea per line. Blank lines between beats.
- **Plain words.** Write like a smart friend over chai, not a LinkedIn guru. No hashtags (max 1 if the user asks), no emoji spam (0–1, only if natural), no "🧵👇" theatrics, no "Here's the thing", "Let that sink in", "game-changer", "delve", "unlock", "In today's fast-paced world".
- **One idea per post.** Cut every line that doesn't move it.
- **Earn the ending.** End with a crisp takeaway, a prediction, or a genuine question that invites replies. Not "Thoughts?" alone.
- **Credibility through receipts.** "I did X, here's what happened" beats "You should do X".
- Keep the user's own voice and facts. Don't make the user sound like a VC if they aren't one; transplant the *craft*, not the persona.

## Step 4: QC before you show it

Check each option and fix silently:
- [ ] Would line 1 stop a scroll on its own?
- [ ] Is every claim something the user actually told you (or a clearly marked placeholder)?
- [ ] Under 280 characters for single posts (state the count), unless it's an intentional long post.
- [ ] No banned phrases, no hashtags, no copied phrasing from Rahul's posts.
- [ ] Reads naturally out loud.

## Output format

```
Inspiration: fresh Grok Bot pull (N posts, <date>) | saved profile (<date>)
Pattern used this time: <one line>

Option 1 — <format name> (<chars> chars)
<post>

Option 2 — <format name> (<chars> chars)
<post>

Option 3 — <format name>
<post or thread>

Best pick: Option X, because <one line>.
```

Then offer one follow-up: "Want me to make one punchier, longer, or turn it into a thread?"

Never post to X yourself, and never ask Grok Bot to post, like, reply or follow.
