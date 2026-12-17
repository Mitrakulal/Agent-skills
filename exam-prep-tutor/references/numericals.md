# Numerical-solving protocol

Use for engineering calculations, iterative algorithms, formula revision and interpretation.

## A reproducible solution

1. Copy the exact givens. Do not change input data to simplify the calculation unless clearly introducing a separate example.
2. Identify the required output and the formula, including assumptions.
3. Explain the operation: arithmetic, element-wise product and sum, row-by-column multiplication, sorting, comparison, or iteration.
4. Show substitution and intermediate values. Use consistent symbols and units.
5. Check arithmetic independently and compare against obvious bounds or invariants.
6. State the final answer and what it means. Answer every requested classification or conclusion.

When a table is repetitive, work the first row in full, fill remaining rows, then summarize the final choice. Do not make a learner repeat redundant prose for every row if the pattern is clear.

## Critical calculation conventions

### Matrices and image filters

- Spatial linear filters use corresponding pixel × kernel coefficient products, summed over the neighbourhood. True convolution flips the kernel; symmetric kernels give the same result as correlation.
- A normalized kernel already includes its scale factor. For the common 3×3 Gaussian kernel (1/16) times [[1,2,1],[2,4,2],[1,2,1]], sum the products of the integer weights and divide once by 16. Do not divide by 16 again if the weights were already normalized.
- A 3×3 mean filter divides by 9. A median filter sorts values and chooses the middle value (or the documented convention for even windows).
- For negative-centre Laplacian masks, sharpening is original minus response; for positive-centre masks, original plus response. Respect the exact mask and formula supplied. For a negative-centre four-neighbour mask, response = sum of four neighbours − 4 × centre. Zero response does not prove an entire neighbourhood is uniform; linear intensity ramps can also yield zero.
- Geometric transforms and camera projection use ordinary matrix multiplication. For column-vector convention, the first transformation is rightmost. For perspective coordinates, divide by the homogeneous scale after multiplying. State coordinate direction/sign convention for rotations.
- Camera coordinates and world coordinates are not interchangeable. Apply R and t first when required. A single calibrated pixel maps to a ray, not a unique 3D point without additional depth or scene constraints.

### Histograms and clustering

- Verify that frequencies sum to the stated pixel count.
- Histogram equalization: cumulative distribution × (L−1), with the rounding rule specified. Some formulations subtract the minimum nonzero CDF; follow the requested convention rather than mixing methods.
- Otsu: use a consistent split, e.g. class 0 contains levels ≤ T, class 1 > T. Do not evaluate empty classes. Maximize between-class variance. If there is a tie, report it or apply a specified tie-breaking rule.
- K-means: assign each sample to its nearest centroid, then update each centroid to its assigned mean. An iteration comprises both steps. In 1-D Euclidean distance is absolute difference. State tie/empty-cluster convention when relevant. Stop after the requested number of iterations.

### Object detection and model evaluation

- Bounding boxes: use the specified coordinate convention. Standard continuous/half-open area is (x2−x1)(y2−y1); inclusive integer pixel conventions may use +1. Do not mix them.
- Intersection width = max(0, min(x2A,x2B)−max(x1A,x1B)); similarly for height. Union = A+B−intersection. IoU must be between 0 and 1 for nonempty valid boxes.
- In evaluation, IoU compares prediction with ground truth; qualifying as a true positive also normally requires correct class and one-to-one matching. If a question explicitly defines TP solely by IoU, apply that simplified rule.
- In class-wise NMS, confidence filtering is separate preprocessing. Keep the highest-confidence remaining box, suppress lower-scoring same-class boxes whose IoU with it exceeds the chosen threshold, then repeat. Different implementations may use ≥ instead of >; state the convention. A high IoU suggests a duplicate; it is not proof that the boxes refer to the same real object.
- Precision = TP/(TP+FP), recall = TP/(TP+FN). Handle zero denominators as specified. PCA retained variance is the cumulative sum of selected eigenvalues divided by total eigenvalues; choose the minimum number satisfying the threshold.

### Computer Networks calculations

- Distinguish bits and bytes, b/s and B/s, decimal network prefixes (e.g. 1 Mbps = 10^6 bits/s) and binary storage units. Write the convention if the problem is ambiguous.
- Transmission delay = packet size in bits / link rate in bits per second. Propagation delay = physical distance / propagation speed. Total delay may include queueing and processing. Store-and-forward delay must include every applicable link.
- Stop-and-wait utilization: under a simple no-error model with negligible ACK transmission and processing, U = T_tx/(T_tx+2T_prop). State assumptions if using the shortcut.
- CRC: append generator degree zeros, divide using XOR (not subtraction with borrows), then append the remainder. Receiver checks remainder. A zero syndrome indicates no detected error, not proof of no error.
- Subnetting: identify prefix length, network address, broadcast address, and host range if requested. For conventional IPv4 networks usable hosts = 2^(32−prefix)−2; /31 and /32 have special semantics. Do not apply the formula blindly.
- Routing algorithms: Dijkstra requires nonnegative link costs; Bellman-Ford/distance-vector updates use costs via neighbours. Use the exact graph, source, cost matrix and infinity convention provided.
- Throughput cannot generally exceed the bottleneck link; distinguish actual throughput from nominal capacity and goodput.

## Interpretation prompts

When a learner asks about the conclusion, explain the mapping from number to decision:

- “Negative / positive / zero” → what changes physically or mathematically? Does the sign depend on convention?
- “Large / small” → large relative to what threshold, range or baseline? Avoid inventing a universal cutoff.
- “Why stop here?” → the question's iteration count, convergence condition, or first sufficient threshold.
- “Why use max/min?” → relate the operation to geometry or ordering.
- “Is this correct?” → verify the calculation independently, not merely whether the answer looks plausible.

## Exam-ready quick format

**Given:** ...

**Formula:** ...

**Substitute:** ...

**Intermediate table (if needed):** ...

**Answer:** ... units.

**Conclusion:** one sentence connecting the result to the question.
