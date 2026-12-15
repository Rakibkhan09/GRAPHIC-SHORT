# Long-form Roblox story script guide

This guide supersedes the Shorts pacing and duration rules in `script.md` and `town-story.md`. Write for standard YouTube landscape videos, not Shorts.

## Duration and narration
- Default: 8 minutes. Accept 5–20 minutes.
- Narration target: 125–155 words per minute (about 625–775 words for 5 minutes; 1,000–1,240 for 8 minutes; 1,250–1,550 for 10 minutes; 2,500–3,100 for 20 minutes).
- Ask whether the user wants their own recorded narration or wants to provide an AI-generated narration file. Do not claim Gemini cloud services run on the local GPU.
- Split narration into story beats of roughly 8–15 seconds (usually 18–35 spoken words). Keep dialogue in its own beat when the speaker or emotion changes.

## Story structure
1. **Cold open (0–10 seconds):** start with a surprising visual, urgent question or funny impossible event. Show the central promise immediately.
2. **Setup (10–60 seconds):** introduce the main character, goal, world rule and stakes through action, not a long explanation.
3. **Escalation (next 40–55%):** 3–5 increasingly difficult events. Each event must change the situation and introduce a new visual or location.
4. **Midpoint reversal (around 50%):** reveal new information that changes what the audience thinks is happening.
5. **Second escalation (next 25–35%):** consequences grow; the main character makes a meaningful choice; avoid repeating the same gag or obstacle.
6. **Climax (final 10–15%):** resolve the central conflict with a visible action and a clear payoff.
7. **Ending:** close the emotional/comedy arc, use a callback where appropriate, and end cleanly. Do not force a Shorts-style cliffhanger or comment-bait ending unless requested.

## Visual direction for 9:16 vertical
- `story.json` must contain `"format": "vertical"`, `"fps": 30` for 9:16 output (1080×1920). Use `"wide"` only when the user explicitly requests landscape.
- Render at 1080×1920. Compose for a tall portrait frame: use vertical establishing shots, stacked depth, medium singles, over-the-shoulder dialogue, inserts and close-ups. Keep faces, props and action inside the central safe area; avoid cropping heads and feet.
- Change location or meaningful camera composition every 10–25 seconds. Use 2–5 shots per 8–15-second beat, generally holding each shot around 2–4 seconds.
- Avoid a static talking avatar for an entire paragraph. Show actions, reactions, props, environment details and cutaways that illustrate the narration.
- Maintain continuity: same character appearance, clothing, prop ownership, location layout and time of day across adjacent beats unless the script explicitly changes them.
- Every beat still needs a `place` and a `shots` plan compatible with `template/plan-check.mjs`. Use the custom-environment workflow in `ENVIRONMENT_GENERATION.md` whenever the requested location is not adequately represented by a built-in world.

## Scene and render requirements
- Keep the story in `story.json`; create scenes with the existing Three.js scene system. Do not switch to a different renderer.
- The default render command is `node render.mjs video`. It outputs `out/video.mp4`.
- The local renderer must detect an NVIDIA WebGL renderer (e.g. NVIDIA GeForce RTX 2050). If not detected, stop and report the issue; do not silently fall back to CPU/software rendering.
- FFmpeg uses NVIDIA `h264_nvenc` when available. If not, report that final encoding uses CPU even though the 3D frames were rendered on the NVIDIA GPU.
- Use one render at a time. Long-form rendering may take hours depending on the scene complexity and laptop cooling/power mode.
