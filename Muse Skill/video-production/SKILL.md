# Muse video production

Use when planning, building, QC-ing or promoting an explainer, documentary,
teacher tutorial, animated dialogue, or funnel Short.

## Workflow
1. **Truth-check first.** Verify the premise, dates, numbers and provenance
   before scripting. Viral advice and quoted claims are checked, not copied.
   Keep a claim audit: claim, source, date, URL/DOI/timestamp, licence, caveat.
2. **Package before production.** Title + thumbnail are two different
   curiosity hooks. Thumbnail: big recognisable face/subject, <=7 words,
   readable at 320px. Shorts title: named entity + plot question, number second.
   Hunting references/ideas: rank by outlier ratio (views ÷ median views of
   comparable recent uploads on that channel, same format/age, >=3
   comparators), recorded with absolute views and age; ~>=3x flags study,
   truth-check decides. Apply to own channel when picking formats to repeat.
3. **One thesis, linear spine.** Insider/confession hook in 5s, claim ->
   receipt -> plain English -> implication, caveat at full weight (never a
   footnote), binary closing question. Tutorials: finished result in 30s,
   spoken roadmap, chapters.
4. **Show, don't transcribe.** On-screen words are the exception: key number,
   labels, <=3-word punch, source tag. Evidence large, yellow highlight
   progressing word-by-word as spoken. Real screenshots/URLs; recreated cards
   labelled recreated; anonymous sources said so on screen.
5. **Footage-first.** Recognisable subject in action in 0-2s (Shorts) /
   opening beat (long-form), short, credited, object of commentary. For your
   own simulations, crop/composite the actual animation — never redraw what
   already exists, never rebuild in Blender what footage already shows.
6. **Productive noticing.** Freeze real footage at the decisive state,
   phase-lock the graph to it, draw the inference (dotted connector to the
   graph point, dotted line to the consequence, slope/tangent labelled).
   Check the physics of the frozen frame before labelling it.
7. **Kinetic craft.** Sections as pure function of time; word-timed beats
   (anticipate 0.1-0.2s); seamless joins (open from previous last frame, end
   mid-motion); ~20s opening sample first; contact-sheet self-review;
   sparse licence-verified/synthesised SFX on visual events; script-change
   gate before re-voicing.
8. **Voices.** Chatterbox Expressive for narrator and both dialogue speakers
   (teacher calm natural pitch; student younger = higher pitch + more
   exaggeration). Never clone a rejected voice's reference — engine name does
   not change timbre. Sample new voices for the creator's ear first. Speaking
   face large, name strap, expressions/gestures; mouth driven by audio,
   **0 mouth-open frames in silence**; narrator avatar hidden during dialogue.
9. **QC the whole cut.** Contact sheet + full-res frames + loudness (~-16 LUFS)
   + black-segment + sync audit + depiction check (right entity, count, icon
   per item, units converted, phenomenon animated). Metrics never substitute
   for craft; creator watches before upload.
10. **Publish/promote only on explicit approval.** Unlisted first unless told
    public. AI disclosure for synthetic voices/animation. Blog post with embed
    near top; social posts with 3-4 frames, hashtags on X; verify live on the
    destination, not the scheduler. Pin/Related Video/end screen are Studio taps.
    Before upload, run mechanical checks on the kit: title <=100 chars with
    entity+question in roughly the first 40-50 (phone truncation); chapters
    start 00:00, >=3, ascending, >=10s each; description <=5,000 chars with
    resolving source/credit links; tags <=~500 chars total; <=15 hashtags
    (first three display); captions present; playlist chosen.
11. **Post-launch: diagnose, then autopsy.** At 24h/7d classify impressions
    -> CTR -> retention before changing anything (one variable at a time).
    At 7d, retention-drop autopsy on recent long-form: Analytics API data
    (never hand-transcribed), steepest falls ranked against the video's own
    median per-interval slide (intro slide excluded), transcript + visual
    state pulled at each drop, one named cause each. Log to a persistent
    retention-notes file; the next script brief must read it and state how
    it avoids the top recurring causes, verified on the following video.

## Formats
- Documentary explainer 8-20 min (watch-hours), dense news report 5-7 min,
  teacher tutorial (searchable task), animated dialogue (easy lines, one idea
  per line, speakers answer each other), funnel Short native portrait
  1080x1920, 12-18s ideal, one misconception, Related Video to long-form.
- Editorial-grid list/demo Short (approved 23 Dec 2026): off-white
  editorial layout, heavy headline with one lime word, rounded hero
  window of actual clean footage (no burned-in labels) with lime
  progress bar, numbered card grid with lime NOW highlight stepping
  per beat, last card featured; fewer cards (2x3) or larger type so
  card text reads on a phone. For capability demos/list Shorts/promo/
  chapter menus — not documentary, dialogue, or productive noticing.
- Shorts are discovery only (zero qualified watch-hours); judge formats over
  10-15 Shorts by retention/clicks, not 1.5h views.

## Free local toolchain
HyperFrames/Remotion (HTML/Canvas motion), FFmpeg, PIL/OpenCV, Three.js/
Blender (new 3D subjects only), Chatterbox Expressive (voice), Kokoro
(fallback bulk only), faster-whisper (ASR QC), yt-dlp (own/reference media),
Rhubarb (lip-sync). Paid services parked unless explicitly excepted.
Bundled SFX/music libraries without per-file licence provenance: do not reuse.
