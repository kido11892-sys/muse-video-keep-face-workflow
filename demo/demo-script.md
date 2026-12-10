# Demo: before / after (face drift vs keep-face)

Status: **script ready, videos not yet made.**

Video generation was still blocked when this script was prepared
(7 Dec 2026, country/region 403; the 10:22 test that morning also failed).
Make the two clips below as soon as generation reopens, then drop them
into this folder as `before-face-drift.mp4` and `after-keep-face.mp4`
and link them from the Demo section in `README.md`.

## Setup (same for both clips)

- **Source photo:** the fictional Main KOL, kitchen-apron version —
  white t-shirt + beige apron, bright kitchen, looking at the camera.
  File name on record:
  `media-generation-main-kol-kitchen-apron-0-399b6232-7b00-4723-9086-fbca9eab33a9.webp`
  (Note: that file was not found in `workspace/imagine_media/` when this
  script was checked on 7 Dec 2026. Re-supply or locate the approved
  photo before generating. Do not substitute a photo of a real person,
  and do not commit the source photo to this repo.)
- **Format for both clips:** vertical 9:16, 24 fps, about 10 seconds.
- **First frame:** the original photo, for both clips.
- **One variable at a time:** same photo, same length, same format.
  Only the prompt changes, so the difference in the face is the
  difference the workflow makes.

## Clip A — Before: the usual way (face drifts)

Use this prompt exactly as written. It is the **bad example on purpose**:
it does everything the workflow forbids, so the face gets redrawn.

```
Animate this still image into a vertical 9:16, 10-second video. A beautiful young woman with a bright smile in a bright kitchen smiles broadly, laughs, tilts her head up and turns around. The camera slowly orbits around her and zooms in on her face.
```

What is wrong with it, deliberately:

- Describes the face with adjectives ("beautiful", "bright smile").
- Broad smile + laugh + head tilt up — the mouth, cheeks and eyes all
  have to be redrawn.
- Camera orbits and zooms — the face is redrawn at every new angle.
- No face-lock sentence, no camera-lock sentence, no fixed framing.

Expected result: the face in the later frames looks like a different
person from the first frame. That is the problem this repo solves.

## Clip B — After: the keep-face workflow (face stays)

Use the slow head turn prompt verbatim, then add the face-lock sentence
and the camera sentences from `SKILL.md`, in this order.

Prompt (from `prompts/prompt-04-slow-head-turn.md`, verbatim):

```
Animate this still image into a vertical 9:16, 10-second video. Keep the exact same person, face, hair in the same hairstyle, outfit, and the exact same background unchanged. She slowly turns her head to one side, holds the gaze for a moment, then slowly turns back toward the camera. Her eyes move first, her head follows, and her hair ends lag slightly behind. She blinks slowly and the clip ends in the middle of a blink, her mouth closed. The camera is placed in front of her at eye level, looking straight at her, a fixed front shot. Her head is at the top of the frame and her shoulders are at the bottom of the frame. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last. Fixed camera, same background, no text, no watermark, no music.
```

Face-lock sentence, pasted exactly as written:

```
用首帧锁定同一张脸的骨相、脸型、眼距、眉形、眼型、鼻形、唇形和原有的小痣，五官比例全程不变，不重新设计长相。具体特征全部以首帧为准。构图完全沿用首帧。保留首帧的皮肤质感，不额外添加首帧没有的毛孔、斑点或痣。光的方向、背景颜色全部以首帧为准。
```

Camera sentence (front medium shot at eye level, from `SKILL.md`) and
the camera-lock sentence, pasted right after it:

```
The camera is placed in front of her at chest height, at eye level, looking straight at her, a fixed front medium shot. The camera is oriented so the top edge of the frame is on the side of her head and the bottom edge of the frame is on the side of her chest: the frame shows her from the chest up, her head is at the top of the frame, close to the top edge, her chest is at the bottom of the frame, close to the bottom edge. Never rotate the frame 180 degrees, never put her head at the bottom of the frame, never go closer than a chest-up shot, never zoom in on her face, never shoot from above or below. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last.
```

```
Camera lock, mandatory, this is a hard rule not a suggestion: the camera stays locked exactly as described above for the entire video. It must not flip the direction, must not rotate, must not drift, must not reframe, must not change angle at any moment. The framing in the first frame is the framing for the whole video.
```

Also: use First Frame mode, never Reference mode.

Expected result: same face, same hairstyle, same outfit and same
kitchen background as the first frame, with only a slow head turn added.

## Check both clips the same way

Run `ffprobe` for width, height, duration and frame rate, then extract
frames 0, about 90, about 180 and about 230 with `ffmpeg` (commands in
`SKILL.md`) and compare each frame with the original photo. The demo
only counts if Clip A visibly drifts and Clip B visibly does not, on
the same frames.

If Clip B still drifts, retry lighter (smaller, slower head turn),
at most 2 times, then stop and report — do not increase the movement.

## When the videos are ready

1. Save them as `demo/before-face-drift.mp4` and
   `demo/after-keep-face.mp4` in this repo.
   (`.gitignore` allows video files in `demo/` only; all other photos
   and videos stay blocked.)
2. In `README.md`, replace the Demo placeholders with the two videos
   and a one-line caption for each.
3. Do not add the source photo, any other photo, or any clip of a real
   person to this repo.
