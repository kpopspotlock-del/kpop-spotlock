# KPOP SPOTLOCK
**Lose the spot. Keep the take.** &nbsp; · &nbsp; [한국어](README.ko.md)

[Compare the same frame on the official site](https://kpop-spotlock.pages.dev/?lang=en) &nbsp; · &nbsp; [Watch the 60-second film in English](https://kpop-spotlock.pages.dev/product-en.mp4) &nbsp; · &nbsp; [한국어 영상](https://kpop-spotlock.pages.dev/product-ko.mp4) &nbsp; · &nbsp; [Frame calculator](#check-an-edit-range)

<p align="center"><img src="scan.gif" width="294" alt="Scan comparison of one red blemish on an AI-generated adult's cheek, before and after a local correction"></p>

A performer turns towards the lens. The highlight moves. How do you tell an editing assistant to follow a single blemish and leave everything else alone?

> Remove only the red spot on the performer’s right cheek. Keep the cheek highlight, skin texture and expression. Leave the neck untouched. Flag any frame where the target is unclear.

KPOP SPOTLOCK is a video retouching skill for AI assistants. This repository contains the demo, a review exercise and a small offline tool for editors.

## Check an edit range

1. [Open the calculator file on GitHub](frame-check.html), choose **Download raw file**, then open the saved HTML in a browser. It runs locally without a video upload.
2. Enter a constant frame rate and two times in elapsed seconds, measured from the beginning of the clip. The result includes each frame whose start falls in the selected range. The end is exclusive.
3. Copy the review range into the edit note. It includes an extra second on both sides where possible. Clamp the end to the last available frame in your editor.

At 24 fps, an edit from 12.0 s to just before 14.0 s covers frames **288–335**. Review **264–359**. Frame numbers start at zero. The timecode display is non-drop. With fractional rates, elapsed seconds and timecode labels can diverge.

## Try a frame review

Both films show a single four-second shot of a synthetic adult model. A local edit made with an assistant and shot-specific code follows one spot over 96 frames. The animated scan illustrates the transition. The film is an edited demonstration.

| Look here | Review question |
| --- | --- |
| 00:04–00:08 | Does the edited area keep detail at the same magnification? |
| 00:34–00:42 | Does the correction move with the cheek during the turn? |
| 00:42–00:50 | Compare the surrounding texture and highlight. Does either jump? |

For a shot with a microphone or hand crossing the face, compare the last clear frame with the first clear frame after the obstruction. Ask for a timecoded review if the target becomes uncertain. The sample above does not test occlusion or multiple faces.

## Using the skill

Unzip the paid package into a private project and add its `kpop-spotlock` folder to the skills directory for your assistant. The film shows examples for Codex and Claude Code. Request an edit by describing the target and protected areas. Check the review copy before approving a master.

A rendered MP4 requires file access, code execution and compatible video tools. Text-only chat can provide an edit brief and a checklist. The skill consists of four Markdown files and is distributed separately. **Planned price US$7/month** for one editor. Checkout is closed. AI and video tool costs are separate.

Please keep client footage, personal details and access keys out of public issues. [Product questions](mailto:kpopspotlock@gmail.com)
