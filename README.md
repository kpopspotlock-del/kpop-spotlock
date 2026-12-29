# KPOP SPOTLOCK
**Lose the spot. Keep the take.** &nbsp; · &nbsp; [한국어](README.ko.md)

[Compare the same frame on the official site](https://kpop-spotlock.pages.dev/?lang=en) &nbsp; · &nbsp; [Watch the 60-second film in English](https://kpop-spotlock.pages.dev/product-en.mp4) &nbsp; · &nbsp; [한국어 영상](https://kpop-spotlock.pages.dev/product-ko.mp4) &nbsp; · &nbsp; [Frame calculator](#check-an-edit-range)

<p align="center"><img src="scan.gif" width="294" alt="Scan comparison of one red blemish on an AI-generated adult's cheek, before and after a local correction"></p>

**[Get the skill · US$7/month](https://kpop-spotlock.pages.dev/?lang=en#pricing)** · Windows x64 · Codex or Claude Code

Start with a continuous close-up. When the performer turns, you want the correction to follow the blemish while the light moves across their cheek. Give your assistant the local clip path and ask it to use KPOP SPOTLOCK.

> Remove the red pimple on the person’s right cheek.

Choose the performer’s own right or left. If two faces are clearly separated, specify both the person and the cheek.

> Remove the red pimple on the right cheek of the person on the left.

For best results, start with a clear frontal view of both eyes and one red cheek blemish. Check [supported MP4 and MOV formats](https://kpop-spotlock.pages.dev/?lang=en#format) before subscribing. This public repository contains the demo and frame calculator. Subscribers get the skill through Polar.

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

1. Once access is active, sign in to the [Polar customer portal](https://polar.sh/kpop-spotlock/portal) with your purchase email. Get the ZIP and your license key.
2. Unzip the package in a private project. Put the `kpop-spotlock` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Open a new chat with local file access and script execution enabled.
3. Enter the key only in the activation window. First use downloads about 202 MB of components. Processing runs on your Windows PC. License checks require internet access.
4. Watch the review MP4 and check any flagged frames. To adjust a result from the same version, try “Keep 65% of the correction from second 1 up to second 2. Save a new review MP4.”

**US$7 per month** for one editor using one Windows account on one PC. You can use both apps. No free trial. AI service costs are separate. Cancel in Polar before renewal to stop the next charge. Access lasts through the paid period, then new edits stop. [Updates and email preferences](https://kpop-spotlock.pages.dev/?lang=en#updates)

Please keep client footage, personal details and access keys out of public issues. [Product questions](mailto:kpopspotlock@gmail.com)
