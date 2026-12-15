# AST Roblox Story Generator (9:16 + NVIDIA GPU)

Make **9:16 vertical Roblox-style story videos** (1080×1920 by default) for YouTube and other vertical platforms using Gemini CLI as the coding assistant and your local NVIDIA GPU for 3D rendering.

- Blocky game-world characters with lip-sync, walking people, cars, word captions, music and sound effects
- Long-form stories with a hook, escalating plot, scene changes, climax and ending
- Local Three.js/Chromium rendering requires an NVIDIA GPU in this edition
- Gemini CLI operates the project; Gemini cloud services do not run on your laptop GPU
- FFmpeg uses NVIDIA NVENC when available; otherwise encoding is CPU-based

By Grow With AST (Abhijeet Tomar). Built on the MIT-licensed roblox-shorts kit (see [LICENSE](LICENSE)).

---

## Quick start with Gemini CLI

1. Extract this ZIP on your Windows PC.
2. Open the extracted `ast-roblox-shorts-main` folder in a terminal.
3. Start Gemini CLI in that folder and paste the contents of `GEMINI_LONGFORM_PROMPT.txt` (or simply say: `Read SKILL.md and LONGFORM_SCRIPT_GUIDE.md completely, then set up this project and make me an 8-minute 9:16 vertical Roblox story video.`).
4. Gemini CLI will use the included `template/` renderer. Do not clone the original Shorts repository over this modified folder.

The first setup installs Node.js dependencies, Chromium and FFmpeg as needed. The actual 3D rendering runs locally and requires the NVIDIA GPU to be detected. Gemini cloud generation is not local GPU rendering.

## How it works (the short version)

This repo is an **AI skill**: a folder with a `SKILL.md` file that tells your AI assistant how to run the whole workflow. You install the folder once, then talk to the assistant:

> make me an 8-minute 9:16 vertical Roblox story video

It then walks you through story selection, script approval, narration, shot planning, scene building, preview and final rendering:

| # | Step | You |
|---|---|---|
| 1 | Set up (first time only, 5 to 15 min) | wait |
| 2 | Story ideas | pick one |
| 3 | Script | approve or edit |
| 4 | Voice-over | record the script on your phone and send the file |
| 5 | Plan the shots | nothing |
| 6 | Build and check | approve the look (a sheet of stills) |
| 7 | Render | get the MP4, say what to change |

## What you need

- A laptop (Mac, Windows or Linux), about **1 GB free disk** and internet for the first setup
- One of: **Claude Code / Claude desktop app (Code tab)**, **Google Antigravity**, or **Gemini CLI**
- A phone or any mic to record your voice
- Node.js 20+: you do not need to install it, the skill installs it for you if missing (no admin needed)
- Optional: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) for exact word timing (Mac: `brew install whisper-cpp`). Without it the video still works, the captions are just estimated.

---

## Install

Pick your app. In every case you download this repo **into the app's skills folder**, and the folder name must be `ast-roblox-shorts`.

### Claude (Claude Code, or the Claude desktop app's Code tab)

Mac / Linux:

```bash
git clone https://github.com/growithAST/ast-roblox-shorts ~/.claude/skills/ast-roblox-shorts
```

Windows (PowerShell):

```powershell
git clone https://github.com/growithAST/ast-roblox-shorts "$env:USERPROFILE\.claude\skills\ast-roblox-shorts"
```

Start a new chat in the Code tab (or run `claude` in a terminal) and say:

```
make me an 8-minute 9:16 vertical Roblox story video
```

Only for one project? Clone into `<your project>/.claude/skills/ast-roblox-shorts` instead.

> The normal claude.ai chat (browser) cannot run this skill: it needs to run commands on your laptop. Use Claude Code or the desktop app's Code tab.

### Google Antigravity

Mac / Linux:

```bash
git clone https://github.com/growithAST/ast-roblox-shorts ~/.gemini/antigravity/skills/ast-roblox-shorts
```

Windows (PowerShell):

```powershell
git clone https://github.com/growithAST/ast-roblox-shorts "$env:USERPROFILE\.gemini\antigravity\skills\ast-roblox-shorts"
```

Or, for one workspace only, clone into `<your workspace>/.agent/skills/ast-roblox-shorts`.

Restart Antigravity (or open a new agent chat) and say `make me an 8-minute 9:16 vertical Roblox story video`. If it does not pick the skill up, say: `Use the ast-roblox-shorts skill. Read its SKILL.md first.`

### Gemini CLI

```bash
git clone https://github.com/growithAST/ast-roblox-shorts ~/.gemini/skills/ast-roblox-shorts
```

Then run `gemini` and say `make me an 8-minute 9:16 vertical Roblox story video`. (`/skills list` shows whether it was found.)

### Any other AI coding agent (Codex, OpenCode, Cursor...)

Clone the repo anywhere, open that folder in the agent and say:

```
Read SKILL.md in this folder and follow it. Make me a roblox story.
```

### No git?

Click the green **Code** button on GitHub, **Download ZIP**, unzip it, rename the folder to `ast-roblox-shorts` and put it in the skills folder from above.

---

## Using it

1. Open a new chat and say what you want. Examples:
   - `make me an 8-minute 9:16 vertical Roblox story video`
   - `make an 8-minute family comedy Roblox story in 9:16`
   - `roblox story: "In this town, every compliment makes you taller"`
   - `here is my own script: ...` (it is voiced word for word)
2. The first time it sets up a workspace folder called `roblox-shorts` in your home folder (installs three.js, a rendering browser and ffmpeg, about 400 MB). Let it finish.
3. Pick a story kind and length when it asks (family comedy, town rule, scary, school drama, chant trend, or your own).
4. **Record the approved script in your own voice**, fast and full of energy, one take, a short breath between lines. Send the file (mp3, m4a, wav or even a phone video). Hinglish scripts written in Roman letters work.
5. Check the sheet of stills, say what to change, then it renders the video to the workspace's `out/` folder.
6. Updating later: `git pull` inside the skill folder. The next chat updates your workspace by itself.

If a render takes long, it keeps posting progress. If your app stops it, just type `check the render`.

## Flexible environments and cast size

See [ENVIRONMENT_GENERATION.md](ENVIRONMENT_GENERATION.md) for the custom-place module contract and the 1–100 character rules.

- Ask for any environment in ordinary language: city, forest, school, island, castle, desert, underwater base, space station, or a detailed fictional location.
- Use a built-in `world:<kind>` when it matches. For any environment that is not a close match, create a dedicated procedural `template/custom/<slug>.js` place module (`kind: 'place'`) and reference it as `world:<slug>` in `story.json`. Do not silently substitute a generic meadow or living room.
- Each custom environment must include recognisable landmarks, ground, background depth, lighting and enough clear staging space for the cast. Read `ENVIRONMENT_GENERATION.md`.
- `story.json` supports **1–100 uniquely named characters** in its `cast` array. Give each a distinct outfit/colour/role; include only characters needed in each shot to keep rendering efficient.

## Good to know

- One render runs at a time. Do not start a second one, it can freeze the laptop.
- Long-form videos can take substantially longer to render. Use `--draft` for a quick low-quality preview. The renderer verifies the NVIDIA GPU before starting.
- Never paste API keys into the chat: none are needed.
- Never use an AI or text-to-speech voice with this skill: your own recording is the whole point.

## Files in this repo

| File | What it is |
|---|---|
| `SKILL.md` | The instructions the AI follows |
| `script.md`, `town-story.md`, `engagement-loop.md`, `playbook.md` | Script and directing rules |
| `examples.md`, `town-story-examples.md` | Finished example scripts |
| `api.md`, `look.md` | Engine reference and look settings |
| `template/` | The video engine and workspace (three.js, rendering, lip-sync) |

## License

MIT. Original roblox-shorts kit (c) Mr omi; AST edition (c) Abhijeet Tomar, Grow With AST. See [LICENSE](LICENSE). Textures and sounds have their own licenses inside `template/`.


## Vertical GPU edition notes

- `story.json` must use `"format": "vertical"`; output is 1080×1920 (9:16) by default. Set `"format": "wide"` only when the user explicitly asks for landscape.
- Ask Gemini CLI for 5–20 minute scripts. A useful narration target is 125–155 words per minute.
- On Windows, assign the Chromium/Chrome executable to **High performance** under Settings → System → Display → Graphics. Keep the NVIDIA driver current.
- The renderer refuses software rendering by default. `FK_ALLOW_NON_NVIDIA=1` is an explicit opt-out for testing only; `FK_ALLOW_SOFTWARE=1` allows software rendering and is not recommended.
- If FFmpeg lists `h264_nvenc`, video encoding uses NVIDIA NVENC. Otherwise only the 3D scene rendering uses the NVIDIA GPU and FFmpeg encoding uses the CPU.
- Gemini CLI is the workflow assistant; it does not make Gemini's cloud video models execute on your local GPU.
