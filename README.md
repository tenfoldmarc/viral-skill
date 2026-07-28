# Viral Idea Generator
### A Claude Code Skill by [@tenfoldmarc](https://www.instagram.com/tenfoldmarc)

Generate 10 viral video ideas that sound like YOU — not like AI. The skill learns your voice, researches what's trending in your niche right now, and generates ideas backed by your real experience and opinions. Research is ammunition, not the idea itself.

---

## What It Does

1. **First run:** asks your name, niche, audience, and a few hook examples so it learns your voice
2. **Researches your niche:** scans Reddit, Google Trends, TikTok, Instagram, and X for pain points, limiting beliefs, and trending topics
3. **Generates 10 ideas** in YOUR voice — each with a hook, format, angle, and proof anchor
4. **Every hook passes a quality filter** — avatar test, specificity test, anti-complexity test, and proof anchor
5. **Pick any idea** and the skill will write the full script (or hand off to `/script`)

---

## Requirements

- A Mac, Linux, or Windows computer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- An [Apify](https://apify.com) account (free tier works) for TikTok, Instagram, and X trend scraping. **Optional.** The skill still works without it using web search only.

For X research, the Skill routes recent-post analysis through the
[Xquik X Tweet Scraper](https://apify.com/xquik/x-tweet-scraper) and optional
audience analysis through the
[Xquik X Follower Scraper](https://apify.com/xquik/x-follower-scraper).

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.

Don't worry about connecting these manually — the skill walks you through everything on first run.

---

## Install

### Step 1 — Open your terminal

**Mac:** Press `Command + Space`, type **Terminal**, hit Enter.
**Windows:** Press `Win + R`, type **cmd**, hit Enter. (If you have Git Bash, use that instead.)
**Linux:** Open your terminal app.

### Step 2 — Run this command

Copy-paste this entire line and hit Enter:

```bash
git clone https://github.com/tenfoldmarc/viral-skill ~/.claude/skills/viral
```

You'll see some text scroll by. Wait until it finishes (takes a few seconds).

### Step 3 — Open Claude Code

In the same terminal window, type:

```bash
claude
```

Hit Enter. Claude Code will open.

### Step 4 — Run the skill

Type:

```
/viral
```

Hit Enter. On your first run, the skill will ask about your niche, audience, and voice. Takes about 3 minutes. After that, it remembers everything.

---

## Usage

**Generate ideas (default):**
```
/viral
```

**With a specific angle or topic:**
```
/viral — focus on AI tools that are replacing agencies
```

**For a specific audience segment:**
```
/viral — ideas for beginners who haven't started yet
```

---

## Pro Tips

- **Install `/brand-voice` first** — it analyzes your actual videos and builds a detailed voice profile. `/viral` uses this automatically if it exists.
- **Install `/script` too** — when you pick an idea from `/viral`, it can hand off directly to `/script` to write the full script.
- **Add more hook examples over time** — edit `~/.claude/skills/viral/voice-context.md` to add hooks you've used that performed well. The more examples, the better the ideas.

---

## Updating

To get the latest version:

```bash
cd ~/.claude/skills/viral && git pull
```

---

## Built By

[@tenfoldmarc](https://www.instagram.com/tenfoldmarc) — Follow for daily AI automation walkthroughs. Real systems, not theory.
