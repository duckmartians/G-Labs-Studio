# G-Labs Studio: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/g-labs-studio](https://duckspace.net/en/g-labs-studio/)

---

## Sign in &amp; pick a plan

**Sign in to get started.** Open the app, sign in with Google, and pick a plan. Plans (**BASIC / PLUS / MAX**) unlock different tools and models; you can buy one from inside the app. One account runs on **one machine at a time** - signing in elsewhere signs the previous machine out. The badge at the bottom-left of the sidebar shows your current tier. Need **several devices at once**? You can buy a **Team** plan (the price scales with the number of extra devices you add).

> **Just switched from the old version?** The new version does **not** carry your accounts over. You'll need to **sign in to all your accounts again** (Google/Flow, ChatGPT, Meta…) in the new G-Labs Studio.

The app **updates itself**: it checks GitHub Releases on launch and can download and install the new version from inside the app.

---

## First run

1. **Open the app and sign in with Google.** The tier badge (bottom-left: **BASIC / PLUS / MAX**) confirms your plan.
2. **Connect accounts for the tools you'll use** (**Settings** → the matching accounts tab):
   - **Flow Accounts** → Flow Image / Flow Video
   - **Google Accounts** → **Google Vids** and **Google Pics** (both pages share these Google accounts; each account is switched on separately for Vids video and for Pics images)
   - **ChatGPT Account** → GPT Image
   - **Vibes Account** → Meta Vibes
   - **Grok Account** → no account store: this tab walks you through installing the **Auth Helper** browser extension, then Grok runs through your signed-in `grok.com` tab in Chrome

   Each accounts tab shows **"Active: N accounts"** in its title bar so you know how many are usable.
3. **Pick a page from the left sidebar** and start generating. Every generation page follows the same rhythm: type or import prompts on the left, they land in a **table** on the right, then hit **Run**.

Every page header carries a live **status strip** - *Running · Queued · Done · Failed · Accounts* - so you see the whole batch at a glance. Click **Queued** to open the queue manager, click **Accounts** to jump to account settings.

---

## Features

![G-Labs Studio](screenshots/en/flow-image.webp)

- **Every major generator, one app** - Google Flow (image + video), Google Vids, Google Pics, GPT Image, Meta Vibes, Meta Muse, Dreamina and Grok, each on its own page with the models and ratios that provider supports.
- **Built for batches** - paste a prompt list (one per line) or import `.txt`/Excel; each prompt becomes a row. Reference images auto-match by file name. Run the whole list with the number of parallel threads you choose.
- **Add first, run when ready** - rows go into a queue; **Run / Pause / Stop** are separate. Nothing starts until you say so, and the queue manager lets you reorder and inspect.
- **Automatic Gemini ✦ logo removal** - Google Pics images and Google Vids videos are cleaned right after download (turn on **Show Gemini logo** to keep it). Files without the logo are left untouched.
- **Character library** - save a character once (reference image + voice + notes) and call it with `@name` in Flow Image, Flow Video and Google Vids prompts to keep scenes consistent.
- **Workflow (node graph)** - wire nodes into a pipeline: prompt → image → video → extract the last frame → next video, plus a **Merge Video** node that joins two clips with a transition.
- **Video Tools** - timeline video editing, subtitle-synced image slideshows, video splitting, frame extraction and video logo removal, right inside the app.
- **Image Upscaler** on your own machine and **MCP & REST API** for automation.
- **Resilient** - results are verified and auto-saved; sessions are restored; failed rows retry.
- **Reporting built in** - a **Report** button on every generation page reports inappropriate AI-generated images or videos, and **Report a bug** on the Logs tab sends recent logs to the team.
- **Light / Dark theme**, tier-aware UI, and **16 languages**.

---

## Pages

### 🖼 Flow Image - Google Flow image generation

![Flow Image](screenshots/en/flow-image.webp)

Batch-generate images with **Nano Banana 3 / 2.1 / 2 Lite**. Pick the model, aspect ratio and resolution (**1K / 2K / 4K** - 2K/4K use the model's upscaler), set how many rows run at once and the delay between them. Paste prompts (or import a file), attach reference images per row (drop a folder and they auto-match by file name), and use `@name` to pull in a character. The **Show Veo / Gemini logo** switch (off by default) is shared with the Flow Video page. **Run** sends the whole list to the queue. 14 aspect ratios are available, from 8:1 to 1:8 (including 21:9, 3:2, 5:4, 4:5, 2:3).

### 🎬 Flow Video - Veo &amp; Omni Flash

![Flow Video](screenshots/en/flow-video.webp)

Three tabs: **Text / Frame → Video** (a text prompt, or start/end frames), **Image / Video Ingredients → Video** (reference images or a reference video) and **Scene Chain → Video**. Models: **Veo 3.1 Fast / Lite / Quality** and **Omni Flash**. Choose aspect ratio, upscale (720p / 1080p / 4K) and seed. Hover the **?** on the tab bar for a plain-language explanation of frames vs. ingredients.

### 📽 Google Vids

![Google Vids](screenshots/en/vids.webp)

Make videos with your Google account in three tabs: **Text → Video**, **Image → Video** (one opening image) and **Components → Video** (up to 3 component images). Choose landscape/portrait, 720p / 1080p and a 3-10 second duration - or put a tag like `[4s]` in the prompt to give each row its own length. Finished videos can be upscaled to 1080p straight from the table. Each account has a quota measured in seconds of video; add more accounts to run faster. The Gemini ✦ logo on downloaded videos (720p / 1080p) is removed automatically unless you turn on **Show Gemini logo**.

### 🖼 Google Pics

![Google Pics](screenshots/en/pics.webp)

Two tabs: **Text → Image** and **Image → Image** with **up to 14 reference images** (characters, objects, scenes, style). Each run Google returns 3-9 images; **Keep images per run** decides how many to keep (1-4 or all). 10 aspect ratios, including 21:9, 3:2 and 5:4. Every run costs 1 Google Pics run whatever the number of images; a prompt refused by the content policy costs nothing. Pics shares the **Google Accounts** with Google Vids.

**Automatic Gemini ✦ logo removal:** downloaded Pics images have the ✦ mark in the bottom-right corner removed right after download, using a logo map measured specifically for Google Pics - the logo blend is reversed, so the original texture under it is restored instead of blurred. Images where no logo is detected are left as they are. To keep the logo, turn on **Show Gemini logo**.

### ✨ GPT Image - OpenAI

![GPT Image](screenshots/en/gpt-image.webp)

Generate with OpenAI **GPT Image** using your ChatGPT account, with up to 5 reference images. Choose the ratio (10 options including 21:9, 4:5 and **custom** - where you write the ratio in the prompt), quality, prompt mode, reasoning level and web search.

### 🎨 Meta Vibes

![Meta Vibes](screenshots/en/vibes.webp)

Create images and videos on Meta Vibes in four tabs: **Text → Image**, **Text → Video**, **Image → Image** (character / scene / style images) and **Image → Video** (start / end frame). Queued and downloaded automatically.

### 🤖 Grok Imagen

![Grok Imagen](screenshots/en/grok.webp)

Text → Image, Image → Image, Text → Video and Image → Video through Grok Imagine (your signed-in `grok.com` tab, via the Auth Helper extension). Images come in **8 aspect ratios** (including 4:3, 21:9, 5:2); videos render at **480p / 720p / 1080p**. Image → Video has two modes: **First frame** (the image opens the clip) and **Reference images** (up to 14 guide images).

### 🌙 Dreamina

![Dreamina](screenshots/en/dreamina.webp)

Batch-generate images and videos on Dreamina with your own accounts - three tabs (Text | Image → Image, Text | Image → Video, Components → Video), with support for Dreamina's Unlimited runs.

### 🪄 Meta Muse

![Meta Muse](screenshots/en/muse.webp)

Batch-generate images and videos on Meta Muse with your own accounts, in the same queue-based table as the other pages.

### 👤 Characters

![Characters](screenshots/en/characters.webp)

Build a reusable cast: a reference image, a voice (one of Flow's preset voices, with an optional delivery description), and notes on look/personality. Tag them with `@name` in Flow Image, Flow Video and Google Vids prompts and the generation keeps that identity (the voice is used by Flow Video only; Google Vids uses the image).

### 🔗 Workflow

![Workflow](screenshots/en/workflow.webp)

A visual node canvas. Right-click a node's socket and the menu offers only the nodes that fit - pick one and it wires itself in. There are nodes for Flow Image, Flow Video, Grok, Meta and GPT Image. Chain prompt → image → video → **Extract Frame** → next video, and use **Merge Video** to join two clips (trim each end, pick a transition). Save/load the whole graph as a `.json` file (format: [`WORKFLOW_JSON_SPEC.md`](../WORKFLOW_JSON_SPEC.md)); **Run Flow** executes it end-to-end.

### 🎞 Video Tools

Five tabs on one page:

**Video Edit** - a timeline for video, SRT subtitles and audio: cut, split, reorder, auto-fit, then export one finished video.

![Video Edit](screenshots/en/vt-video.webp)

**Image slideshow matching subtitle file** - load images and an `.srt` file; each image matches a subtitle line automatically, with motion effects, overlays and subtitle styling.

![Image slideshow matching subtitle file](screenshots/en/vt-slideshow.webp)

**Split video into segments** - by number of parts, fixed or random length, a list of timestamps or a list of A-B ranges; one file or a whole batch, GPU-accelerated when available.

![Split video into segments](screenshots/en/vt-slicer.webp)

**Extract frames from video** - by total count, time interval, frame interval or motion; one file or an entire folder.

![Extract frames from video](screenshots/en/vt-extractor.webp)

**Remove video logo** - removes the ✦ logo from Google Vids videos at 720p and 1080p (landscape or portrait), with a before/after preview in the app. Videos without the logo are skipped; originals are kept and results are saved as `<name>_nologo.mp4`.

![Remove video logo](screenshots/en/vt-logo.webp)

### 🔍 Image Upscaler

![Image Upscaler](screenshots/en/upscaler.webp)

Enlarge and sharpen images right on your computer - add single images or a whole folder, pick an AI model (Real-ESRGAN, UltraSharp, Remacri…) and a 2x-8x scale, follow per-row progress and compare before/after.

### 🌐 MCP & REST API

![MCP & REST API](screenshots/en/webhook.webp)

Let AI agents and automation tools drive the app (MAX plan). **MCP:** start the server, copy the one-line prompt from the page into Claude Code, Codex, Cursor or Claude Desktop, and the agent sets itself up at `/mcp`, then creates images and videos from what you say. **REST API:** n8n, Make, Zapier or your own scripts POST jobs to `/api/image/generate`, `/api/video/generate`, `/api/grok/generate`, `/api/meta/generate`, `/api/openai/generate` or `/api/upscale/generate`, then poll `/api/status/<id>`. Full reference: [`WEBHOOK_INTEGRATION.en.md`](../WEBHOOK_INTEGRATION.en.md).
