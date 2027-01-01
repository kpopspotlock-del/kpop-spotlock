# KPOP SPOTLOCK
**Lose the spot. Keep the take.** &nbsp; · &nbsp; [한국어](README.ko.md)

[Compare the same frame on the official site](https://kpop-spotlock.pages.dev/?lang=en#compare) &nbsp; · &nbsp; [Watch the 20-second reel](https://kpop-spotlock.pages.dev/reel.mp4) &nbsp; · &nbsp; [Frame calculator](#check-an-edit-range)

<p align="center"><a href="https://kpop-spotlock.pages.dev/reel.mp4"><img src="https://kpop-spotlock.pages.dev/reel.jpg" width="340" alt="An AI-generated adult model before retouching. Open the reel to see five before-and-after shots."></a></p>

**Watch the cheek as the face turns.** Try this prompt on a continuous close-up with one visible red spot.

> Remove only the red pimple on the right cheek of the subject.

The five adult models are AI-generated. Shot 1 includes hand finishing. In shots 2–5, v8.6.0 located and retouched each spot without manual coordinates. The current Windows download is **8.7.5**. Results vary by clip.

**[Subscribe for US$7/month or US$40/year](https://kpop-spotlock.pages.dev/?lang=en&utm_source=github&utm_medium=readme&utm_campaign=first10#pricing)** · Plus applicable taxes · Renews automatically until canceled

Install the Windows x64 skill in your own Codex or Claude Code workspace.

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

## Review the 20-second reel

Each four-second shot moves from the original to the retouched version. To check texture without motion, [compare the same frame](https://kpop-spotlock.pages.dev/?lang=en#compare).

| Look here | Review question |
| --- | --- |
| 00:00–00:04 | Can you see skin texture where the spot was? |
| 00:04–00:12 | In the next two shots, does the correction follow the cheek as the face moves? |
| 00:12–00:20 | Do the highlights or skin tone jump in either of the final shots? |

For a shot with a microphone or hand crossing the face, compare the last clear frame with the first clear frame after the obstruction. Ask for a timecoded review if the target becomes uncertain. The sample above does not test occlusion or multiple faces.

## Using the skill

1. Once access is active, sign in to the [Polar customer portal](https://polar.sh/kpop-spotlock/portal) with your purchase email. Get the ZIP and your license key.
2. Unzip the package in a private project. Put the `kpop-spotlock` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Open a new chat with local file access and script execution enabled.
3. Enter the key only in the activation window. First use downloads about 202 MB of components. Processing runs on your Windows PC. License checks require internet access.
4. Watch the review MP4 and check any flagged frames. To adjust a result from the same version, try “Keep 65% of the correction from second 1 up to second 2. Save a new review MP4.”

## Pricing and subscription management

One editor can use both apps under the same Windows account on one PC. No free trial. AI service costs are separate.

| Billing cycle | Price before tax | South Korean consumer example including VAT |
| --- | ---: | ---: |
| Monthly | US$7 | US$7.70 |
| Yearly | US$40 | US$44 |

Your subscription renews automatically each month or year until you cancel. Applicable taxes vary by location and tax status. Check the total at checkout.

[Manage or cancel in Polar](https://polar.sh/kpop-spotlock/portal) with your purchase email before the next billing date to stop renewal. You can keep using the skill through the paid period. Once it expires, new edits are blocked and your existing exports stay on your PC.

[Updates and email preferences](https://kpop-spotlock.pages.dev/?lang=en#updates)

Please keep client footage, personal details and access keys out of public issues. [Product questions](mailto:kpopspotlock@gmail.com)
