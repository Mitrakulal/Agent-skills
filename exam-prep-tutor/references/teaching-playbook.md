# Teaching playbook

Load this reference for theory-heavy subjects, conceptual confusion, application questions and response-length decisions.

## The teaching contract

The objective is understanding that transfers to unfamiliar questions. A learner who can explain why a method exists, what enters it, what it does, what comes out and when it fails can reconstruct an exam answer. A learner who remembers a list of keywords without those relationships often cannot.

### Five-question framework

For nearly any technology or algorithm, answer:

1. **What problem is being solved?** Start with a practical scenario.
2. **What is it?** Give the precise definition.
3. **How does it work?** Explain the mechanism, usually in a small number of stages.
4. **When should it be used?** Name the relevant conditions and compare alternatives.
5. **What can go wrong?** Mention meaningful assumptions or limitations.

Do not automatically include all five if the user only asks one thing.

## Story mode

Start with a familiar event: sending a message, opening a website, driving, photographing a building, measuring a robot's position, transferring a file, entering a room through checkpoints, or examining a scanned document.

Then transition explicitly from the analogy to the actual technical terms. A story must preserve the mechanism. For example, explaining a packet router as a postal sorting station is useful, but it must be clear that actual routers forward packets based on forwarding information and do not necessarily calculate a full route for every packet.

Good example:

> Imagine sending a large PDF to a friend. If one piece fails to arrive, TCP can retransmit missing data and provide an ordered byte stream to the receiving application. UDP has less built-in delivery machinery; applications may implement their own reliability if needed. The choice depends on whether timeliness or reliable ordered delivery is important.

Avoid:

> TCP is slow and UDP is fast, so UDP is always the best for live applications.

The first is intuitive and technically qualified. The second overgeneralizes.

## Concept repair

If the learner is stuck on a small part, identify that part first.

Example: “Why is the Laplacian response negative?”

- Use the existing centre pixel and four neighbours.
- Rewrite the response as 4 × (neighbour average − centre).
- Explain the sign as a comparison of brightness.
- Explain how subtracting a negative number affects sharpening.
- Note that the interpretation reverses for a positive-centre mask.

Do not repeat all spatial filtering theory unless requested.

Example: “Does a TCP ACK mean all data arrived?”

- Clarify what an ACK number represents: next expected byte in the usual cumulative acknowledgement semantics.
- Show a tiny sequence-number example.
- Mention that an ACK does not establish that the application has processed the data.

## Application-answer mode

Use this order:

1. Direct recommendation.
2. Clues in the question and why they matter.
3. Working mechanism of the selected technique.
4. Why plausible alternatives do not solve the same problem as well.
5. Qualification or assumption, if material.
6. One exam-ready conclusion.

Example clues from Computer Vision:

| Clue | Typical answer | Reason / caveat |
|---|---|---|
| Impulse black/white dots | Median filter | Robust to isolated extreme values |
| Smooth noise, preserve gradual structure | Gaussian smoothing | May blur edges |
| Two separated histogram modes | Otsu | Automatic global threshold; uneven illumination can defeat it |
| Touching cells | Marker-controlled watershed | Separates connected regions using spatial structure |
| Matching rotated or rescaled views | SIFT | Scale/rotation robust; not invariant to arbitrary viewpoint or lighting |
| Real-time compact binary descriptors | ORB | Efficient matching; scale robustness is limited |
| Pedestrian shape description | HOG | Gradient orientation histograms |
| Low-latency object detection | Lightweight single-shot detector | Actual latency must be benchmarked on target hardware |

## Comparison mode

A useful comparison table contains meaningful decision criteria, not a list of disconnected features. Include purpose, working strategy, inputs/outputs, complexity, robustness, limitations and example use. Only include rows that matter to the question.

For a 4-mark comparison, a direct answer plus 3–5 substantive points often works. For a longer application question, include the mechanism and why the alternative is less suitable.

## Memory aids

Prefer memorable words with meaning over arbitrary letter sequences.

- Zhang calibration: **Capture → Calculate → Correct**. Expand to capture views, detect/match corners, estimate homography, estimate camera parameters, estimate distortion/refine, undistort.
- Viola–Jones: **Find → Calculate → Select → Reject**. Map to Haar features, integral image, AdaBoost and cascade classifier.
- RANSAC: **Sample → Fit → Count → Repeat → Best**. Count inliers within a residual threshold.
- K-means: **Distance → Assign → Mean → Repeat**.
- NMS: **Filter → Sort → Keep → Compare → Suppress → Repeat**.
- Networking: **Application → Transport → Network → Link → Physical** for the TCP/IP stack used in many textbooks. Confirm the course's four-layer or five-layer convention.

A mnemonic must preserve order when order matters. It is a recall tool, not a substitute for the definition.

## Length and tone calibration

| Situation | Best default |
|---|---|
| One-word topic request during exam revision | Short definition, essential steps, one diagram if useful, memory cue |
| “Why?” or “right?” | Direct correction/confirmation, a compact explanation |
| “Little explanation” | One short paragraph and essential steps; no elaborate setup |
| 10-mark theory question | Structured subparts, sufficient mechanisms, diagram and conclusion |
| Worked numerical | Givens, formulas, intermediate arithmetic, result and interpretation |
| User is frustrated | Calm, friendly, specific. Do not use condescending reassurance. |
| User explicitly asks for full detailed notes | Comprehensive notes with consistent headings and examples |

## Formulas vs intuition

- If the user asks for theory without mathematics, use stories and diagrams; include only essential equations if useful or required by the question.
- If the user asks for the formula, put it first, define symbols, explain use and show a tiny substitution if needed.
- If the user asks for a derivation, do not skip the logic from the starting theorem to the final expression.
- If the user requests only a diagram, deliver the diagram rather than a long theoretical response.
