# Welcome to EDDIE

Turn your practice's recordings into edited videos. You provide the footage; EDDIE helps choose the style, adds captions and prepares a preview.

## Start in 3 steps

1. **Download and unzip.** On GitHub, choose Code → Download ZIP, then open the downloaded ZIP. Keep the extracted folder together.
2. **Open the extracted folder in your AI editing assistant.** Use an assistant that can read this folder and run local editing tools, such as Codex or Claude Code. A normal browser chat or opening GitHub alone is not enough. If you do not have a compatible assistant, have your practice's technical helper set one up first.
3. **Paste the message below.** EDDIE will check the tools, explain any missing setup and ask for your recording and where to save the result.

> Read AGENTS.md and ONBOARDING.md in this folder. Help me make my first EDDIE video. Check what is ready on this computer, explain anything missing in plain language, and recommend a style from my footage. Start with a short preview before making the full video.

**Prefer a visual guide?** Double-click `START HERE.html` in the extracted folder. It opens a guide in your browser; it does not install software or start an edit.

## What should I give EDDIE?

- Your video file, or its location on your computer.
- Where you want the edited video saved.
- Any wording, images or cuts you already want. These are optional.

You can simply say: **“Here is my video. Choose the best EDDIE style and show me a short preview.”**

A script alone is enough to plan an edit. EDDIE needs your footage to make your video. For Rapid Fire, tell it whether the questions are already recorded, asked by a nurse, or need a requested AI voice.

## Pick a style—or let EDDIE choose

| If you want… | Ask for… |
| --- | --- |
| A clean doctor-to-camera video with captions and an opening title | Captions + hook |
| Pictures illustrating what the doctor discusses | Captions + images + hook |
| Quick questions, yes/no answers or ratings out of 10 | Rapid Fire |
| A reel centered in the lower two-thirds, then full-screen commentary at 1.2× | Sync Reaction |

These four styles are part of **EDDIE MASTER EDITOR**. The charcoal title with white text and a yellow keyword stays on throughout Sync Reaction. The other modes default to a three-second title. Audio targets −14 LUFS. Direct-to-camera edits use subtle cut-ins and returns to the wider shot. New talking-head edits use high-quality original Google images in 16:9 landscape cards below the captions, with rounded corners and a soft shadow. No numbered text-card substitutes. Supplied assets and an explicit captions-only request take priority.

The four main formats are **Talking Head, Rapid Fire, Sync Reaction and Carousel**. Carousel uses your practice’s editable Canva template.

**Optional extras—only when you ask:** Landscape for horizontal videos and EDDIE INSIDER TEXT for commentary on supplied messages. EDDIE will not choose these automatically from your files. EDDIE Claude is also available for tightly cut vertical videos with centered framing and AI noise removal.

### Using EDDIE Claude in Claude Code

1. Download the ZIP, unzip it and open the folder in **Claude Code** (the Code tab of the Claude desktop app, or `claude` in Terminal inside the folder).
2. Paste this, with your own video path and hook wording:

> Read CLAUDE.md, then use EDDIE Claude to edit my raw talking-head video at /path/to/my-video.mp4. Set up any missing tools yourself. Keep the best take of every line, center my face in every shot, remove background noise and chair creaks, add white captions and the text hook "Normal Total Testosterone? / Check Your Free T", and save the finished video to /path/to/output. Verify sync and that no words are cut off, then show me.

3. The first run installs its editing tools into the folder and downloads a speech-recognition model (a few minutes, one time). After that, each edit of a 5-minute recording takes about 5 minutes. Add pictures by saying where they are and which line each should appear on.

## Your first edit

1. EDDIE checks the recording and available editing tools.
2. It recommends a style and explains the plan briefly.
3. For your first edit, ask for a 10-second preview or storyboard. Review framing, captions and images before spending time on the full export.
4. Say **“Make the full video”** when you like the preview. Give specific feedback such as “Move the captions higher” or “Move the source reel lower.”
5. EDDIE saves a new video in your chosen folder and gives you a link. Your original recording stays intact. Posting to social media is a separate request and needs your connected account.

If you already know what you want, you can request a full edit immediately.

## What the download includes

EDDIE is a set of reusable editing instructions and presets for an AI assistant. **The ZIP is not a standalone video editor.** Downloading it does not automatically launch a welcome chat, install editing tools or connect your social accounts.

Your assistant checks for video inspection/export tools, transcription and caption rendering before editing. Some computers need one-time setup. EDDIE should explain the exact missing step; do not paste passwords or API keys into a public GitHub issue. Your AI assistant or optional services may have their own costs; this download includes no account credits.

## Stuck?

- **“EDDIE isn't recognized.”** Ask: “Read `.agents/skills/eddie/SKILL.md` in this folder and follow it for my video.” Claude Code can use the matching `.claude/skills/eddie/SKILL.md`.
- **The assistant cannot see my video.** Attach it using your assistant's file picker or give it the correct local path and grant access when prompted.
- **An editing tool is missing.** Ask: “Tell me exactly what needs installing for this edit and help me set it up.” For EDDIE Claude, ask: “Run scripts/setup_eddie_claude.sh for me.”
- **Only have a script?** Ask for the style recommendation and recording plan first.

Keep recordings, transcripts and exports in private project folders, not in the public GitHub repository. Use footage your practice is authorized to edit and share.
