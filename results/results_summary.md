# Results and Interpretation

## Final Pipeline Outcome

From the presentation and report, the final multimodal pipeline achieved the following overall metrics on the `ENG vs IND` T20 full match:

- Precision: `93.4%`
- Recall: `79.2%`
- F1-score: `85.7%`
- Mean alignment error: `5.8 seconds`

These results indicate that the system is highly precise and reasonably complete, with the main bottleneck being missed events rather than too many false positives.

## Class-wise Performance

The presentation reports:

- Sixes: `TP 20`, `FP 2`, `FN 1`, `F1 93.0%`
- Fours: `TP 26`, `FP 0`, `FN 3`, `F1 94.6%`
- Wickets: `TP 18`, `FP 2`, `FN 4`, `F1 85.7%`
- DRS / Dropped catches: `TP 8`, `FP 2`, `FN 7`, `F1 64.0%`

The report shows the same strong overall precision but a slightly different class-wise table for some categories. That likely reflects revision differences between the report and presentation versions.

## Interpretation

### What worked well

- The multimodal design improved robustness over any single cue.
- Scoreboard OCR gave semantically meaningful event labels.
- Audio helped align event timing more precisely.
- Targeted LLM verification recovered events like DRS reviews and dropped catches that are hard to detect through OCR or audio alone.
- FFmpeg-based clipping with scene-boundary snapping improved watchability of the generated highlights.

### Why precision is high

Precision stays high because the pipeline includes several filtering stages:

- OCR persistence filtering
- rule-based score validation
- targeted LLM verification
- replay suppression

Together, these reduce false triggers from transient OCR mistakes, replay commentary, and noisy crowd bursts.

### Why recall is lower than precision

The report identifies the main recall losses as:

- missed fours
- delayed scoreboard updates
- OCR failures on difficult overlays
- ambiguous commentary or weak crowd reaction

This is a common and believable failure pattern for a modular sports-video system.

## Explored Alternatives

### YouTube most-replayed baseline

- Precision: `70.0%`
- Recall: `15.4%`
- F1-score: `25.2%`

Interpretation:

- Elegant idea, but only works for popular uploads with populated replay heatmaps.
- Not suitable as a general highlight generator.

### Optical flow fallback

Interpretation:

- Motion intensity can catch activity spikes.
- In practice, it is slow and noisy.
- It also lacks semantic meaning and confuses replays, pans, and broadcast graphics with true cricket events.

### Scoreboard-only baseline

Interpretation:

- Strong for clear score-changing events like fours, sixes, and wickets.
- Misses semantically rich events such as DRS, dropped catches, and milestones.
- This justifies adding audio and LLM reasoning.

## Limitations

The presentation highlights five main limitations:

- OCR failures on low-contrast or animated overlays
- crowd bias and stadium dependence in audio
- LLM non-determinism
- occasional scene-boundary snapping errors
- sequential model loading on limited GPU memory

## Future Work

- fine-tune the OCR head on domain-specific scoreboard crops
- replace hand-tuned audio weights with a learned classifier
- add celebration pose detection
- support real-time streaming inference
