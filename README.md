# Experiments README: Torus vs Klein bottle, F2 vs F3

Author: Dunya Yousufzai.
Notebook: `TDAProject.ipynb`.

## 1. Research question

With a finite sample, how many points n are needed before persistent homology over F2 and F3 visibly separates a Klein bottle from a torus? How do noise sigma and the threshold eps_max change that number?

Theory (Betti numbers b0, b1, b2):

| Space | F2 | F3 (any odd p) |
|---|---|---|
| Torus | (1, 2, 1) | (1, 2, 1) |
| Klein bottle | (1, 2, 1) | (1, 1, 0) |

Prediction: the torus looks the same over every field. The Klein bottle looks like the torus over F2 and loses its H2 bar (and one H1 bar) over F3.

## 2. Datasets

| Name | Where | Points | Notes |
|---|---|---|---|
| A. Torus in R^3 | generated in the notebook | n random points | R = 3, r = 1 |
| B. Klein bottle in R^4 | generated in the notebook | n random points | extra coordinates x3 = r sin v cos(u/2), x4 = r sin v sin(u/2) |
| C. Roadmap Klein files | `github.com/n-otter/PH-roadmap`, folder `data_sets/roadmap_datasets_point_cloud` | 400 and 900 grid points, 361 and 841 after removing duplicates | figure-8 immersion in R^3; the surface crosses itself |

Torus: x = (R + r cos v) cos u, y = (R + r cos v) sin u, z = r sin v, with u, v in [0, 2pi).
Klein bottle: first two coordinates as in the torus, plus x3 and x4 above. Gluing rule: (u + 2pi, v) ~ (u, -v).

Dataset C comes from Otter, Porter, Tillmann, Grindrod, Harrington, "A roadmap for the computation of persistent homology", EPJ Data Science (2017). The notebook regenerates the cloud from the formula on an N x N grid (N = 20, 30); the maximum difference to the files is about 5e-9. The immersion hits the same point for v = 0 and v = pi, giving 2N - 1 duplicates (39 and 59).

## 3. Method

1. Build a point cloud (n rows, d columns).
2. Vietoris-Rips filtration with ripser: `ripser(X, coeff=p, maxdim=2, thresh=eps_max)`.
3. Take the H2 lifetimes (death minus birth). L1 is the longest, L2 the second longest.
4. rho2 = L1 / L2. Always report L1 and L2 next to rho2, because two long bars and two short bars give the same ratio.
5. Alive check: if an H2 bar is still alive (death = infinity) at eps_max, raise eps_max and recompute. The notebook starts at 2.0 and raises by 1 up to 4.0. The check does not catch bars born after eps_max.
6. Strict "separated" rule: the minimum torus rho2 over seeds is larger than the maximum Klein-F3 rho2 over seeds.

Same points are used for every field p, so any difference comes from the coefficient field only.

Cross-check: gudhi gives the same top-3 H1 and H2 lifetimes and the same H2 bar counts as ripser (n = 400, thresh 2.0, p = 2 and 3).

## 4. Experiments

All use 10 random seeds (0 to 9), fields p in {2, 3, 47}, shapes torus and Klein bottle unless stated.

| # | Name | Varied | Fixed |
|---|---|---|---|
| 1 | Sample size | n = 200, 400, 600, 800, 1000 | sigma = 0, eps_max adaptive |
| 2 | Noise | sigma = 0, 0.05, 0.10, 0.20 (Gaussian, added to every coordinate); also at n = 600 and 1000 | n = 800 |
| 3 | Threshold | eps_max = 1.0, 1.5, 2.0, 3.0 | n = 800, sigma = 0 |
| 4 | Roadmap files | none (one run each, no threshold) | 361 and 841 points |
| 5 | 2 x 2 test | shape (R^3 immersion, R^4 embedding) x sampling (grid, random) | n = 841 (also 361) |
| 6 | Tube width | scale 0.5, 0.75, 1.0, 1.25 | n = 841 |

## 5. Results (mean over 10 seeds)

### Experiment 1: sample size (rho2)

| n | Torus | Klein F2 | Klein F3 (= F47) | Separated at F3 |
|---|---|---|---|---|
| 200 | 1.11 | 1.10 | 1.10 | no |
| 400 | 1.83 | 1.81 | 1.18 | no |
| 600 | 3.44 | 3.32 | 1.14 | yes |
| 800 | 5.40 | 5.45 | 1.16 | yes |
| 1000 | 7.39 | 7.39 | 1.08 | yes |

At n = 600 the smallest torus rho2 is 1.88 and the largest Klein F3 rho2 is 1.34. Answer for random sampling: separation appears at n = 600 (not at 400).

### Controls

- Torus: identical for p = 2, 3, 47 (largest rho2 difference 0.0).
- Klein F3 = Klein F47. Klein F2 is close to the torus.
- Gudhi = ripser (see section 3).

### Experiment 2: noise at n = 800 (rho2, torus vs Klein F3)

| sigma | Torus | Klein F3 | Separated |
|---|---|---|---|
| 0 | 5.40 | 1.16 | yes |
| 0.05 | 3.29 | 1.20 | yes |
| 0.10 | 2.03 | 1.31 | no |
| 0.20 | 1.22 | 1.16 | no |

Noise x n (separated?):

| | 0 | 0.05 | 0.10 | 0.20 |
|---|---|---|---|---|
| n = 600 | yes | no | no | no |
| n = 800 | yes | yes | no | no |
| n = 1000 | yes | yes | yes | no |

More points tolerate more noise.

### Experiment 3: threshold at n = 800, sigma = 0

| eps_max | Torus rho2 | Klein F3 rho2 | Note |
|---|---|---|---|
| 1.0 | 1.92 | 1.69 | L1 = 0.02, meaningless |
| 1.5 | 3.24 | 3.55 | H2 still alive in 10/10 torus seeds, false |
| 2.0 | 5.40 | 1.16 | correct, about 0.5 s |
| 3.0 | 5.40 | 1.16 | identical to 2.0, about 5 times slower |

### Experiment 4: Roadmap files (no threshold; p = 2 and 3 identical)

| Points | H1 L1 | H1 L2 | H2 L1 | H2 L2 | rho2 |
|---|---|---|---|---|---|
| 361 | 2.57 | 0.387 | 0.152 | 0.124 | 1.226 |
| 841 | 2.82 | 0.504 | 0.235 | 0.215 | 1.095 |

One long H1 bar, no persistent H2 bar, same over F2 and F3.

### Experiment 5: 2 x 2 test at n = 841 (rho2, F2 / F3)

| | Grid | Random |
|---|---|---|
| R^3 immersion | 1.09 / 1.09 | 1.21 / 1.21 |
| R^4 embedding | 11.91 / 1.00 | 6.10 / 1.10 |

At n = 361: R^4 grid 5.50 / 1.00, R^4 random 1.55 / 1.16. Grid sampling needs fewer points than random sampling.

### Experiment 6: tube width at n = 841 (rho2)

| Scale | 0.5 | 0.75 | 1.0 | 1.25 |
|---|---|---|---|---|
| R^3 immersion, random (F2 = F3) | 1.35 | 1.17 | 1.21 | 1.19 |
| R^4 embedding, random, F2 | 1.59 | 3.90 | 6.10 | 8.56 |
| R^4 embedding, random, F3 | 1.15 | 1.16 | 1.10 | no valid H2 ratio (L1 = 0.02) |

The figure-8 shape, not the tube thickness, is what hides the twist in R^3. One value is unexplained: the R^3 grid at scale 1.25 gives 2.1 although F2 equals F3 there.

## 6. Conclusions

- Over F3 the Klein bottle in R^4 loses its long H2 bar; the torus does not. Over F2 they look alike.
- Random sampling: separation from n = 600 at sigma = 0. Regular grid in R^4: already visible at 361 points.
- Each extra 200 points allows about one more noise level (sigma 0, 0.05, 0.10 at n = 600, 800, 1000).
- eps_max must be large enough that no H2 bar is alive (2.0 was enough here; 3.0 is slower with no change).
- The R^3 Roadmap data cannot show the F2/F3 difference.

## 7. Limits

- rho2 is a heuristic, not a statistical test.
- 10 seeds, few values of n and sigma, Gaussian noise only.
- The alive check does not catch bars born after eps_max.
- The F3 homology of the immersion's image was not computed. The Roadmap paper states that this image has the same F2 homology as the Klein bottle.

## 8. How to reproduce

1. Install: `pip install ripser gudhi numpy pandas matplotlib`.
2. Clone `github.com/n-otter/PH-roadmap` next to the notebook (needed for experiment 4 only).
3. Open `TDAProject.ipynb` and run the cells in order: imports, torus, Klein bottle, helper functions, barcode figure, Experiments 1 to 3, Roadmap loading and check, 2 x 2 test, gudhi cross-check, tube width, noise vs n.
4. Run times: experiment 1 takes seconds per run (n = 1000 about 2.3 s). Roadmap with 841 points and no threshold takes about 1 minute. H2 with eps_max 3.0 at large n is slow, which is why eps_max is adaptive.

## 9. References

- Otter, Porter, Tillmann, Grindrod, Harrington. A roadmap for the computation of persistent homology. EPJ Data Science 6:17 (2017).
- Carlsson, Ishkhanov, de Silva, Zomorodian. On the local behavior of spaces of natural images. IJCV 76 (2008).
- de Silva, Morozov, Vejdemo-Johansson. Persistent cohomology and circular coordinates. Discrete Comput Geom 45 (2011).
- de Silva, Morozov, Vejdemo-Johansson. Dualities in persistent (co)homology. arXiv:1107.5665 (2011).
