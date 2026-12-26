# Muse AI Limitations

Practical limitations of Muse AI (Meta's personal AI agent), documented from real production use making films and viral shorts (December 2026).

![Video limits](assets/video-limits.png)

## Video generation limits (observed)

- **Daily limit: about 54 clips per day** — hit exactly at 54 clips on two separate days. Rolling 24-hour window, not a midnight reset.
- **Weekly limit: about 180–200 clips per week** — the weekly cap hits before 7 × 54, so the sustainable pace is roughly 25–28 clips/day.
- **Per-message limit: maximum 6 videos per user message**, so long films are made in rounds.
- **Clip length: roughly 10 seconds per clip** (longer scenes need stitching); dialogue-heavy clips can run longer but less predictably.
- After a limit error, retrying does not help; test with one clip after the reset window.

### Examples made within these limits

| Surreal CGI short (21s) | Satisfying embroidery short (58s) | Love story film draft (81s of 160s) |
|---|---|---|
| ![Sinkhole turtle](assets/sinkhole-turtle.gif) | ![Leaf embroidery](assets/leaf-embroidery.gif) | ![Aakhri Khat](assets/aakhri-khat.gif) |

The love story stopped at 81s when the weekly limit ran out — a live example of the cap above.

## Image generation limits

![Consistency drift](assets/consistency-drift.png)

- **Maximum 4 image calls per response.**
- **Character consistency drifts**: faces, outfits, and small props (e.g. a scarf that must stay on the right wrist) move between generations, so every keyframe needs checking before animating.
- Animal/cartoon characters can accidentally be turned into humans if the prompt is not explicit.

## Audio and voice limits

- Free-tier TTS quotas (e.g. Gemini) throttle quickly — 47 of 348 lines before throttling in one film edit.
- Urdu voicing may be unavailable in the built-in voice tool.
- Generated dialogue timing can differ slightly from subtitle timings.

## Connectivity limits

- **No official Muse-to-Muse API**: two Muse accounts cannot connect directly; a shared-folder message bridge is the workaround.
- **muse.ai is blocked inside Muse's own browser**, so it cannot sign in to another Muse account.
- Some video requests fail under **country/region restrictions** and cannot be retried.
- No Veo/video model on some Gemini API keys, so Gemini cannot fill in missing clips.

## Workflow limits

- Uploads to Google Drive work well, but always check for duplicates before re-uploading.
- Long sessions consume many tokens; short commands and one chat per task help.
- Footage durations and shot counts must be verified (ffprobe) — reported numbers can be overstated.

## Workarounds that help

- Character sheets as reference in every clip for consistency.
- Stitch 10-second clips with ffmpeg; verify durations with ffprobe before reporting progress.
- Keep a resume file with remaining prompts so production restarts instantly after a limit reset.
- Plan the weekly clip budget first; save clips for final scenes.
- Test with ONE clip after a limit error instead of retrying blindly.

---

*This is a personal observation log, not official documentation. Limits may change.*


## Reporting a New Limit

Hit a limit that is not listed here? Open an issue using this template so the observation is easy to verify and merge into the log:

```markdown
**What I tried:** (task, tool or model, approximate size/length)
**What happened:** (exact error or behavior, how many attempts before it stopped)
**When:** (date and time, and whether it reset — for example, next day or next week)
**Workaround:** (what helped, or "none found yet")
```

Please remove private details (account names, file contents, API keys) before posting. One limit per issue keeps the log searchable.
