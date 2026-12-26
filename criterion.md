# Which Carathéodory deformations work?

Here is a sharper statement for the iterated limit in the question. It distinguishes an outside chamber from an arbitrarily long collection of narrowing appendages. Consider uniformly bounded Jordan domains $V_j$ converging to the Jordan domain $D$ in the Carathéodory sense, based at a common interior point. For **each fixed domain** use mesh approximations satisfying [(1)](collars.md) with that domain as target. First let mesh tend to zero, then let $j\to\infty$.

For matching **macroscopic** loops in the ambient plane the exact condition for convergence to the law in $D$ is
$$
 \boxed{\quad\text{There is no fixed open ball disjoint from }\overline D
 \text{ and contained in infinitely many }V_j.\quad} \tag{8}
$$
This formulation using fixed balls is equivalent, by compactness, to the absence of exterior balls of radii bounded away from zero, even with moving centers. In particular it always holds for inner deformations. When matching **every** loop including tiny ones as in the [HM definition](https://arxiv.org/pdf/2611.00425#page=3), the exact condition is
$$
                   \sup_{x\in V_j}\operatorname{dist}(x,\overline D)\to0 .
                   \tag{9}
$$
Thus the same criteria apply to comparing the laws in an inner and an outer deformation, with the respective condition imposed only on the outer one. The assertions hold also after forgetting orientations.

By [the transfer proof](transfer.md) the first limit gives the marked bounded nested $\mathrm{CLE}_4$ in each domain. We will work with these laws. We use only ambient distances on curves. In the macroscopic version, matching at tolerance $b$ requires a partner within $b$ for each loop of diameter above $b$ on either side. As usual the corresponding convergence of laws can be expressed by couplings with tolerance and failure probability tending to zero. A match with small error can change diameter by at most twice that error. Thus matching errors tending to zero can be composed by gluing the couplings and adjusting the tolerances. The conclusions equivalently concern the iterated limit with a limsup over mesh.

## 1. Necessity and the all-loop version

Suppose a fixed exterior ball survives on a subsequence. Shrink the ball to give it a positive buffer from $\overline D$. In each such $V_j$ there is a uniform positive probability of a loop of fixed positive diameter inside the ball. To see the uniformity, impose a primal circuit and an enclosing dual circuit in two fixed strictly interior subannuli there on the mesh. In the full plane fix closed all missing edges incident to a vertex of the finite graph, a finite conditioning of positive probability. The resulting inner law is free and the fixed edges are far from the tests for small mesh. Thus [conditional RSW](inputs.md#2-monotonicity-and-two-estimates) applies. The thickened primal component gives the desired contour. Use positive buffers for its diameter and location in passing to the CLE limit for each $V_j$. The lower bound is independent of $j$, as the rectangles and buffers are fixed. No such loop can be closely matched in $D$. This proves necessity of (8).

For (9), if a point in $V_j$ stays a fixed distance outside $\overline D$, it is almost surely surrounded by arbitrarily small CLE loops there. This precludes matching all loops, even if the radius of the available exterior neighborhood tends to zero. Conversely, (9) and compact exhaustion of $D$ give the hypotheses (1) on diagonal sequences of sufficiently fine approximations. More explicitly, on any putative subsequence of bad $j$ choose the mesh in each domain sufficiently small for the fixed-domain law to be approximated arbitrarily well and to include a growing compact exhaustion of $D$, with all vertices within $o(1)$ of $\overline{V_j}$. The diagonal sequence must converge by the transfer proof, a contradiction. This proves the assertion for the all-loop version.

## 2. A disc estimate

A geometric estimate will handle (8) even when (9) fails. Use nested $\mathrm{CLE}_4$ in the unit disc. For some $C,\alpha>0$, all $w$ in the closed disc and all sufficiently small $t>0$,
$$
 \mathbb P\big(\exists\ell:\ \ell\cap B(w,t)\ne\varnothing,\
                         \operatorname{diam}\ell>1/5\big)\le C t^\alpha .
 \tag{10}
$$
Indeed, in disc approximations such a contour gives an open primal walk meeting $B(w,2t)$ and leaving $B(w,1/20)$ at sufficiently fine mesh. Dominate by the full-plane law. Geometrically separated blocking annuli in [§2](inputs.md#2-monotonicity-and-two-estimates) give exactly such a power, uniformly even at boundary points. Use the open test on the left of (10) and the transfer proof in the disc. We need this estimate only near a **specified** point, without taking a union over an entire circle of mesh $t$.

## 3. Long geodesics in thin regions

For a Jordan domain $V$ in a fixed bounded disc, put $d_V(x)=\operatorname{dist}(x,\partial V)$. Consider all hyperbolic geodesic segments joining any two points on a common loop of a nested $\mathrm{CLE}_4$ in $V$. We claim that for every $a>0$
$$
 \sup_V \mathbb P\big(\exists\text{ such a segment of Euclidean length }>a
            \text{ entirely in }\{d_V\le h\}\big)\ \longrightarrow\ 0
            \quad(h\downarrow0).
 \tag{11}
$$
The segment need not follow the loop.

Use the hyperbolic metric with density $2/(1-|z|^2)$ in the disc. In $V$ its density is between $1/(2d_V)$ and $2/d_V$ by the Koebe quarter theorem and monotonicity of conformal radius. For a dyadic scale $s<1/2$, take an $s/100$-net of the layer $s\le d_V<2s$ with centers in the layer. By packing it needs at most $C s^{-2}$ points, uniformly over $V$.

Suppose a geodesic with ordered points $x,u,v,y$ has endpoints $x,y$ on one CLE loop, with $u,v$ in this layer at hyperbolic distance at least $L\ge 3$ from each other. Let $p,q$ be respective approximating net points. Write $F_p:V\to\mathbb D$ for a conformal bijection sending $p$ to zero, with fixed rotation. Then
$$
 |F_p(x)-F_p(y)|>1/5,\qquad
 |F_p(y)-F_p(q)|\le C e^{-L}. \tag{12}
$$
Indeed the hyperbolic errors of the net approximations are below $1/20$ by the density bound along the short straight segments. First normalize at $u$ instead of $p$. Then $x,y$ map to opposite halves of a diameter, and the image of $v$ on the side of $y$ has modulus at least $\tanh(L/2)\ge1-2e^{-L}$. So the images of $y$ and $v$ are within $2e^{-L}$, and the image of $q$ is within $Ce^{-L}$ of that of $v$. The last bound follows from the disc automorphism formula, since hyperbolic distance below $1/20$ from $w$ gives Euclidean distance at most $C(1-|w|)$. Changing normalization from $u$ to $p$ is a disc automorphism with the image of zero of modulus below $1/20$, hence bi-Lipschitz with both constants below two. This proves (12).

For each fixed pair $p,q$, conformal invariance and (10) bound the event forced by (12) by $C e^{-\alpha L}$, since $F_p(q)$ is deterministic. Choose $L=A\log(1/s)$ with $A$ fixed so large that $\alpha A>5$ and $L\ge3$. The probability of any violating pair over dyadic $s\le h$ is at most
$$
                    C\sum_{s\le h}s^{\alpha A-4}=o(1).
$$
Off this event the part of **each** such geodesic in the layer has hyperbolic length at most $A\log(1/s)$. In fact the parameter times in the layer have at most this span in hyperbolic arclength, since every subsegment is minimizing. Hence the Euclidean length in that layer is at most $4As\log(1/s)$. Summing over dyadic $s\le h$ gives a bound tending to zero, proving (11). The finite net is taken at the physical layer scale, even when the small ball in the normalized disc has exponentially smaller radius.

## 4. Sufficiency of (8)

Couple all ensembles using a single nested CLE in $\mathbb D$ and the normalized maps $f_j:\mathbb D\to V_j$ and $f:\mathbb D\to D$. For every $h>0$ the preimages under $f_j$ of $\{d_{V_j}\ge h\}$ lie in a fixed compact subdisc $\{|z|\le r\}$ for all sufficiently large $j$. Otherwise some $x_j$ of depth at least $h$ has preimage tending to the circle. Passing to a subsequence let $x_j\to x$. If $x\notin D$, a small fixed ball disjoint from $\overline D$ lies inside $B(x,h/2)$ because $D$ is Jordan. This contradicts (8). If $x\in D$, local convergence of the inverse maps contradicts the preimages approaching the circle.

Fix $a>0$. For fixed $h$ choose a small $b>0$. Any disc loop of diameter below $b$ whose image under $f_j$ has diameter above $a$ gives a geodesic as in (11). To prove this take two points of the loop whose images are separated by more than $a$. If their disc geodesic meets $\{|z|\le r\}$, normalize at such an intersection point. These disc automorphisms and their inverses have uniformly bounded Lipschitz constants depending only on $r$. The two endpoints now lie on opposite halves of a diameter within $C_r b$ of one another, hence both were within $C'_r b$ of the intersection point. For $b$ small they lie in a fixed compact subdisc. The maps $f_j$ are uniformly Lipschitz on this subdisc by local convergence or Cauchy's estimate, precluding image separation above $a$. The disc geodesic thus avoids $\{|z|\le r\}$, so its image has depth at most $h$ throughout. Its Euclidean length exceeds $a$.

By (11) the probability of such an image can be made arbitrarily small by choosing $h$ small, followed by sufficiently small $b$. For the limit domain, uniform continuity of $f$ on the closed disc controls the images of all loops of diameter below $b$ directly. There are almost surely only finitely many remaining disc loops. Each maps to convergent curves in the ambient plane by local uniform convergence. This proves macroscopic matching in probability, completing the proof of (8).
