# Muse AI Limitations

Practical limitations of Muse AI (Meta's personal AI agent), documented from real production use making films and viral shorts (December 2026).

## Video generation limits (observed)
- Daily limit: about 54 clips per day (hit exactly at 54 clips on two separate days). Rolling 24-hour window, not a midnight reset.
- Weekly limit: about 180-200 clips per week; the weekly cap hits before 7 x 54, so sustainable pace is roughly 25-28 clips/day.
- Per-message limit: maximum 6 videos per user message, so long films are made in rounds.
- Clip length: roughly 10 seconds per clip (longer scenes need stitching); dialogue-heavy clips can run longer but less predictably.
- After a limit error, retrying does not help; test with one clip after the reset window.

## Image generation limits
- Maximum 4 image calls per response.
- Character consistency drifts: faces, outfits, and small props (e.g. a scarf that must stay on the right wrist) move between generations, so every keyframe needs checking before animating.

## Other practical constraints
- No official Muse-to-Muse API: two Muse accounts cannot connect directly; a shared-folder message bridge is the workaround.
- muse.ai is blocked inside Muse's own browser, so it cannot sign in to another Muse account.
- Some video requests fail under country/region restrictions and cannot be retried.
- Voice/TTS quotas on free tiers (e.g. Gemini) throttle quickly; Urdu voicing may be unavailable in the built-in voice tool.
- Uploads to Google Drive work well, but always check for duplicates before re-uploading.

## Workarounds that help
- Character sheets as reference in every clip for consistency.
- Stitch 10-second clips with ffmpeg; verify durations with ffprobe before reporting progress.
- Keep a resume file with remaining prompts so production restarts instantly after a limit reset.
- Plan weekly clip budget first; save clips for final scenes.

*This is a personal observation log, not official documentation. Limits may change.*
