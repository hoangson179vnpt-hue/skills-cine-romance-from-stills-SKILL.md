---
name: cine-romance-from-stills
description: Convert existing still images into a sequence of short cinematic romance video segments with motion prompts, continuity notes, and editing/audio guidance for later assembly. Use when creating romantic film or MV segments from photos and stitching them together.
---

# Cine Romance From Stills

Use this skill to turn a set of still images into short, emotionally coherent cinematic romance shots that can be generated separately and edited together afterward.

## Workflow

1. **Analyze Each Image & Lock Identity**
   - Identify subject expression, gaze direction, clothing, props, setting, lighting direction, and color palette from the source image.
   - Keep core identity and key visual details consistent with the original image so features do not warp.

2. **Assign Segment Role & Pacing**
   - Place each image/segment along an emotional arc (e.g., *opening atmosphere*, *intimate gaze/expression*, *sentimental detail*, *quiet pause*, *emotional peak/resolution*).
   - Keep individual AI clips short (typically 3–5 seconds) for cleaner motion and easier cutting.

3. **Write Motion Prompts (in English)**
   - Focus on subtle, motivated movement: slow camera moves (*slow push-in*, *gentle lateral drift*) and natural micro-motion (*hair or fabric moving in a soft breeze*, *subtle expression shift*, *soft light/bokeh movement*).
   - Specify focal length/framing (*35mm*, *85mm close-up*, *wide establishing*), lighting mood, and romantic color grading.
   - Avoid rapid camera whips or complex multi-subject actions that distort faces or scenes.

4. **Add Assembly & Sound Notes**
   - Specify how each segment connects to the next (cut on movement, match cut, soft dissolve, music beat) and suggest ambient sound/music cues.

## Output Format

For each segment, return:
- **Segment # & Duration:**
- **Emotional Role:**
- **Motion Prompt (EN):**
- **Stitching & Audio Notes:**
