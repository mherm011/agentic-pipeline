---
name: media-pipeline
description: >
  Generate still images and .mp4 videos, including short-form social edits
  for TikTok, Reels, and Shorts. Use when the desired output is a picture,
  illustration, generated still, animation, clip, social video edit, or
  video file. Triggers: generate an image, draw, illustrate, make a video,
  mp4, animate, clip, imagine, TikTok, Reels, Shorts, social edit,
  storyboard to video.
---

# Media pipeline

Produce image files and `.mp4` video files. One pipeline covers both. The primary video use is a short-form social edit: the user describes a scene, and this skill plans, generates, assembles, scores, and verifies one finished `.mp4`. Do not claim a file was made unless a saved path exists.

## When to use

Use this skill when the user wants a generated still image or a video. If the deliverable itself is exact text, numbers, charts, tables, or labeled diagrams, build it with `edit-pipeline` in code instead of an image or video model. Inside a video, exact logos, numerals, and marks are still built in code.

Inside this pipeline, choose the media type from the deliverable:

| Desired output | Media type |
| --- | --- |
| Still image, illustration, icon, mockup, or edited picture | Image |
| Social video edit, animation, clip, or `.mp4` video | Video |
| Both a still and a video | Image first, then video |

A scene description that names people, characters, places, pacing, or vibe and asks for a video is a social edit unless the user asked for a single short clip.

## Steps

1. **Capture the brief.** Record media type, scene, subjects, places, mood or vibe, style, aspect ratio, length, on-screen text, audio, references, attached files, and filename. If the media type is unclear, ask once: image, `.mp4` video, or both?
2. **Check the tools.** Look for `GenerateImage` and `GenerateVideo`. If they are not in the current tool list, search the extra-tool catalog (`GetDynamicTools` namespace `cursor`) and call them through `CallDynamicTool`. Older names `generate_image` and `generate_video` are the same tools. If the needed tool is missing, say so and stop. Do not fake an image with SVG or a video from a slideshow unless the user asks for that.
3. **Settle audio before any video work.** Follow the audio rules below. If audio is unspecified, stop and ask. Do not guess.
4. **Ground facts, vibe, and appearance.** Follow the inspiration and appearance rules below. Read every local reference path before passing it to a tool.
5. **Make images** when the brief needs a still, a first frame, or a generated reference. Follow the image procedure below.
6. **Make video** when the brief needs a clip or social edit. The delivered video file must be `.mp4`. Follow the video procedure below.
7. **Verify the files.** Confirm each saved path exists and is non-empty. Open images and inspect them. For video, confirm the extension is `.mp4` and run the video verification checklist.
8. **Report.** Give each saved path, the media type, and any limit that blocked the request (missing tool, refused generation, duration cap, missing attachment).

## Image procedure

1. Write a concrete description of at least six words: subject, action, setting, style, composition, lighting.
2. Call `GenerateImage` with that description. Pass `reference_image_paths` when editing a still or keeping a subject consistent. Set `aspect_ratio` only to `1:1`, `4:3`, `3:4`, `16:9`, or `9:16`. Set `filename` with no folder.
3. Use the absolute path the tool returns. If a later video shot needs this still, keep that path.
4. For a set of related images, generate one canonical reference first, then reuse it. Do not regenerate the same subject from text alone.

## Video defaults

Use these unless the user asks otherwise:

- Aspect ratio: `9:16`
- Length: 15–30 seconds
- Output: one `.mp4`
- Style: hype social-native pacing: fast cuts, one shared grade, and shot-to-shot transitions

Other aspect ratios, resolutions, and lengths stay available when the user asks. A request for a shorter clip, such as 6 seconds, uses that shorter length.

Each `GenerateVideo` call makes one short `.mp4` clip of 1–15 seconds. Call it once per clip and wait for the result.

## Video procedure

Use this path for every video. A social edit follows every numbered step. A user-requested single short clip still settles audio, appearance, and verification, then may use one generation when that length fits in one call.

1. **Capture the brief.** Record scene, subjects, places, mood or vibe, length, aspect ratio, on-screen text, and audio. Apply the video defaults for anything the user left open, except audio.
2. **Settle audio.** If the user said nothing about audio, stop and ask whether the video should be silent or what sound to use. Do not guess, and do not start generation while that answer is missing.
3. **Study similar public social edits for inspiration.** Search public TikTok, Reels, Shorts, or similar edits in the same topic or vibe. Record the cut rate, transition style, grade, hook length, and energy. Build an original cut from the user's description. Do not copy another edit's shots, sequence, text, or audio. If the finished cut is slower or flatter than those edits, recut it.
4. **Learn each named appearance.** For each named real person or character, look up public visual references and learn the look: face or design, hair, clothing, colors, and other stable traits. Save readable reference stills under the working folder when the generation tools need a file path. Use those references to keep generated shots consistent. A named real person needs a real visual reference before generation; do not invent the likeness from a name alone. If no suitable reference can be obtained, ask the user for one and stop. User-attached images may be used directly. Do not paste found photos into the final video unless the user attached those images to use.
5. **Plan source clips and edit beats separately.** A `GenerateVideo` call makes source footage of 1–15 seconds. A social edit recuts that footage into much shorter beats. Give each beat a subject, action, camera move, duration, transition into the next beat, and any on-screen text or mark. Keep the opening hook short. Plan exact marks and graphic moves as their own beats. When music or rhythmic audio is present, place cuts, transitions, and text hits on beats or clear audio accents.
6. **Generate the source clips and assemble one `.mp4`.** Keep working files under `outputs/media/video/`. Generate each planned source clip, apply the shared grade, recut the beats, build the transitions, and assemble one finished `.mp4`. Follow the generation, social-edit, exact-mark, and assembly rules below.
7. **Choose the audio section, then mux it.** Songs and specific clip audio, including streamer or other source clips, come from files the user attaches. Use the section whose energy matches the brief. Mux that section onto the assembled picture. Do not download songs or other copyrighted audio from the internet.
8. **Sync the picture to the audio.** Recut, retime, or regenerate shots as needed so cuts, transitions, and text hits land on beats or clear audio accents when music or rhythmic audio is present. Land the visual payoff on the energy jump. Silent videos skip this step.
9. **Verify the final file.** Confirm the `.mp4` exists, is non-empty, matches the requested aspect ratio and approximate length, contains the intended subjects and audio, and that the reply lists the final path. Open frames across the hook, mark move, transitions, and payoff. Recut if the pacing, grade, mark, or energy fails the checklist.

## Audio rules

- User attaches a song: use that file.
- User attaches a specific clip or other non-song audio: use that file.
- User says nothing about audio: ask whether the video should be silent or what sound to use. Stop until they answer.
- User asks for a song, a named track, or a specific clip but attaches nothing: ask them to attach the file. Do not fetch it from the web.
- User confirms the video should be silent: proceed with no audio track.
- Do not download songs, streamer clips, or other copyrighted audio from the internet.
- Do not substitute a different song, a stock track, or generated music for a file the user was asked to attach.
- When a song or other long audio file is attached, use the section whose energy matches the brief. For a hype social edit, that is the drop, chorus, or other highest-energy passage. Measure loudness or find the energy jump. Do not start at the beginning of the file unless that section is the right energy.
- Land the visual payoff on that energy jump.

An attached audio file in the conversation may have no readable path. If the path is missing, ask the user for the file path or to save the file into the workspace. Do not invent a path.

## Appearance rules

- User describes people, real or animated: research public references, learn the look, generate original shots.
- User attaches images: those files may be used directly, including as shot material when the user wants that.
- Do not scrape photos and drop those exact images into the edit.
- Found photos may be studied, and may be used as generation references so likeness stays consistent. They are not final-video frames unless the user attached them.
- A named real person needs a real visual reference before generation. A name alone is not enough.
- Keep a recurring person, character, wardrobe, or place consistent by reusing the same references on every shot.

## Inspiration rules

- Look at similar public social edits for vibe, pacing, framing, and structure.
- Use that only as inspiration.
- Build an original cut from the user's scene description.
- Do not copy another edit's shots, sequence, on-screen text, or audio.
- Turn the study into cut targets before generating: beat length, transition style, shared grade, hook length, and payoff timing.

## Social edit rules

A social edit is a hype cut unless the user asked for a slower pace.

- Generate source clips, then recut them. A generated clip of several seconds is source footage. Default montage beats are short, about 0.25–0.5 seconds, with a punch-in or camera move. Hold a shot longer only for a planned payoff, or when the user asked for slower pacing.
- Keep the opening hook short. Do not spend a large share of the runtime on the first motif.
- When the brief names a color, filter, or look, apply one shared grade to every shot during assembly. Generation will not keep a palette consistent. Open frames from different subjects. If one shot leaves the palette, regrade it before delivery.
- Move from one subject to the next with a visible transition, such as a slide, whip, or match cut. A full-frame flash may accent a drop. It does not replace a shot-to-shot transition.
- Match the energy of the brief. A hype request needs fast cuts, motion, and a payoff on the loudest part of the audio.

## Exact marks and graphic moves

- Logos, numerals, icons, and other exact marks are built in code. Do not ask a generative model to draw them.
- Look up the real mark and match its shape and orientation. A similar mark in the wrong orientation is a failed shot.
- If the brief asks for a graphic move, such as one shape becoming part of a mark and then a zoom out, build that move in code as its own beat. Verify the in-between frames, not only the start and end.

## Generation and assembly

Choose the `GenerateVideo` mode per shot:

- Text-to-video: `prompt` only. Do not use this mode for a named real person.
- Image-to-video: `image_path` is the exact first frame. Stage that still with `GenerateImage` when the opening composition matters.
- First and last frame: `last_frame_path`, plus `image_path` when both ends are fixed. The same image on both ends makes a loop.
- Reference-to-video: `reference_image_paths`, cited in the prompt as `<IMAGE_0>`, `<IMAGE_1>`, and so on.

Write each prompt as one short present-tense moment with visible motion and a clear camera move. Set `aspect_ratio` to the brief's ratio, default `9:16`. Set `duration` to the planned source-clip length. Social-edit beats are recut from that footage after generation. Set `resolution` only when the user asks. Default resolution is 480p. `1080p` is only for text-to-video and image-to-video without last frame, keyframes, or references. Set `filename` to a name ending in `.mp4`, with no folder.

For a continuous take, extract the previous clip's last frame and use it as the next `image_path`:

```bash
ffmpeg -sseof -0.05 -i shot1.mp4 -frames:v 1 shot1-last.png
```

Keep the same aspect ratio and resolution on every shot. Normalize every source to one size, frame rate, and grade before recutting. Re-encode when the edit grades, retimes, crops, punches in, or transitions.

Assemble with stream copy only when the clips already share codec, size, and frame rate and the edit needs no grade, retime, or transition:

```bash
ffmpeg -f concat -safe 0 -i shots.txt -c copy outputs/media/video/<slug>/assembled.mp4
```

`shots.txt` lists each clip as `file 'absolute-or-relative-path.mp4'`.

Build shot-to-shot transitions with the local FFmpeg filters that exist. If `xfade` is missing, use another method such as an `overlay` slide. Do not fall back to hard cuts when the social-edit rules call for transitions.

Add on-screen text, logos, and exact marks with FFmpeg or another local tool after generation. Do not rely on the video model for exact text or marks.

Mux the chosen audio section onto the assembled picture, then write the final file:

```bash
ffmpeg -i outputs/media/video/<slug>/assembled.mp4 -ss <section-start> -i <attached-audio> -c:v copy -c:a aac -shortest outputs/media/video/<slug>.mp4
```

Trim or loop the attached audio only as needed to match the planned picture length. If FFmpeg is missing, say so and stop. Do not claim a scored or assembled edit without it.

If the tool returns a URL instead of a local path, download it to a `.mp4` file before assembling or reporting.

There is no tool input for a chosen voice, or for editing an existing video in place. If the user needs that, say so.

## Output

- **Image format:** the still file the image tool saves (usually `.png` or `.jpg`).
- **Video format:** `.mp4` only.
- **Default locations:**
  - Images: `outputs/media/images/<slug>.<ext>`
  - Final video: `outputs/media/video/<slug>.mp4`
  - Working files: `outputs/media/video/<slug>/`
  - Shot clips: `outputs/media/video/<slug>/shot-01.mp4`, `shot-02.mp4`, …
  - References, staged frames, concat lists, assembled picture, and copied audio stay in that same working folder.
- Use the path the user named if they named one. If the generation tool chooses the folder, move or copy the finished file to the default or user path and report the final location.
- Filename slugs are lowercase words separated by hyphens.

## Definition of done

- The requested image, `.mp4` video, or both exist as files.
- Video deliverables use the `.mp4` extension.
- A social edit is one finished `.mp4` planned from the brief, recut from the generated source clips, graded as one look, transitioned shot to shot, and scored with the settled audio choice.
- The result matches the brief's subject, aspect ratio, and duration as closely as the tools allow. Default video is `9:16` and about 15–30 seconds unless the user asked otherwise.
- A social edit uses hype pacing unless the user asked for a slower cut: short montage beats, a short opening hook, and energy that matches the brief.
- When the brief names a color, filter, or look, every shot shares that grade.
- Named people and characters match the learned or attached appearance.
- Audio is the attached file, or the video is silent because the user confirmed silence. Unspecified audio was asked about, not guessed. A long attached song uses the energy section that matches the brief.
- Found photos were not pasted into the final video unless the user attached them.
- Exact-text, chart, logo, numeral, and mark requests were built in code, not left to a generative model. A requested mark matches the real shape and orientation.
- Missing tools, refusals, tool limits, and missing attachments are reported plainly.
- The reply lists the final file paths.

## Verification checklist

- [ ] Each reported path exists and the file is non-empty
- [ ] Images were opened and checked against the brief
- [ ] Video files end in `.mp4`
- [ ] `ffprobe` was run on each `.mp4` when available
- [ ] Final video aspect ratio matches the brief, default `9:16`
- [ ] Final video length is close to the requested length, default about 15–30 seconds
- [ ] Intended subjects appear in the cut
- [ ] Audio is present when an attached file was used, or absent when the user confirmed silence
- [ ] Cuts, transitions, and text hits follow beats or clear audio accents when rhythmic audio is present
- [ ] A social edit uses short montage beats and a short opening hook unless the user asked for slower pacing
- [ ] When the brief names a color, filter, or look, frames from different subjects share that grade
- [ ] Neighboring subjects transition into each other
- [ ] Exact marks match the real shape and orientation, and graphic-move frames were opened in between the start and end
- [ ] A long attached song uses the energy section that matches the brief, and the payoff lands on that energy
- [ ] Working files stayed under `outputs/media/video/`
- [ ] Multi-shot output is one assembled `.mp4`, plus the shot files if they were kept
- [ ] No success was claimed for a refused, missing, or failed generation
- [ ] The reply lists the final path
