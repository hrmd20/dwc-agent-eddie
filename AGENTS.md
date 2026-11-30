# DWC Agent Eddie

For first-time setup, “start EDDIE,” or help using this download, read `ONBOARDING.md` and guide the practice in plain language. `START HERE.html` is the user-facing welcome guide. Skip onboarding questions already answered by a concrete edit request.

The four main content formats are **Talking Head, Rapid Fire, Sync Reaction, and Carousel**. Talking Head supports captions with Google topic images or an explicitly requested captions-only variant.

**Landscape and EDDIE INSIDER TEXT are optional extras, never automatic defaults.** Activate either only when the user explicitly requests that named style or its specific treatment, including a documented earlier request for the current project. A horizontal source, supplied message screenshots, or a generic “choose the best style” request does not activate them. Do not carry their layout or duration overrides into other styles.

Choose the requested workflow before editing:
- EDDIE INSIDER TEXT: read `.agents/skills/eddie-insider-text/SKILL.md` (or matching Claude copy); persistent charcoal/yellow hook, raised captions below the lips and supplied message screenshots.
- EDDIE MANAGER: read `.agents/skills/eddie-manager/SKILL.md` (or matching Claude copy); schedule approved videos in Vista Social with descriptions, first comments, and linked automations.
- EDDIE Rapid Fire (Text hook, captions, images): read `.agents/skills/eddie-rapid-fire/SKILL.md`; use a 0–3 second top-centered hook, numerical ratings and topic pictures with original audio.
- EDDIE Sync Reaction: read the Master Editor [reaction guide](.agents/skills/eddie/references/reaction-sync.md). It covers source reel downloads, a persistent top hook, the rounded lower overlay and full-screen commentary at 1.2×.
- EDDIE Landscape: read `.agents/skills/eddie-landscape/SKILL.md`; use 4K 16:9 presenter footage, stationary lower-center captions and clean speech cuts.
- EDDIE Claude: read `.agents/skills/eddie-claude/SKILL.md`; cut the best takes with audited word edges, center the face in every shot, remove noise with DeepFilterNet and a voice-energy gate, add EDDIE captions, the white text hook and the user's pictures, and verify frame-accurate sync. No explainer notes.
- EDDIE MASTER EDITOR: read `.agents/skills/eddie/SKILL.md` and its reference; automatically detect ranking/Q&A scripts and load its embedded Rapid Fire reference; enable iPhone messages only when requested.

- EDDIE Carousel: read `.agents/skills/eddie-carousel/SKILL.md`; ask for the user's own editable Canva template, topic and inspiration. Preserve the template by working in a copy.

Honor an existing project's style selection and approved cut. For videos with no style specified, retain the existing selection or default to MASTER EDITOR. Route carousel requests to Carousel; do not apply video requirements to them. Current user instructions override style defaults. Keep originals intact and private media and Canva project details inside ignored `projects/`. Discover local tools rather than hardcoding a developer's paths or cloud credentials. Keep the Codex and Claude skill copies synchronized. Never publish private footage, transcripts or credentials with reusable skill files.

Before final video delivery, apply `.agents/skills/eddie-quality-check/SKILL.md` (or matching Claude copy). All required checks must pass against the exact export; missing listening or unresolved findings keep the file in REVIEW.
