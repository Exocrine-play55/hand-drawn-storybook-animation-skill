# 🎨 hand-drawn-storybook-animation-skill - Story Animations Drawn Live in Browser

![Download Now](https://img.shields.io/badge/Download-Get%20It%20Here-FF6B6B?style=for-the-badge&logo=github&logoColor=white)

**hand-drawn-storybook-animation-skill** is a ready-made skill for Claude that turns a plain story idea into a living, animated picture book that draws itself in your web browser. Nothing is pre-recorded. Nothing is a flat video file. Every brush stroke, every ink splash, every camera pan and every musical note is generated live by code while you watch.

If you have ever wanted to make a watercolor children's book come alive, or a Chinese ink-wash legend that flows across the screen, or a cozy night-time story with soft narration, this is the toolkit for it — and you do not need to know how to program to get started.

[Download the application here](https://github.com/Exocrine-play55/hand-drawn-storybook-animation-skill)

---

## ✨ What This Actually Does

Most animation tools require you to draw hundreds of frames, or to record yourself drawing. This skill takes a different path: you describe the story, and Claude writes the script, critiques its own writing, builds a storyboard, designs the camera shots, animates the characters, adds transitions, composes a live musical score, records narration with Doubao (Volcengine) text-to-speech, and lays bilingual subtitles over the top.

The result plays back in a normal web browser. You can screenshot it mid-scene, record a 15-second clip, or export a vertical promo video for social media.

Four visual styles are already proven with this skill:

- 🖌️ **Hand-drawn watercolor picture book** — soft washes, paper texture, gentle edges
- 🏮 **Chinese ink-wash myth** — dramatic black strokes, mist, floating elements
- 🏙️ **Gongbi ink city scroll with WebGL fluid ink** — a long horizontal city panorama where the ink itself moves and bleeds
- 🌙 **Cozy night-time picture book** — warm lamps, deep blues, quiet pacing

---

## 🎬 What You Can Make With It

- A short illustrated story for a child, narrated out loud with subtitles in two languages
- A myth or legend told in ink-wash style with dramatic camera movement
- A scrolling city panorama where the ink flows like liquid
- A 15-second teaser clip to post online
- A vertical promo video shaped for phone screens
- A calm bedtime story with a generated music bed underneath

Every one of these is produced from the same pipeline, and every one of them is drawn live in the browser rather than exported as a fixed video.

---

## 🖼️ Previews

Everything shown in the preview gallery is drawn live by code in the browser. There are no pre-rendered video files and no image assets behind the scenes — the pictures you see are the code running. Higher-quality MP4 versions of the previews are kept in the `previews/` folder of the repository.

When you open the project, look for the preview section first. It is the quickest way to understand what the skill is capable of before you try anything yourself.

---

## 🚀 Getting Started

![Download Application](https://img.shields.io/badge/⬇%20Download-Visit%20Link-4ECDC4?style=for-the-badge&logo=github&logoColor=white)

Visit this link to download the application:

**https://github.com/Exocrine-play55/hand-drawn-storybook-animation-skill**

That page is the single starting point. It holds the project files, the preview material, and the guidance you need to begin.

### What you need before you start

- A Windows computer with a modern web browser installed (Chrome or Edge works best for live drawing)
- A stable internet connection, since parts of the pipeline talk to online services
- A free GitHub account, which makes downloading from the page above a one-click affair
- Access to Claude, since the skill runs inside Claude and follows its instructions
- An account for the Doubao (Volcengine) speech service if you want spoken narration and dialogue

You do not need Python, Node.js, a code editor, or any developer tooling. If you can browse the web, you can use this.

---

## 🧭 Your First Animation, Step by Step

1. **Visit the download link** shown in the section above and save the project to a folder you will remember, such as your Documents folder.
2. **Open the project page** in your browser and read the short introduction at the top. It explains what the skill expects from you.
3. **Load the skill into Claude.** The project is written as a Claude Skill, which means it is a set of instructions Claude follows. Point Claude at the skill and it will pick up the workflow automatically.
4. **Describe your story in plain words.** Something like: "A little fox gets lost in the rain and finds a lantern-lit house." One or two sentences is plenty to begin.
5. **Pick a style.** Say "watercolor picture book" for something soft, "ink-wash myth" for something dramatic, "gongbi city scroll" for the WebGL ink panorama, or "night-time picture book" for something calm.
6. **Let the pipeline run.** Claude writes the script, critiques it, turns it into a storyboard, designs the shots, and starts drawing. This takes a few minutes.
7. **Watch it in the browser.** The animation draws itself live. Keep the tab open and in focus while it plays.
8. **Capture what you like.** Use the built-in screenshot tool for a still frame, or the 15-second recorder for a short clip you can share.

---

## 🛠️ What Is Inside the Pipeline

The skill is organized as a full production line rather than a single trick.

**Script writing with self-critique.** A GPT-powered loop writes the script, then critiques its own draft, then revises. Only after that does it produce a storyboard, so weak storytelling gets caught before any drawing happens.

**Designed camera shots.** Shots are chosen deliberately — wide establishing views, slow pushes, pans across a scroll — instead of leaving the camera static.

**Character performance.** Characters move with intent: a turn of the head, a hesitation, a small gesture. This is what makes the scenes feel alive rather than mechanical.

**Transitions.** Scenes connect with wipes, ink bleeds, dissolves, and page turns that suit the chosen style.

**Generative score.** Music is produced in real time to match the mood, so there is no need to hunt for royalty-free tracks.

**Doubao narration and dialogue.** Volcengine's text-to-speech gives the story a voice, with separate lines for narration and character dialogue.

**Bilingual subtitles.** Chinese and English subtitles are laid over the animation together, timed to the narration.

**Capture tools.** In-page screenshots, 15-second recordings, and vertical promo video export are all built in.

**Verification guidance.** The skill explains how to genuinely confirm the animation ran correctly, rather than assuming it did.

---

## ✅ How to Confirm It Really Worked

A browser animation can look finished while a scene silently failed to render. The skill includes a verification routine for exactly this reason. In practice, check these things:

- The story plays from the first scene to the last without a blank stretch
- Subtitles appear in both languages and stay in sync with the voice
- Music is audible and changes mood between scenes
- Character movement is visible, not frozen
- Screenshot and recording tools both produce a file you can open

If any of these fail, note which scene it happened in and re-run that part. Most issues come from a scene that did not finish drawing before the next one started.

---

## 💡 Tips for Best Results

- **Keep the browser tab in front.** Background tabs may pause drawing and cause timing glitches.
- **Start short.** A 30-second story is much easier to get right than a three-minute one.
- **Match the style to the story.** Ink-wash suits myths and legends; watercolor suits gentle everyday tales.
- **Write dialogue in short lines.** Speech sounds more natural when each line is a sentence or two.
- **Use a wired or strong connection** for narration generation, since audio is created online.
- **Save your favourite frames** as you go — screenshots are instant and cost nothing.

---

## 🩺 Troubleshooting

**The page loads but nothing is drawn.** Refresh the page and let it sit for a few seconds. Live drawing starts after the page finishes setting up.

**The animation stutters.** Close other browser tabs and heavy applications. Live drawing uses the graphics card, and giving it room helps.

**No sound is heard.** Check your system volume first, then the browser tab's mute state. Narration also requires the speech service to be configured.

**Subtitles drift out of sync.** Shorten the dialogue lines and re-run the narration step so the timing is rebuilt.

**A download does not start.** Sign in to GitHub first, then return to the download link and try again.

---

## ❓ Frequently Asked Questions

**Do I need to know how to code?**
No. You describe the story in ordinary language and the skill handles the technical work.

**Is the animation a video file?**
No. It is drawn live in the browser by code. You can export clips and screenshots, but the animation itself is generated on the spot.

**Can I use my own drawing style?**
The four included styles are starting points. You can describe a different 2D style and the pipeline will adapt.

**Does it work on Mac?**
The instructions here are written for Windows, but the project runs in a browser, which is not tied to one operating system.

**How long does one animation take?**
A short piece usually takes a few minutes from description to finished playback, depending on length and narration.

---

Keywords: hand-drawn animation, storybook animation, claude skill, watercolor picture book, chinese ink-wash, gongbi scroll, webgl ink, browser animation, generative score, doubao tts, bilingual subtitles, vertical promo video, story-driven animation, 2d animation pipeline