# Video Keep Face Workflow

Turn a still photo into a short vertical video that keeps the same face.

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

## The problem

Most image-to-video tools do not keep the original photo's pixels. They redraw every frame, using the first frame only as an anchor. So a big movement, a camera turn, a laugh, or a head tilt is enough for the face to be redrawn differently.

This workflow is a set of practical rules for reducing that redraw: lock the face on the first frame, keep the movement very small, lock the camera, use prompts verbatim, and check frames before sending anything.

## Core rules

1. **The original photo is the first frame, and the only face lock.** Never generate a still image before a video, and never use a tool-generated still as the first frame.
2. **Keep the same person, face, hairstyle, outfit, and background.** Add only movement.
3. **Describe only movement, light, hair, and timing.** Never describe the face with adjectives.
4. **Start from the pose in the photo.** Hold that pose for the first 0–2 seconds, then move slowly into the action.
5. **Keep the mouth closed and use only very small movements.**
6. **Generate vertical 9:16 video at 24 fps for about 10 seconds.**
7. **Use First Frame mode when the generator offers it. Never use Reference mode.**
8. **Paste the face-lock sentence exactly as written** (see `SKILL.md`).
9. **Write camera directions in full sentences** — where the camera sits, which way it looks, where the head and feet sit in the frame — then paste the camera-lock sentence right after them. Never write only an angle name.
10. **Use named prompts verbatim.** Do not change a word unless the exact wording is approved.
11. **Check the video before sending it.** Compare frames 0, ~90, ~180, and ~230 with the original photo using `ffprobe` and `ffmpeg` (see `SKILL.md`).
12. **Retry lighter, at most 2 times.** Never increase movement to fix drift.

The full rules live in [`SKILL.md`](SKILL.md).

## How to use it

1. Pick a prompt from [`prompts/`](prompts/).
2. Use your original photo as the first frame.
3. Paste the prompt text exactly as written in its file.
4. Add the face-lock sentence and the camera sentence from `SKILL.md`.
5. Generate a ~10 second, 9:16, 24 fps clip.
6. Check the frames. If the face drifts, retry with lighter movement, at most twice.

## Demo: before / after

Same fictional character, same photo, same length — only the prompt changes.

| Clip | What happens |
| --- | --- |
| **Before — the usual way** | *Video not yet made.* Prompt describes the face, adds a broad smile and head tilt, and orbits the camera. The face gets redrawn and drifts. |
| **After — the keep-face workflow** | *Video not yet made.* Slow head turn prompt, plus the face-lock sentence and the locked front camera. The face, hairstyle, outfit and background stay as in the first frame. |

**Status:** the demo script is ready in [`demo/demo-script.md`](demo/demo-script.md), but the valid clip pair is not made yet. A text-only attempt on 8 Dec 2026 was rejected: with no shared source photo, each clip invented a different woman, which is exactly why rule 1 exists. The real pair will be made from one fictional Main KOL kitchen-apron photo (white t-shirt + beige apron, bright kitchen) and added here as `demo/before-face-drift.mp4` and `demo/after-keep-face.mp4`. No photo or clip of a real person will be used.

## Prompts

All prompts in this repo are gentle. They work with any photo: keep the face, hair, outfit, and background of the original, and add only the action.

| File | Movement |
| --- | --- |
| [`prompts/prompt-01-snow.md`](prompts/prompt-01-snow.md) | Snow falls slowly around a still portrait |
| [`prompts/prompt-02-rain.md`](prompts/prompt-02-rain.md) | Soft rain falls gently around a still portrait |
| [`prompts/prompt-03-cherry-blossom.md`](prompts/prompt-03-cherry-blossom.md) | Cherry blossom petals drift slowly down |
| [`prompts/prompt-04-slow-head-turn.md`](prompts/prompt-04-slow-head-turn.md) | Slow head turn to one side, then back to camera |

Name new prompts as `prompt-<number>-<short-english-slug>.md`, for example `prompt-05-snow.md`, and save each one in its own file using the template in `SKILL.md`.

## Camera

Camera directions are written as full sentences, not angle names. `SKILL.md` includes ready-to-paste sentences for:

- Low front angle
- Low side angle
- High overhead angle
- Front medium shot at eye level

Plus one mandatory camera-lock sentence, pasted right after the angle sentence in every prompt.

## Troubleshooting

Drawn from real trial-and-error with this workflow. No names, no real people, no suggestive prompts — only the failure, why it happens, and the fix.

| Problem — what you see | Why it happens | Fix |
| --- | --- | --- |
| **Face drifts on a big movement, a smile, or a head tilt.** The face in later frames looks like a different person, even though the movement is right. | The generator redraws the face for every new expression and angle. A broad smile, a laugh, or a head tilted up changes the mouth, cheeks and eyes, so the face has to be drawn again. | Make the movement smaller and slower, not bigger. Hold the starting pose for the first 0–2 seconds, keep the mouth closed, and use only a slow head turn or a still portrait with falling snow, rain or petals. |
| **Face changes when the camera moves or rotates.** The face looks fine head-on, then different from the side or after a turn. | Every new camera angle is a new drawing of the face. An orbit, a rise, or a zoom gives the generator a reason to redraw it each time. | Lock the camera. Write the camera direction as a full sentence, paste the camera-lock sentence right after it, and never let the camera move, zoom, pan, tilt or rotate. |
| **Face changes after describing it with adjectives.** The prompt says "beautiful", "cute" or similar, and the result looks prettier — and different. | Adjectives invite the generator to redesign the face instead of copying the first frame. | Describe only movement, light, hair and timing. Never describe the face. Paste the face-lock sentence exactly as written in `SKILL.md`. |
| **Face is different from the very first frame.** The video starts with a face that is not the photo. | The first frame is not the original photo — it is a still the tool generated first, so there is nothing real to lock onto. | Use the original photo as the first frame, and only that. Never generate a still image before a video, and never use a tool-generated still as the first frame. |
| **Face drifts even with small movement.** The movement is gentle, but the face still wanders. | The face-lock sentence, the camera sentence, or the camera-lock sentence is missing or shortened, so the lock was never actually set. | Paste all three exactly as written in `SKILL.md`: the face-lock sentence, the full camera sentence, and the camera-lock sentence right after it. Do not shorten any of them. |
| **Retrying made it worse.** Each retry drifts more than the last. | The retry increased the movement to "fix" the drift. More movement means more redrawing, so the face drifts further. | Retry lighter, never heavier. Reduce the movement, slow it down, and retry at most 2 times for one video, then stop and report. |
| **Face looks like a new version of the person.** Similar, but the features are subtly redesigned. | The generator ran in Reference mode instead of First Frame mode, so the photo was treated as a loose reference rather than the frame to keep. | Use First Frame mode when the generator offers it. Never use Reference mode. |

## Intended use

Use this workflow only with fictional characters, or with photos you have the right to use and where the depicted person has agreed.

Do not use it to keep the face of a real person in a suggestive or intimate video without that person's consent.

This repo contains no reference photos, person names, or example videos of real people, on purpose. Please keep it that way: do not add any.

## Repo contents

```
.
├── README.md
├── README.zh-CN.md
├── README.ja.md
├── SKILL.md            # Full workflow rules, in Muse skill format
├── LICENSE
├── demo/
│   ├── demo-script.md          # Before/after script (videos pending)
│   ├── before-face-drift.mp4   # Not yet made — see demo-script.md
│   └── after-keep-face.mp4     # Not yet made — see demo-script.md
└── prompts/
    ├── prompt-01-snow.md
    ├── prompt-02-rain.md
    ├── prompt-03-cherry-blossom.md
    └── prompt-04-slow-head-turn.md
```

## License

MIT — see [`LICENSE`](LICENSE).
