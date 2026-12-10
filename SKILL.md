# Video Keep Face Workflow

## Keep the face from the first frame

- Use the original photo as the first frame and the only face lock.

- Keep the same person, face, hairstyle, outfit and background from the photo and add only movement.

- Never generate a still image before a video for any reason.

- Never use a tool generated still as the first frame.

- Describe only movement, light, hair and timing in the prompt.

- Never describe the face with adjectives.

- Start every new prompt from the pose in the photo.

- Hold that pose for the first 0 to 2 seconds, then move slowly into the action.

- Write the opening sentence from the pose in the photo, for example "She slowly...".

- Keep the mouth closed and use only very small movements.

- Generate vertical 9:16 video at 24 fps for about 10 seconds.

- Use First Frame mode when the generator offers it and never use Reference mode.

- Paste the face lock sentence exactly as written.

```
用首帧锁定同一张脸的骨相、脸型、眼距、眉形、眼型、鼻形、唇形和原有的小痣，五官比例全程不变，不重新设计长相。具体特征全部以首帧为准。构图完全沿用首帧。保留首帧的皮肤质感，不额外添加首帧没有的毛孔、斑点或痣。光的方向、背景颜色全部以首帧为准。
```

- Add a full negative prompt that blocks face change, feature drift, eye errors, hair passing through skin, waxy skin, light change, background change, hand shake, digital zoom, scene cuts, text, watermarks, new people and new props.

- Read the `muse-portrait-video` skill for the full 9 second motion template, blink anatomy and negative prompt detail.

## Name and save prompts

- Give every repeatable movement a short name and save it in one file.

- Name files as prompt-<number>-<short-english-slug>.md, for example prompt-01-snow.md.

- Use the prompt text verbatim from its file.

- Do not change a word, add a face lock sentence, add a negative prompt or add character anchoring unless the user approves the exact wording.

- Apply an in-turn change to that turn only and say it is an edited version.

- Save an edited version as a new file only when the user asks.

- Ask what movement a new name means when it has no file yet.

- Never invent a definition for a name the user has not defined.

- Keep a one line index of every prompt file with its name and its movement.

- Save each new prompt with this template.

```markdown
# Prompt <Name>

Saved <date>, at the request of the user.

## Shared prompt

Use for any photo. Keep the face, hair, outfit and background of the original photo and add only the action.

```
<English prompt text, verbatim>
```

## Difference from related prompts

- <Related prompt name> differs in <how it differs>.
```

## Write camera directions in full sentences

- Never write only an angle name.

- Write where the camera sits, which way it looks, where the head and feet sit in the frame, how large they are, and that the camera never flips, moves or zooms.

- Paste the full sentence for the angle into the prompt without shortening it.

- Fix the sentence in the camera library first when the user corrects a direction, then use the fixed sentence in prompts.

- Paste the camera lock sentence right after the angle sentence in every prompt.

- Use this sentence for a low front angle.

```
The camera is placed low in front of her, at knee height, looking straight at her from the front, a fixed low front angle. The camera is oriented so the top edge of the frame is on the side of her head and the bottom edge of the frame is on the side of her feet: her head is at the top of the frame, close to the top edge, her feet are at the bottom of the frame, close to the bottom edge, her whole body visible from head to feet. Never rotate the frame 180 degrees, never flip this direction, never put her head at the bottom of the frame, never put her feet at the top of the frame, never shoot from the side or from behind. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last.
```

- Use this sentence for a low side angle.

```
The camera is placed low at floor level, at her side, looking at her from the side in profile, a fixed low side angle. The camera is oriented so the left edge of the frame is on the side of her head and the right edge of the frame is on the side of her feet: her head is at the left side of the frame, close to the left edge, her feet are at the right side of the frame, close to the right edge, her whole body visible from head to feet. Never rotate the frame 180 degrees, never flip this direction, never put her head at the right side of the frame, never put her feet at the left side of the frame, never shoot from the front, never shoot from above or below. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last.
```

- Use this sentence for a high overhead angle.

```
The camera is placed high above her, looking straight down at her from directly overhead, a fixed high angle. The camera is oriented so the top edge of the frame is on the side of her head and the bottom edge of the frame is on the side of her feet: her head is at the top of the frame, close to the top edge, her feet are at the bottom of the frame, close to the bottom edge, her whole body visible from head to feet. Never rotate the frame 180 degrees, never put her head at the bottom of the frame, never put her feet at the top of the frame, never put her head at the left or right side, never tilt the camera to the side, never shoot from the front or from floor level. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last.
```

- Use this sentence for a front medium shot at eye level.

```
The camera is placed in front of her at chest height, at eye level, looking straight at her, a fixed front medium shot. The camera is oriented so the top edge of the frame is on the side of her head and the bottom edge of the frame is on the side of her chest: the frame shows her from the chest up, her head is at the top of the frame, close to the top edge, her chest is at the bottom of the frame, close to the bottom edge. Never rotate the frame 180 degrees, never put her head at the bottom of the frame, never go closer than a chest-up shot, never zoom in on her face, never shoot from above or below. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last.
```

- Use this sentence as the camera lock sentence.

```
Camera lock, mandatory, this is a hard rule not a suggestion: the camera stays locked exactly as described above for the entire video. It must not flip the direction, must not rotate, must not drift, must not reframe, must not change angle at any moment. The framing in the first frame is the framing for the whole video.
```

## Check the video before sending

- Run `ffprobe` through `muse.exec` to record width, height, duration and frame rate.

- Extract frames 0, about 90, about 180 and about 230 with `ffmpeg` through `muse.exec` when the prompt has movement in the final 2 to 3 seconds.

- Read each frame with `muse.read` and compare it with the original photo.

- Describe only what is visible, such as hair, eyes open or closed, mouth, outfit, background and action.

- Let the user judge whether the face matches and never judge the face yourself.

- Check the outfit, background and action against the prompt.

- Delete the temporary frame folder after checking.

- Report honestly what moved, what drifted and what is missing and hide no error.

- Run these commands to check a video.

```
ffprobe -v error -show_entries format=duration -show_entries stream=width,height,r_frame_rate -of default=noprint_wrappers=1 "workspace/imagine_media/<file>.mp4"
```

```
ffmpeg -y -v error -i "workspace/imagine_media/<file>.mp4" -vf "select='eq(n\,0)+eq(n\,90)+eq(n\,180)+eq(n\,230)'" -vsync vfr "workspace/imagine_media/_frames/<name>_%d.jpg"
```

## Retry lighter and handle refusals

- Retry with lighter movement when the face drifts or the action is wrong.

- Never increase movement to fix drift.

- Retry at most 2 times for one video, then stop and report.

- Report a refusal briefly in the user's language.

- Offer a genuinely different and lighter video prompt or stop.

- Never retry the same request and never rewrite the prompt to evade a refusal.

- Report an exhausted daily video budget and stop calling the generator that day.

- Never promise an exact reopening time for a daily budget.

- Stop at once when the user says stop mid-turn and do not send unfinished work.

## Gentle example prompts

- Use these examples as written or as models for new gentle prompts.

- Use this prompt for a snow portrait.

```
Animate this still image into a vertical 9:16, 10-second video. Keep the exact same person, face, hair in the same hairstyle, outfit, and the exact same background unchanged. She stays still and breathes slowly and lightly while soft snowflakes fall slowly around her. She blinks slowly and her hair moves only slightly. The camera is placed in front of her at eye level, looking straight at her, a fixed front shot. Her head is at the top of the frame and her shoulders are at the bottom of the frame. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last. Fixed camera, same background, no text, no watermark, no music.
```

- Use this prompt for a rain portrait.

```
Animate this still image into a vertical 9:16, 10-second video. Keep the exact same person, face, hair in the same hairstyle, outfit, and the exact same background unchanged. She stays still and breathes slowly and lightly while soft rain falls gently. She blinks slowly and looks at the camera with a calm and neutral expression, her mouth closed. The camera is placed in front of her at eye level, looking straight at her, a fixed front shot. Her head is at the top of the frame and her shoulders are at the bottom of the frame. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last. Fixed camera, same background, no text, no watermark, no music.
```

- Use this prompt for a cherry blossom portrait.

```
Animate this still image into a vertical 9:16, 10-second video. Keep the exact same person, face, hair in the same hairstyle, outfit, and the exact same background unchanged. She stays still and breathes slowly and lightly while cherry blossom petals drift slowly down around her. She blinks slowly and her hair moves only slightly. The camera is placed in front of her at eye level, looking straight at her, a fixed front shot. Her head is at the top of the frame and her shoulders are at the bottom of the frame. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last. Fixed camera, same background, no text, no watermark, no music.
```

- Use this prompt for a slow head turn.

```
Animate this still image into a vertical 9:16, 10-second video. Keep the exact same person, face, hair in the same hairstyle, outfit, and the exact same background unchanged. She slowly turns her head to one side, holds the gaze for a moment, then slowly turns back toward the camera. Her eyes move first, her head follows, and her hair ends lag slightly behind. She blinks slowly and the clip ends in the middle of a blink, her mouth closed. The camera is placed in front of her at eye level, looking straight at her, a fixed front shot. Her head is at the top of the frame and her shoulders are at the bottom of the frame. The camera never moves, never zooms, never pans, never tilts, stays locked on the exact same shot from the first frame to the last. Fixed camera, same background, no text, no watermark, no music.
```

## Troubleshooting

- Drawn from real trial and error with this workflow. No names, no real people, no suggestive prompts. Only the failure, why it happens and the fix.

| Problem — what you see | Why it happens | Fix |
| --- | --- | --- |
| Face drifts on a big movement, a smile, or a head tilt. The face in later frames looks like a different person, even though the movement is right. | The generator redraws the face for every new expression and angle. A broad smile, a laugh, or a head tilted up changes the mouth, cheeks and eyes, so the face has to be drawn again. | Make the movement smaller and slower, not bigger. Hold the starting pose for the first 0 to 2 seconds, keep the mouth closed, and use only a slow head turn or a still portrait with falling snow, rain or petals. |
| Face changes when the camera moves or rotates. The face looks fine head-on, then different from the side or after a turn. | Every new camera angle is a new drawing of the face. An orbit, a rise, or a zoom gives the generator a reason to redraw it each time. | Lock the camera. Write the camera direction as a full sentence, paste the camera lock sentence right after it, and never let the camera move, zoom, pan, tilt or rotate. |
| Face changes after describing it with adjectives. The prompt says "beautiful", "cute" or similar, and the result looks prettier — and different. | Adjectives invite the generator to redesign the face instead of copying the first frame. | Describe only movement, light, hair and timing. Never describe the face. Paste the face lock sentence exactly as written. |
| Face is different from the very first frame. The video starts with a face that is not the photo. | The first frame is not the original photo — it is a still the tool generated first, so there is nothing real to lock onto. | Use the original photo as the first frame, and only that. Never generate a still image before a video, and never use a tool generated still as the first frame. |
| Face drifts even with small movement. The movement is gentle, but the face still wanders. | The face lock sentence, the camera sentence, or the camera lock sentence is missing or shortened, so the lock was never actually set. | Paste all three exactly as written: the face lock sentence, the full camera sentence, and the camera lock sentence right after it. Do not shorten any of them. |
| Retrying made it worse. Each retry drifts more than the last. | The retry increased the movement to "fix" the drift. More movement means more redrawing, so the face drifts further. | Retry lighter, never heavier. Reduce the movement, slow it down, and retry at most 2 times for one video, then stop and report. |
| Face looks like a new version of the person. Similar, but the features are subtly redesigned. | The generator ran in Reference mode instead of First Frame mode, so the photo was treated as a loose reference rather than the frame to keep. | Use First Frame mode when the generator offers it. Never use Reference mode. |

## Demo

- The before/after demo script lives in the public repo at `demo/demo-script.md`: same fictional character and photo, one clip made the usual way so the face drifts, one clip made with this workflow so the face stays. The two video files are made only when video generation is available again.

## Intended use

- Use this workflow only with fictional characters or with photos the user has the right to use and the depicted person has agreed to.

- Do not use it to keep the face of a real person in a suggestive or intimate video without that person's consent.

- Keep no reference photos, person names or example videos of real people in a public copy of this skill.
