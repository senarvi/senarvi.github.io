---
title: "Training and evaluation of models that predict oriented bounding boxes"
math: true
---

The sides of an ordinary bounding box are aligned with the image axes. This can be a poor fit for long and narrow objects. For example, trucks and ships may occupy large axis-aligned rectangles in an aerial image when they are aligned diagonally.

A common representation for oriented boxes consists of the center coordinates, width, height, and rotation angle:

<div>$$
(x, y, w, h, \theta)
$$</div>

Compared to an axis-aligned box, this adds just one scalar. However, it has a big effect on how we compute the regression loss, match predictions to targets, and evaluate the model.

The angle describes the direction of one side of the rectangle. It's constrained to a range, for example <span>$[0, \pi)$</span>, to avoid ambiguity in the angle. Calculating the regression loss is still not that simple. A direct difference between angles treats values close to <span>$\pi$</span> as far from <span>$0$</span>, even though they describe almost the same rectangle. The same rectangle can also be represented in two ways by swapping width and height.

One alternative is to encode the angle as a double-angle vector:

<div>$$
(\cos 2\theta, \sin 2\theta)
$$</div>

This representation is unchanged by adding <span>$\pi$</span> to the angle. The predicted vector can be normalized and compared with the target vector, for example using their dot product. The vector representation avoids the wraparound at the ends of the angle range. It does not remove every ambiguity: a square has no uniquely meaningful orientation, and swapping width and height still needs to be handled by the chosen box convention.

## Training the detector

For anchor-based detectors, anchors can also have different orientations. Matching a target to an anchor then depends on both shape and angle. For anchor-free detectors, the model can predict the angle directly at locations associated with the object. Either way, assignment should use the same geometry that the detector is expected to predict.

As described above, angle-vector representations avoid the discontinuity caused by comparing raw angles across the range boundary. One example is H2RBox-v2 with the Unit Cycle Resolver (UCR) proposed in [RSAR (Zhang et al., CVPR 2025)](https://arxiv.org/abs/2501.04440). They encode the angle with cosine and sine components and constrain the predicted encoding to the unit circle. MMRotate's Rotated FCOS implements the Phase-Shifting Coder proposed by [Yu and Da (CVPR 2023)](https://arxiv.org/abs/2211.06368). Rather than predicting just <span>$(\cos 2\theta, \sin 2\theta)$</span>, its single-frequency version predicts three cosines with phase offsets of <span>$0$</span>, <span>$2\pi/3$</span>, and <span>$4\pi/3$</span>. This is a redundant code: the decoder combines the three values to recover the angle phase, and their combined magnitude indicates whether the phase prediction is reliable.

Another approach is to compare the predicted and target rectangles through their overlap or another geometric distance. Ultralytics YOLO uses ProbIoU for OBB matching and box regression. A rectangle has equivalent parameterizations. For example, suppose the ground-truth target is <span>$(w=4,h=2,\theta=0)$</span>. It describes the same rectangle as <span>$(w=2,h=4,\theta=\pi/2)$</span>. If the model predicts an angle closer to <span>$\pi/2$</span>, they swap the target width and height and add <span>$\pi/2$</span> to the target angle.

## ProbIoU

Despite its name, ProbIoU does not measure the intersection over union of two rectangles. It is a similarity measure between two Gaussian distributions, introduced by [Llerena et al.](https://arxiv.org/abs/2106.06072).

To compare two oriented boxes, ProbIoU first converts each box into a two-dimensional Gaussian distribution. The box center becomes the Gaussian mean, and its width, height, and angle determine the covariance matrix:

<div>$$
\boldsymbol{\mu} =
\begin{bmatrix}x\\y\end{bmatrix},
\qquad
\boldsymbol{\Sigma} =
R(\theta)
\begin{bmatrix}w^2/12 & 0\\0 & h^2/12\end{bmatrix}
R(\theta)^T.
$$</div>

Here <span>$R(\theta)$</span> is the rotation matrix for the box angle. The covariance describes how the Gaussian spreads around the box center. A long, narrow box has more variance along its long axis, and rotating the box rotates the covariance as well.

ProbIoU compares the two Gaussians using the *Hellinger distance*, <span>$H$</span>. This distance is zero for identical distributions and approaches one as their overlap decreases. Subtracting it from one gives a similarity score:

<div>$$
\operatorname{ProbIoU} = 1 - H.
$$</div>

Ultralytics uses <span>$H$</span> as the overlap term in its OBB regression loss, so this term minimizes the Hellinger distance between the predicted and target Gaussians. For Gaussians, the Hellinger distance can be computed from the Bhattacharyya distance, which has a closed-form expression:

<div>$$
\begin{aligned}
H &= \sqrt{1 - \exp(-D_B)}\\
D_B &= \frac{1}{8}\Delta\boldsymbol{\mu}^T
\bar{\boldsymbol{\Sigma}}^{-1}\Delta\boldsymbol{\mu}
+ \frac{1}{2}\ln\left(
\frac{\det\bar{\boldsymbol{\Sigma}}}
{\sqrt{\det\boldsymbol{\Sigma}_1\det\boldsymbol{\Sigma}_2}}
\right)\\
\Delta\boldsymbol{\mu} &= \boldsymbol{\mu}_1 - \boldsymbol{\mu}_2\\
\bar{\boldsymbol{\Sigma}} &= \frac{\boldsymbol{\Sigma}_1 + \boldsymbol{\Sigma}_2}{2}
\end{aligned}
$$</div>

## Evaluation

For axis-aligned boxes, Intersection over Union (IoU) is the intersection area divided by the union area. For oriented boxes, the same definition applies, but the intersection must be computed between the rotated rectangles:

<div>$$
\operatorname{IoU}(A, B) =
\frac{\operatorname{area}(A \cap B)}
     {\operatorname{area}(A \cup B)}
$$</div>

For axis-aligned boxes, the intersection is itself a rectangle. We can find its width and height by comparing the coordinates of the box edges. For oriented boxes, the intersection can be a polygon with up to eight vertices. To find its area, we need to work out where the edges cross and which corners lie inside the other box. The union area is then the sum of the two box areas minus the intersection area.

 Why don't we use the exact rotated IoU for training as well? It's possible, but computing it in a way that would enable us to obtain the gradient is a lot more involved. Extensions such as CIoU that address shortcomings on disjoint boxes would make the calculation even more complex.
