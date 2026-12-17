# Examples: Computer Vision tutoring

These are self-contained demonstration answers inspired by the tutoring conversation. They are not a syllabus, an official answer key or a guarantee of exam questions.

## Example 1 — A small follow-up doubt

**Learner:** For Gaussian filter, multiply, add and then divide by 16, right?

**Tutor:** Exactly, for the standard 3×3 kernel:

\[
K=\frac{1}{16}\begin{bmatrix}1&2&1\\2&4&2\\1&2&1\end{bmatrix}
\]

Multiply corresponding pixel values and integer weights, add the nine products, then divide by 16. Replace the centre pixel with the result. The denominator is 16 because the integer weights sum to 16. If you used already-normalized weights, don't divide again.

**Contrast:** Spatial filtering uses element-wise multiplication followed by a sum; geometric transformation matrices use row-by-column multiplication.

## Example 2 — Interpret a Laplacian response

**Question:** A 3×3 image is [[10,20,10],[30,50,30],[10,20,10]]. Apply the mask [[0,1,0],[1,−4,1],[0,1,0]] and sharpen the centre.

**Solution:**

\[
R=20+30+30+20-4(50)=-100
\]

\[
g=50-(-100)=150
\]

Why negative? The centre (50) is brighter than the four-neighbour average (25). The negative-centre kernel measures four times the difference between that average and the centre. A positive response with this mask means the centre is darker than the neighbouring average. A zero response means the centre equals the average, not necessarily that the entire region is uniform.

The magnitude 100 indicates a substantial local response in this example; there is no universal cutoff. Subtracting the negative response makes the bright centre brighter and increases local contrast. If output range is restricted to 8-bit intensities, clip or otherwise handle the output as instructed.

**Recall:** Negative-centre mask → subtract response. Positive-centre mask → add response.

## Example 3 — Story mode: Fourier filtering

**Learner:** I know convolution. Why Fourier transform?

**Tutor:** Imagine a photograph of a building against a clear sky. The sky changes gradually (low spatial frequencies); window edges and fine textures change rapidly (high spatial frequencies). The Fourier transform represents the image through its frequency components. It doesn't remove noise by itself. A filter changes the frequency components, and the inverse transform reconstructs the image.

Convolution theorem: spatial convolution corresponds to frequency-domain multiplication. With appropriate padding for linear convolution,

\[
G(u,v)=F(u,v)H(u,v),\qquad g=\mathcal F^{-1}(G).
\]

A low-pass filter preserves smooth content and reduces fine variations; it may blur details. A high-pass filter emphasizes edges and fine structure; it can amplify noise. An ideal low-pass cuts off sharply, a Butterworth transition is adjustable by order, and a Gaussian transition is smooth.

**Diagram:** image → FFT; padded kernel → FFT; merge into multiply → inverse FFT → crop/output.

## Example 4 — Application-based theory: touching cells

**Question:** A microscopy image has touching circular cells. Select global thresholding, K-means or watershed.

**Answer:** Marker-controlled watershed is the most suitable of these techniques. Thresholding can separate cells from background, but touching cells may remain connected. Intensity-only K-means may assign equally bright cells to the same cluster. Watershed can separate connected objects by forming boundaries between regions grown from cell-centre markers.

Imagine filling valleys with water: each basin starts filling independently; when flooding regions meet, a separating boundary is created. For cells, threshold and clean the foreground, compute a distance transform, identify reliable markers, and apply watershed to a suitable topographic surface (such as the negative distance map). Marker selection matters; poorly chosen markers can over- or under-segment cells.

**Diagram:** touching cells → binary mask → distance map → markers → watershed boundaries → separated cells.

## Example 5 — K-means worked numerical

**Given:** X = {20,25,90,95,22,88}, K=2, c1=20, c2=90. Perform one iteration.

| x | Distance to c1 | Distance to c2 | Assigned cluster |
|---:|---:|---:|---|
| 20 | 0 | 70 | 1 |
| 25 | 5 | 65 | 1 |
| 90 | 70 | 0 | 2 |
| 95 | 75 | 5 | 2 |
| 22 | 2 | 68 | 1 |
| 88 | 68 | 2 | 2 |

New c1=(20+25+22)/3=22.33. New c2=(90+95+88)/3=91.

One iteration includes both assignment and centroid update. Stop because the question requests one iteration.

## Example 6 — IoU calculation

A=(50,50,150,150), B=(70,60,170,160). Under standard continuous box area convention, A and B each have area 10,000 px².

Intersection coordinates = (max(50,70),max(50,60),min(150,170),min(150,160)) = (70,60,150,150).

Intersection = 80×90=7,200 px²; union = 10,000+10,000−7,200=12,800 px².

IoU=7,200/12,800=0.5625. The prediction meets the question's threshold IoU≥0.5, so qualifies under the stated simplified TP rule.

**Recall:** max of starting corners, min of ending corners; clamp intersection dimensions to zero; intersection ÷ union.

## Example 7 — Short mnemonic request

**Learner:** Shortcut for Zhang's calibration diagram?

**Tutor:** Remember the three Cs:

- **Capture:** checkerboard views → detect and match corners.
- **Calculate:** homographies → intrinsic and per-view extrinsic parameters.
- **Correct:** distortion estimation and reprojection-error refinement → undistortion.

Three suitable views are a theoretical minimum for the unrestricted five-parameter intrinsic matrix in the usual planar homography approach; more diverse views are useful in practice.

## Example 8 — Numerical result with minimum threshold

Eigenvalues: 850, 430, 95, 25, 10. Target: 95% cumulative variance.

Total=1410. Target eigenvalue sum=0.95×1410=1339.5.

| Retained PCs | Cumulative sum | Retained variance |
|---:|---:|---:|
| 1 | 850 | 60.28% |
| 2 | 1280 | 90.78% |
| 3 | 1375 | 97.52% |
| 4 | 1400 | 99.29% |
| 5 | 1410 | 100% |

The first three PCs are the minimum that meet the target. Retained variance is not the same as face-recognition accuracy.
