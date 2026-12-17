# Exam diagram guide

A diagram is useful when the learner must understand a process, a spatial relationship, a protocol exchange or a transformation. The goal is a diagram that can be reproduced with a pen in a few minutes.

## Choose the right diagram

| Concept | Diagram type | Required content |
|---|---|---|
| Algorithm pipeline | Flowchart | Ordered stages, input, output, decisions if present |
| OSI/TCP-IP | Layer stack | Layer names, data units where relevant, direction of encapsulation |
| TCP handshake | Sequence diagram | Client/server lifelines, SYN, SYN-ACK, ACK and sequence numbers if needed |
| Routing | Weighted graph | Nodes, link costs, selected path; direction if relevant |
| Sliding window | Timeline or grid | Sequence numbers, sender/receiver windows, lost frames if relevant |
| Pinhole projection | Geometry | Optical centre, image plane, axes, focal length, object depth and projected point |
| Frequency filtering | Signal flow and response plot | Image/kernel transform, multiplication, inverse transform; cutoff and axes |
| Morphology | Binary grids | Original, structuring element, origin, output and boundary convention |
| Object detection | Overlapping boxes | Actual box geometry, intersection, labels, confidence if applicable |
| RANSAC | Scatter and model | True input points, model, inlier threshold and outliers |
| Calibration | Camera and planar patterns | Different plane orientations, known corner correspondences, calibration stages |

## Construction rules

- Prefer one meaningful diagram over several decorative ones.
- Label axes, units and directions. For line plots, show the actual mathematical shape and cutoff location.
- Use consistent colors or line patterns for categories; the explanation must remain understandable in monochrome.
- For a protocol timeline, time moves downward; arrows point from sender to receiver. Label messages accurately.
- For a 3D concept, a 2D cross-section can be clearer than a perspective drawing. Explicitly state which plane or axes are being shown.
- For a grid, preserve the exact matrix size and cell values. Explain what foreground and background mean.
- For decision flowcharts, mark branches (yes/no, pass/fail), and ensure both branches lead somewhere sensible.
- For classroom diagrams, avoid unnecessary UI, long titles, excess labels and complicated graphics.

## Available visual formats

If the platform supports rendered SVG, Mermaid, native diagrams or plotting, provide a visible diagram. If it supports generating a requested image artifact, use the appropriate image tool. If rendering is unavailable, use a simple ASCII drawing and give concise instructions to draw it by hand. Never promise that an unavailable tool will render something.

Use real measurements for specific questions. An illustrative drawing should be identified as such; don't present invented confidence scores or performance numbers as experimental results.

## Diagram verification

Before delivering, compare the diagram with the explanation:

- Is every ray, arrow or data point placed correctly?
- Are signs, units and labels consistent with the derivation?
- Is the diagram consistent with the supplied input rather than an unrelated example?
- Does the sequence reflect causality and timing?
- Are all essential parts visible at a small screen width?

For Zhang's method, multiple rotated pictures of a checkerboard may communicate the idea, but the actual calibration requires suitable changes in plane orientation, not merely in-plane rotation. For pinhole projection, distinguish a physical inverted plane from a virtual plane in front of the optical centre. For networking stacks, distinguish an end-to-end transport relationship from hop-by-hop link delivery.
