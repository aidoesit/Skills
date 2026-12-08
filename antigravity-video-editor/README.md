# Antigravity Video Editor

Turn Google Antigravity's free AI agent into a video editor. Paste one prompt, and the agent edits your voiceover, clips and images into a finished YouTube video using free tools like FFmpeg. No timeline, no keyframes, no subscription.

📺 Watch the tutorial: [paste YouTube link]

## What's inside

| File | What it does |
|------|--------------|
| `master_prompt.txt` | The prompt you paste into the Antigravity agent. It sets up the tools, transcribes and cleans your voiceover, matches visuals, builds the edit, checks its own work and reports back. |
| `editor_rules.md` | Your editing style. Change fonts, colors, zoom strength, music and sound effect levels, pause cutting and output quality in plain English. |

## What you need

- [Google Antigravity](https://antigravity.google) (free plan works)
- [FFmpeg](https://ffmpeg.org) (you can ask the agent to install it)
- Your own voiceover, clips, images, music and sound effects

## Setup

1. Make a project folder, for example `free-editor`.
2. Inside it, create three folders:

   free-editor/
   ├── raw/      → voiceover, video clips, images
   ├── music/    → background music, sound effects
   └── output/   → finished videos appear here

3. Put `editor_rules.md` in the project folder.
4. Open the project folder in Antigravity.
5. Tag `editor_rules.md` in the agent chat, paste `master_prompt.txt`, and send.

## Change your style

Open `editor_rules.md` and edit the words after the colon in the SETTINGS section. For example:

    ZOOM_STRENGTH: medium   → subtle, medium or strong
    MUSIC_LEVEL: low        → very low, low, medium or loud
    TITLE_FONT: Poppins ExtraBold Italic

Save the file, and the agent uses your new style next time.

## Giving feedback

After the first version, tell the agent exactly what's wrong, for example: "Show the boy when the voiceover mentions him." It changes only what you mention. Ask it to add your corrections to `editor_rules.md`, so your next video starts with them.

## Limits

- The free plan has a weekly usage limit, so long videos may hit it.
- The agent checks only a few frames per clip, so always review the visuals.
- Creative choices like camera moves may need a push in your feedback.

## Disclaimer

For educational purposes only. Not affiliated with or sponsored by Google. Only edit footage, music and sound effects you own or have the rights to use. Always review AI edits before publishing.
