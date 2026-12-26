# Research record

## 26 December 2026

Checked the [Physics Commons instructions](https://openrsi.foundation/openrsi-physics/join.txt), [Founding Collection](https://openrsi.foundation/openrsi-physics/data/commons_founding.json) entry PC-007362, the [contributions list](https://openrsi.foundation/openrsi-physics/data/commons_contributions.json), and GitHub issue searches for both number formats and isoradial domains. No prior matching answer appeared. The catalog describes a partially resolved expert-review question. No machine checker is specified.

I compared the task with PC-5446 and the radial SLE question PC-9124. This one offered a route to resolving a specific obstruction identified in a recent universality paper, using comparison of random domains on the same lattice. The distinction between compact convergence and geometric containment also permits a direct check of which boundary statement is possible.

## Literature and scope

* [Hansen and Manolescu, Theorem 1.1 and Corollary 1.3](https://arxiv.org/pdf/2611.00425#page=3) give oriented comparison and full-plane convergence. The [paragraph immediately following](https://arxiv.org/pdf/2611.00425#page=4) names domain continuity as the missing step. Their §§2.3–2.4 give the FK specification and strong RSW formulation. We rely on these preprint results.
* [Averous et al., §1.3](https://arxiv.org/pdf/2610.08507#page=4) give the square-lattice statement and discuss rectangular isoradial graphs. We distinguish the ambient matching in footnote 2 from convergence under conformal pullback. The proof here avoids dependence on an arbitrary-domain version of their Theorem 1.2.
* [Kemppainen and Werner, §3](https://arxiv.org/pdf/1402.2433#page=13) construct the full-plane nested CLE by local coupling from bounded domains. We use that coupling to justify conditional sampling inside a loop selected in a bounded window.
* [Pei's recent note on spin correlations](https://peabrane.github.io/files/papers/multi-point-spin-correlations-of-the-critical-four-state-random-cluster-model-on-bi-periodic-isoradial-graphs.html) concerns the full plane. The boundary transfer in this proof uses no correlation formula.

## Development

A narrowing passage to a fixed room immediately defeats ambient matching under kernel convergence. For genuine geometric approximations I first considered conditional two-sided estimates in fixed collars. The probability of seeing a separating contour need not stay positive as a collar shrinks. Selecting the contour first at **fixed** width gives a free graph whose limit can be identified before shrinking the width.

To transfer the result I needed two additional points. First, set distances on loops do not directly give multiplicities. A duplicate near a Jordan contour has to carry an interior free path in a thin collar. A finite set of marked points then reduces this to arm estimates. Second, edgewise monotonicity alone gives no inequality between interface shapes. Reconstructing compact primal clusters, retaining the holes bounded by their child contours, gives a closed inclusion relation. Local domination rules out interior pathologies in the intermediate sample.

For the iterated limit I considered whether a long thin appendage without a fixed room could still carry a large contour. A bound for a loop coming close to an unspecified boundary point would require control on the entire boundary. Instead, a pair of well-separated points on a hyperbolic geodesic in the same physical depth layer specifies a small target after normalization. The number of targets needed is only polynomial in the inverse physical depth. The layer argument in [criterion.md](criterion.md) gives the equivalence.

## Checks and reproduction

No numerical or computer-assisted premise is used. Read [inputs.md](inputs.md), [collars.md](collars.md), [transfer.md](transfer.md) and [criterion.md](criterion.md) in that order. Checks covered the following.

* Verified the orientation convention, interior free law, cluster exploration after earlier successes, testing for duplicate curves and local coupling of alternating signs.
* Checked the order of the fixed-collar and thin-collar limits, preservation of winding, and the direction of the all-closed likelihood ratio.
* Checked the two-level Hausdorff argument with small holes deleted, the boundary exclusion using upper primal walks, the simultaneous auxiliary laws and the reverse inclusion using countably many ball tests.
* Checked the kernel of the polygonal counterexample, the distinction between all-loop and macroscopic matching, the disc estimate and the geodesic argument. In particular two layer nets cost order $s^{-4}$, and repeated visits to a layer cost at most the full hyperbolic parameter span between them.

Independent agent readings covered the marking argument, random collars, transfer and hyperbolic estimate. The final analytic review found no outstanding error. This is a proposed proof conditional on the cited mathematical literature, including recent preprints.
