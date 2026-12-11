# Sexy 18+ Video Gallery

A static, adults-only gallery of video clips. Open `index.html` or deploy this folder as a static site. The gallery shows 30 clips: twelve with original prompts and 18 with metadata awaiting their original prompts. Each clip can be previewed and downloaded directly.

**New prompts (10 Dec 2026):** See `prompts/new-sexy-prompts-2026-12-10.md` for the detailed 5-second prompts matching the latest 5 generated clips.

Each video card has a prompt section, also shown in the video preview, with a copy button and source link. Eight earlier clips are matched to original prompts by exact MP4 filename or verified byte-identical rename; four additional clips are matched to owner-supplied prompts by their opening frames. The 18 clips from 11 Dec 2026 are matched to the batch metadata by exact filename; the source file does not include their full prompts, so the gallery marks those prompts as missing. The separate MILF series references different filenames and is not assigned to them.

Git history checked on 11 Dec 2026: all 25 commits reachable from main and the first-frames-2026-10-26 tag, including deleted prompt files, historical gallery markup, and ZIP contents. [prompts-sexy.md](prompts-sexy.md) was restored unchanged from commit 49538e3 (25 Oct 2026); it was deleted in commit 34b7ec7 (27 Oct 2026). Its filename mappings recover prompts for Sexy Clip 01, 03, and 04. No matching video prompt was found for Sexy Clip 02, 05, 06, or 07; those four clips have been removed from the gallery.


## Batch added 11 Dec 2026

- Source metadata: [batch filenames and task IDs](prompts/seedance-1.5-pro-spicy-batch-2026-12-11.md), fetched from main at `7e06c0e51ee5c18e223894b39684ef6d0d90cc48`.
- All 18 listed MP4 files are present locally. Categories use explicit labels in filenames or original prompts, regardless of upload date. The gallery contains MILF (3), Asian (7), Hentai (5), Lesbian (5), Blonde (1), Latina (1), Chưa phân loại (8).
- Model: `bytedance/seedance-1.5-pro-spicy/image-to-video`; 720p, 5 seconds, 9:16, audio enabled.
- Credit ran out after video 18; videos 19–27 were not generated.
- Detailed original prompts are absent from the repository; the source refers to an earlier conversation. Add those exact prompts when provided.

Category navigation links jump to each section. Each section has its own carousel and scroll controls; existing video/prompt mappings are preserved.

Category corrections:
- Both earlier clips explicitly described as Asian in their original prompts are included in Asian.
- `03_classy_doggystyle.mp4` is unclassified: its source labels it “Quý cô”, without an explicit MILF category.
- Four earlier clips lack an explicit category in the available source. They remain unclassified pending owner confirmation; upload date does not determine category.

## Additional clips added 11 Dec 2026

Four new MP4 files are listed in [new clip metadata and the supplied prompts](prompts/new-clips-2026-12-11.md). All four owner-supplied prompts are attached to their matching clips, verified against their opening frames: prompt 1 → Seedance `1nm4q8`, prompt 2 → Seedance `vwwnvg`, prompt 3 → Hunyuan `a3b14w`, prompt 4 → `milf1.mp4` (originally Hunyuan `0apgrg`).

Filename changes are verified by matching complete file hashes, preserving existing prompts:

| Previous filename | Current filename |
|---|---|
| minimax-h3-max-rc8wvw-1.mp4 | asian1.mp4 |
| minimax-h3-c1597g-1.mp4 | blonde1.mp4 |
| minimax-h3-max-rf6ekc-1.mp4 | latina1.mp4 |

New category labels follow filenames supplied by the owner, including Blonde and Latina. Files without an explicit category retain the unclassified label.
