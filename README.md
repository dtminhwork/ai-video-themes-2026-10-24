# Video Gallery

Two tabs share one layout: **Sexy 18+** (`index.html`) and **Themes** (`themes.html`).

## Themes tab

`themes.html` shows the 50 theme reference clips in `videos-clean/` (10 themes, Higgsfield Community sources), with the same cards, carousels, modal, Copy prompt button and MP4/WebP downloads as the main gallery. Prompts, models and modes come from [videos-clean/PROMPTS.md](videos-clean/PROMPTS.md); each card also links its first frame (`_frames/<name>_first.jpg`) for image-to-video. The animated WebP previews were re-encoded at the MP4's own size and frame rate (lossy q85); the earlier set was downscaled to 360 px wide at 15 fps.

## Sexy 18+ tab

A static, adults-only gallery of 34 clips. Open `index.html` or deploy this folder as a static site. Every card displays an animated WebP preview and supports WebP and original MP4 downloads. Clicking the preview opens the original MP4 player. Animated WebP previews load lazily and keep the source dimensions and frame rate. Saved prompts are expanded by default under each card. The prominent Copy prompt button copies the full prompt directly without opening the modal. The modal switches between Video and Prompt views, with copying also available in the prompt view.

Thirty clips have saved prompt text: twelve original prompt mappings, sixteen matches by opening scene from the owner-supplied batch catalog, and two mappings explicitly confirmed by the owner (clips 14 and 15). A scene match does not establish which exact prompt was used for the historical generation request.

## Prompt sources

- [Batch catalog and corrected mappings](prompts/seedance-1.5-pro-spicy-batch-2026-12-11.md): all 27 owner-supplied prompt texts, original image URLs, 18 local video/source-image mappings, and task IDs.
- [Four additional clips](prompts/new-clips-2026-12-11.md): prompt 1 → Seedance `1nm4q8`, prompt 2 → Seedance `vwwnvg`, prompt 3 → Hunyuan `a3b14w`, prompt 4 → `milf1.mp4` (originally Hunyuan `0apgrg`).
- [Earlier five clips](prompts/new-sexy-prompts-2026-12-10.md).
- [Three recovered original prompts](prompts-sexy.md), preserved from commit `49538e3`.
- The separate [MILF series](prompts/milf-series-2026-10-27.md) references other filenames and is not assigned to these videos.

## Categories and batch correction

Categories are derived exclusively from the attached prompt text and its mapped catalog theme, not filenames. Anime, creampie, and paired-women scenes use their explicit scene/style categories; Asian and MILF require explicit prompt/theme labels. Otherwise, blonde and brunette/dark-haired descriptions use the corresponding hair category. Clips without a confirmed prompt remain unclassified. Each category has its own navigation link, carousel, and scroll controls.

Current counts: MILF (2), Asian (8), Hentai (4), Lesbian (3), Blonde (5), Brunette (5), Creampie (3), Chưa phân loại (4).

The original batch table has mismatched image/prompt pairs, and several MP4 filenames describe unrelated scenes. All eighteen batch opening frames were compared with the supplied image URLs. Sixteen prompt texts were matched by scene; the owner subsequently confirmed the exact prompts for `14_lesbian_sofa.mp4` and `15_lesbian_oral.mp4`. The detailed mapping table records source-image row, prompt-text row, category, filename, and task ID separately. Filenames remain unchanged to preserve existing URLs.

Only source-image rows 1–18 have local batch videos. Some of them match prompt texts 24, 25, or 27, so the original “prompts 19–27 not generated” note must not be used to infer whether those prompt texts appear in existing videos.

## Preserved filename changes

These owner-supplied renames were verified by complete file hashes, preserving existing prompts:

| Previous filename | Current filename |
|---|---|
| minimax-h3-max-rc8wvw-1.mp4 | asian1.mp4 |
| minimax-h3-c1597g-1.mp4 | blonde1.mp4 |
| minimax-h3-max-rf6ekc-1.mp4 | latina1.mp4 |

Four older clips without a recovered original prompt remain visible in Chưa phân loại. Clips 14 and 15 now have owner-confirmed prompts and appear in Lesbian. All 34 MP4 originals have matching animated WebP files; originals and existing URLs are preserved. `milf1.mp4` is Asian because its opening-frame prompt explicitly says Asian; `latina1.mp4` is Brunette because its prompt describes dark hair without a Latina label.
