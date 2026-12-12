# Claude Research of Time Tracking Tools

I'll search for these projects now.

I found several projects that fit. They fall into three groups: apps built for this exact job, "screen memory" tools you can add time tracking to, and window-title trackers paired with an LLM.

## Built for this: screen capture → local LLM → time breakdown

**Dayflow** (macOS, MIT) is the most mature option. It's a Swift app that captures lightweight screen recordings, processes them through pluggable AI backends (local Ollama/LM Studio or cloud APIs), and maintains a local SQLite-style database of timeline events. The point is that it can tell apart "researching on YouTube" and "watching cat videos" rather than just logging which app was open. It records at 1 FPS in 15-second chunks, analyzes the footage every 15 minutes, and turns it into timeline cards. It has a weekly review and can export your timeline as Markdown for any date range. One thing to know: local inference is GPU‑heavy on Apple Silicon and will drain battery faster. For local runs the developers recommend upgrading to Qwen3VL from Settings → Providers for greatly improved quality. It has about 6.6k stars, and the latest release I found is v2.0.0 (July 2026).

**Chronometry** (macOS, Python, `pip install chronometry-ai`) captures periodic screenshots of your desktop, annotates them with a local vision model (Ollama), and generates daily digests of your work activities. Each screenshot is downscaled and sent along with macOS metadata capture (active app, window title, URL), which helps the model classify more accurately. The docs recommend qwen3-vl:8b for vision and a small Qwen text model for the digests. It's a good choice if you'd rather hack on Python than Swift.

**ScreenTracker** (Windows, Node/Next.js) is a smaller project. It captures screenshots every 5 minutes, analyzes them with local AI through Ollama vision models, and shows a time breakdown by app and category on a web dashboard. It looks like a personal project, so expect rough edges.

**FocusLens** (macOS, Swift, llama.cpp) is a menu bar app that silently captures your screen, classifies activity with a local vision model, and visualizes work patterns. It's very new and has 1 star.

## Screen-memory platforms you can add time tracking to

**screenpipe** (macOS/Windows/Linux) records your screen and audio around the clock and serves everything through a local API at http://localhost:3030. Its "pipes" are scheduled agents, and the bundled ones include time-breakdown: Where your time went, by app, project, and category plus a Toggl sync. It supports Ollama and LM Studio for fully local processing, and it captures OCR and accessibility text, so a text-only LLM is enough without a vision model. **License caveat:** it started MIT-licensed but moved to the "Screenpipe Commercial License," a source-available license. Personal use is still free, but commercial use needs a paid license. Versions released before the license change remain available under MIT.

**Pensieve** (formerly "memos"; Python, Apache-2.0) takes screenshots and indexes them with OCR, a local VLM through Ollama (minicpm-v by default), and embeddings. It's built for search rather than time allocation, so you'd need to write the categorization step yourself. Its Linux support is currently in development.

**Windrecorder** (Windows, GPL) indexes only meaningful visual changes, extracting text, browser data, and contextual information. It already includes activity statistics and timelines.

**OpenRecall** (Windows/macOS/Linux, AGPL) does local OCR plus semantic search over periodic screenshots. It's a reasonable base if you want to build your own classifier on top.

## Lighter option: ActivityWatch + LLM

ActivityWatch doesn't capture the screen. It logs window titles, URLs, and idle time, which is much cheaper to run. Its weak spot is that categorization relies on regex rules that sometimes mess up or leave some activities uncategorized. Two projects address this:
- The **activitywatch-mcp** server (auriora/activitywatch-mcp) gives an LLM full read/write access to ActivityWatch categories, so the model can propose and create category rules for you.
- A forum post describes turning raw logs into a personalized daily narrative with a local LLM, grouping activity into 1-hour buckets.

## Which to pick

- **On a Mac and want something that works out of the box:** Dayflow with Qwen3-VL through Ollama or LM Studio.
- **Want to customize or script it:** Chronometry on Mac. On any OS, screenpipe's API plus your own categorizer works too, if the license fits how you'll use it.
- **On Windows or Linux:** screenpipe, Windrecorder or OpenRecall plus your own LLM step. ActivityWatch + LLM is the most battery-friendly option on any OS.

## For Experimentation
- Dayflow looks like a good prospect given the corporate setting for an early evaluation of time tracking based on workstation activity, and the availability of Mac workstations in this setting.
