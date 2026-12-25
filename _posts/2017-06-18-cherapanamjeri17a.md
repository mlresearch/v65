---
title: Thresholding Based Outlier Robust PCA
abstract: |-
  We consider the problem of outlier robust PCA (<strong>OR-PCA</strong>) where the goal is to recover principal directions despite the presence of outlier data points. That is, given a data matrix $M^*$, where $(1-\alpha)$ fraction of the points are noisy samples from a low-dimensional subspace while $\alpha$ fraction of the points can be arbitrary outliers, the goal is to recover the subspace accurately. Existing results for <strong>OR-PCA</strong> have serious drawbacks: while some results are quite weak in the presence of noise, other results have runtime quadratic in dimension, rendering them impractical for large scale applications.

  In this work, we provide a novel thresholding based iterative algorithm with per-iteration complexity at most linear in the data size. Moreover, the fraction of outliers, $\alpha$, that our method can handle is tight up to constants while providing nearly optimal computational complexity for a general noise setting. For the special case where the inliers are obtained from a low-dimensional subspace with additive Gaussian noise, we show that a modification of our thresholding based method leads to significant improvement in recovery error (of the subspace) even in the presence of a large fraction of outliers.
layout: inproceedings
series: Proceedings of Machine Learning Research
id: cherapanamjeri17a
month: 0
tex_title: Thresholding Based Outlier Robust PCA
firstpage: 593
lastpage: 628
page: 593-628
order: 593
cycles: false
bibtex_author: Cherapanamjeri, Yeshwanth and Jain, Prateek and Netrapalli, Praneeth
author:
- given: Yeshwanth
  family: Cherapanamjeri
- given: Prateek
  family: Jain
- given: Praneeth
  family: Netrapalli
date: 2017-06-18
address: 
publisher: PMLR
container-title: Proceedings of the 2017 Conference on Learning Theory
volume: '65'
genre: inproceedings
issued:
  date-parts:
  - 2017
  - 6
  - 18
pdf: http://proceedings.mlr.press/v65/cherapanamjeri17a/cherapanamjeri17a.pdf
extras: []
# Format based on citeproc: http://blog.martinfenner.org/2013/07/30/citeproc-yaml-for-bibliographies/
---
