---
name: eddie-rapid-fire
description: Edit rapid-fire question-and-answer or ranking videos with EDDIE captions, a brief text hook and topic images below captions. Use for EDDIE Rapid Fire; preserve the original recorded audio unless the user requests voice generation.
---

# EDDIE Rapid Fire (Text hook, captions, images)

This is also the Rapid Fire mode inside EDDIE MASTER EDITOR.

## Approved treatment
- Portrait 4K 2160 × 3840, usually 30 fps. Preserve the presenter framing.
- Start on the first complete spoken word. Remove setup and excessive gaps; keep complete questions, responses and meaningful qualifiers. Use original recorded speech with 150% gain (1.5× amplitude, approximately +3.52 dB), applied once to the clean source, with peak limiting as needed to prevent clipping. No added voiceover, music or click unless requested. Do not double already boosted exports; honor an explicit gain override.
- Stationary Arial Bold white speech captions with black outline and subtle shadow. Use short 1–3 word phrases; keep short questions together. Calibrate once just below the beard; do not track head movement.
- Display numerical rankings as `0/10`, `8/10`, `9.5/10`, etc., matching the actual answer. Use larger type for ratings. Preserve additional commentary rather than replacing a qualified answer with a number alone.
- Hook: follow [the shared Master Editor hook](../eddie/references/text-hook.md): top-centered, 0–3 seconds, snug content-width translucent charcoal rounded box, maximum two lines, white text/yellow emphasis and equal padding.
- Images: one per topic, directly below captions. Pop in at the question, hold through the answer, disappear or replace at the next topic. Preserve aspect ratio. Default to still pop-ups; mix slide transitions only if requested.
- Hook stays at the top; supporting images stay below captions.

## Interviewer and audio choice
At the start, determine which input mode the user wants. Infer it from supplied files and explicit instructions; ask if it is unclear. Do not assume the questions need an AI voice.

### AI interviewer
- When requested, draft or use the approved question script, then generate the interviewer voice using the chosen provider and voice. Offer voice options when none is selected; do not silently reuse another project’s voice.
- Confirm the doctor’s preferred name and pronunciation for the introduction. Preserve approved questions and ordering.
- Make speed and response gaps configurable. The reference workflow used Liza in Higgsfield, 20% faster delivery and 5 seconds between questions; these are optional settings, not universal defaults. Create exact silent gaps in post-production when needed rather than relying on punctuation or voice-model instructions.
- If the doctor has not recorded answers yet, provide the question audio with response gaps as a recording guide. Once answers are supplied, synchronize each question with its matching answer and tighten excess silence for the final edit.
- If the recording already contains the AI interviewer audio, use that embedded track rather than adding a duplicate. Keep the doctor’s real answers unless explicitly asked otherwise.

### Nurse or other recorded interviewer
- Use the nurse’s actual recorded questions. No synthetic voice is needed unless the user requests replacement.
- With one shared recording, preserve the approved camera framing and both speakers. With separate nurse and doctor clips, synchronize and pair each complete question and answer before cutting.
- For an on-camera nurse, retain the nurse during questions and the doctor during answers using the supplied shared shot or clean cuts between separate shots. If a different arrangement is requested, follow it. Do not turn an on-camera interview into an off-camera AI format by default.
- Calibrate captions and image placement for each camera shot so neither speaker’s face is covered. Keep captions stationary within each shot. Avoid duplicate audio from overlapping recordings and balance speaker levels without clipping.

Both modes use the same brief hook, Eddie captions, topic images and verified scores. Preserve the questions’ full meaning and the doctor’s qualifications. Generated question audio, scripts and nurse footage remain private project assets.

## Image sourcing
Use supplied images first unless the user requests search. Otherwise use Google Images by default for this selected mode. For each topic, search each actual spoken term and compare the strongest matches and select the sharpest relevant original-resolution image for a 16:9 landscape card at mobile size. Use [the Master Editor image-selection reference](../eddie/references/image-selection.md) for rounded corners, soft shadow and source records. Do not substitute numbered topic labels for images; actual spoken scores remain separate. Sponsored product images are allowed. Honor explicit choices such as Echo Flask for hydrogen water. Record the search term, source page and chosen image in the private project. Do not silently substitute generated art or a different search engine. Prefer a usable resolution of that same selected image. Preserve watermarks; if unavailable, explain the substitution needed. A product image illustrates the topic, not a new endorsement or medical claim.

## Baseline coordinates
Read `presets/eddie-rapid-fire.json` at the repository root. These values reproduce the approved framing; recalibrate for different footage. At 1080 × 1920: captions center (540,1060), 67 px, outline 4 px; scores 96 px. Use the shared hook reference for hook geometry; images remain below captions. Scale for other resolutions.

## Workflow and delivery
1. Inspect framing and transcribe the actual recording with word timestamps. Verify terms, numbers and cut boundaries; correct recognition errors such as Berberine and VO2.
2. Save a topic/cut plan and retime captions and image cues to the edited timeline. Preserve an approved cut for layout-only revisions.
3. Render a new version. For hook revisions, start from the clean caption-and-image master so old hooks are not burned into the new version.
4. Inspect encoded opening, each image/score, joins, hook exit at 3 s, and ending. Check audio for clipped words and synchronization. Full decoding supplements visual/audio review.
5. Save to the user's selected destination. Upload only when requested. When replacing an old export, verify the new copy before removing the specifically identified old one. Keep raw footage intact.

Private recordings, downloaded images, transcripts and renders stay in ignored `projects/`; publish only reusable instructions and presets.

Apply the shared [Master Editor quality defaults](../eddie/references/quality-defaults.md) for cleanup passes, voice isolation/denoise, 150% gain, black-bar checks and 4K review delivery.
