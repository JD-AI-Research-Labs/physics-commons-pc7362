# Random free domains on either side of a Jordan curve

Let $D$ be a bounded Jordan domain. Write $H$ for a plane homeomorphism taking the unit disc $\mathbb D$ onto $D$, put $z_0=H(0)$ and set $\rho(x)=|H^{-1}(x)|$. Write $D_r=\{\rho<r\}$. In the notation of [the full-plane argument](inputs.md), we construct random finite free FK graphs with two properties.

* For any sequence $A_n$ of finite graphs on mesh $\delta_n\to0$ satisfying
$$
\begin{gathered}
\text{for each compact }K\subset D,\text{ eventually all vertices in }K
\text{ and all edges between them are included},\\
\sup_{x\in V(A_n)}\operatorname{dist}(x,\overline D)\longrightarrow0,
\end{gathered} \tag{1}
$$
the random graphs can be chosen to satisfy $A_n^-\subseteq A_n\subseteq A_n^+$ surely for all large $n$.
* For **each** sign, sample a free configuration given the random graph. Its macroscopic contours converge in law to the same nested $\mathrm{CLE}_4$ in $D$, marked CW at the outermost generation and alternating thereafter. The convergence includes multiplicities, with individual matches as in [§6](inputs.md#6-excluding-multiplicity-and-recovering-the-marks).

We first use fixed collars, then shrink them. No bound uniform in the collar on the probability of finding a separating loop is needed.

## 1. A fixed collar

For $0<r<s$ consider the event that the full-plane sample has a CCW contour surrounding $z_0$ and lying in
$$
 U(r,s)=\{r<\rho<s\}.
$$
For small mesh its probability is bounded below by a positive constant depending on the collar. Indeed require a dual circuit in an inner subannulus and a primal circuit in an outer one with positive gaps. The outer boundary of the dual cluster containing the inner circuit gives a CCW contour between the two, by the thickened description and [strong RSW](inputs.md#2-monotonicity-and-two-estimates).

Take $r,s$ at continuity levels for the full-plane CLE. Concretely, almost surely no relevant contour has minimum $\rho$ equal to $r$ or maximum $\rho$ equal to $s$. Such choices exclude at most countably many levels by enumerating the locally finite lists at positive size cutoffs. The test only uses contours in a bounded window with diameter bounded below, since they must surround $z_0$ while avoiding a neighborhood of it. Consequently success and the outermost qualifying CCW contour converge under full-plane matching, and the same is true of the macroscopic strict descendants. Use winding and the separation of distinct traces for the nesting tests. The positive lower bound allows conditioning on success.

Let $B_\delta(r,s)$ be the induced graph on the primal vertices inside that discrete contour under this conditioning. It contains every vertex in $\overline{D_r}$ and all edges between such vertices, and has all vertices in $D_s$. Indeed $\overline{D_r}$ is connected and disjoint from the contour, while the connected exterior of $D_s$ leads to infinity. By [§3](inputs.md#3-free-law-inside-a-contour) sampling a free configuration given this graph gives precisely the law of the strict descendants. The rule holds also given the selected contour itself. The macroscopic limiting law is therefore
$$
 \gamma=\text{outermost qualifying CCW contour in the full-plane CLE given success},
 \qquad
 \mathcal L(r,s)=\text{fresh nested CLE in }\operatorname{int}\gamma
 \tag{2}
$$
with outermost descendants CW, by [§7](inputs.md#7-the-continuum-selection-rule).

## 2. Sending the collars to the boundary

Take $r_j,s_j\to1$ through such levels, and denote the selected continuum domains in (2) by $V_j$. They satisfy
$$
 D_{r_j}\subset V_j\subset D_{s_j}.
$$
Use one independent nested CLE in $\mathbb D$ and map it into each $V_j$ and into $D$ by normalized Riemann maps $f_j,f$ taking zero to $z_0$ with positive derivative. By the Carathéodory kernel theorem $f_j\to f$ locally uniformly on $\mathbb D$ and the inverses converge locally uniformly in $D$, for every realization. Every fixed loop thus has a match. Compact convergence alone does not rule out extra macroscopic images near the boundary.

We control these by the estimate
$$
 \lim_{h\downarrow0}\sup_j
 \mathbb P\big(\exists \ell\in\mathcal L(r_j,s_j):
  \operatorname{diam}\ell>a,\quad
  \ell\subset\{x:\operatorname{dist}(x,\partial D)<h\}\big)=0
 \qquad(a>0). \tag{3}
$$
For **fixed** $j$ this is an open test for macroscopic matching at positive diameter. A witnessing loop has strict slack in both inequalities by compactness, so its existence probability is at most the liminf of the discrete probabilities for $B_\delta(r_j,s_j)$. For these, conditional on the graph, such a loop entails a connected open primal walk of diameter at least $a/2$ in the $2h$-neighborhood for small mesh. The [thin collar estimate](inputs.md#5-a-thin-collar-cannot-carry-a-long-free-path) is uniform over all free graphs. Thus the bound after the liminf is independent of $j$ and tends to zero with $h$. In particular no conditioning cost depending on $j$ multiplies it.

For fixed $h>0$, any image loop outside the event in (3) and of diameter greater than $a$ meets a fixed compact subset of $D$ for large $j$. Indeed $D_{s_j}$ has no points outside $D$ at distance at least $h$ from $\partial D$. Hence its preimage meets a fixed compact subset of $\mathbb D$ by inverse convergence. Along any sequence of distinct disc loops their diameters tend to zero by [local finiteness](inputs.md#7-the-continuum-selection-rule). If they meet this compact set, their entire traces eventually lie in a larger compact subset, and local uniform convergence forces their image diameters to tend to zero. This proves that only a finite list can contribute at this scale away from the boundary. All their images converge, including their orientations. Together with (3), this proves macroscopic matching in probability to the bounded nested CLE in $D$ with one-to-one matches. No boundary equicontinuity of the maps $f_j$ was assumed.

## 3. Diagonal choice

Choose two sequences of collars as above, with $s_j^-<1<r_j^+$. For each fixed $j$, (1) gives eventually
$$
 B_{\delta_n}(r_j^-,s_j^-)\subseteq A_n\subseteq B_{\delta_n}(r_j^+,s_j^+)
$$
for all possible outcomes by the geometric bounds in §1. For the upper inclusion, the compact $\overline D$ has positive distance from the complement of $D_{r_j^+}$. Let $j=j(n)$ tend to infinity sufficiently slowly to retain the inclusions and both limiting laws by §§1–2. More explicitly, on each block starting at sufficiently large $n_j$ require matching to the corresponding fixed-collar law up to $1/j$ in curve distance with probability at least $1-1/j$ for loops of diameter at least $1/j$ on either side. Use partial bijections, allowing smaller loops as partners. Composition with the matches in §2 proves the assertions at the start of this file. The two graphs can be sampled independently of one another.

We will also use this consequence of §1 for a **fixed** compact $K\subset D$. If $U_n$ is a finite set of edges with endpoints in $K$, write $P_n$ for their marginal in the free law on $A_n$ and $Q_n$ for the full-plane marginal. Then for all sufficiently large $n$
$$
                       P_n\le C(K)Q_n \tag{4}
$$
as measures on all edge assignments. To prove this, choose one fixed inner collar with $\overline{D_r}$ containing $K$ and $s<1$. The density $P_n/Q_n$ is decreasing in each bit. Indeed after fixing all other bits in $U_n$, the free conditional odds for the remaining bit are at most the full-plane conditional odds by [monotonicity](inputs.md#2-monotonicity-and-two-estimates). Both marginals have full support. The maximum ratio thus occurs at all closed. In the full plane condition on success of the collar test, of probability at least $c(K)>0$. Given the selected contour the free graph inside contains $U_n$ and is a subgraph of $A_n$. The probability of all closed on $U_n$ is therefore at least its probability under $P_n$. This gives $Q_n(\mathbf0)\ge c(K)P_n(\mathbf0)$ and proves (4).
