# EDDIE Sync Reaction

Use the doctor’s reaction recording as the full-frame base. Play the source reel in a rounded lower overlay at its original speed with its original audio. When it ends, remove the overlay and start the doctor’s full-screen commentary at 1.2×. The top hook stays visible through both sections.

## Retrieve and match the source

1. Use the supplied source file first. For a batch, make a private list of reel URLs, downloaded files and matching reaction takes. Check the requested raw-media folder for an existing copy before downloading. A reel ID in the filename helps distinguish similar clips and alternate takes.
2. If only a link is available, use the platform’s download option where available. For public Instagram Reels, the practice’s browser fallback is [SnapInsta Reels Downloader](https://snapinsta.to/en45/instagram-reels-downloader). Submit the public reel URL, choose the best available MP4 and save it in the requested raw-media folder or the private project. If using an already installed [yt-dlp](https://github.com/yt-dlp/yt-dlp), check whether it supports the specific URL. Availability varies by platform and post. If the reel is unavailable or a verified copy cannot be obtained, ask for the source file.
3. Open the downloaded file and compare it with the linked reel. Confirm the creator or clip content and expected duration, and verify that it plays and contains the original audio. Pair it to the right take using a playback cue or distinctive matching audio from multiple points. Check for drift across the selected excerpt. Record incomplete or unmatched items individually in a batch.

## Compose the source and commentary

- Use a 2160 × 3840 canvas at 30 fps unless requested otherwise. Center the source in the middle of the lower two-thirds of the frame, near x=50% and y=67% for its center. A portrait reel can start around 990 × 1760 on a 4K canvas. Preserve its aspect ratio and embedded captions. Adjust size or position to keep important action and the doctor’s face clear.
- Use rounded corners and a subtle soft shadow. A useful 4K starting point is a 48 px corner radius with a 25% shadow, 12 px downward offset and 24 px blur. Use a [doctor foreground cutout](reaction-cutout.md) when the composition calls for it.
- Place the [Master Editor hook](text-hook.md) in the top safe area near the doctor’s hairline. Hold one stable, snug charcoal panel with bold white text and one yellow keyword from the first frame through the last. Keep it on its own canvas layer through crop changes and the switch to full-screen commentary.
- During source playback, mute the doctor track to avoid room bleed. Retain enough of the original reel for the sentence or thought to finish. At the switch, start on the doctor’s first complete substantive word and remove setup or dead air. Treat the source and commentary as separate ranges.
- After making speech cuts, retime the doctor’s dialogue and footage together at **1.2×** with pitch-preserving audio tempo. Retime every caption cue and picture event to the same commentary timeline. Keep source picture and audio at **1×**. Honor explicit timing overrides.
- Preserve embedded source captions and add source captions only when needed. Use bold white, outlined EDDIE captions for the doctor, usually in 1–3 word phrases. Calibrate their fixed position near the base of the neck, below the mouth. Check timing and word endings after the speed change. Add a click only when requested.

## Supporting images during commentary

When supporting stills are requested or included in the approved commentary plan, use [the shared image-selection guide](image-selection.md): an exact visual match to the spoken point, high-quality original Google images or the user's selected assets, 16:9 landscape picture cards, rounded corners and a soft shadow. Match the visual type to the concept instead of substituting a generic person portrait. Keep cards below captions and clear of the face, source overlay and top hook; retime their cues with the commentary speed. Do not replace the source reaction clip with a still or force that clip into 16:9. This does not authorize adding unrelated images to a source-playback segment.

## Verify the export

Balance the two segments to the [Master Editor loudness target](quality-defaults.md). Verify the hook at the start, handoff, zooms and final frame. Check the overlay position and source audio, the doctor’s first and last words, and that caption timings match the accelerated commentary. Apply [the third polishing pass](third-polish.md) to the encoded 4K export. Record source links, playback alignment, edit ranges and review evidence in the private project.
