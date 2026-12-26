# Detecting the thermal parameter from the field

We now prove mutual singularity for distinct thermal parameters. The statistic uses a spatial average of the **square** of a smoothed magnetization. In the fixed plus square, by [spin §3](spin.md#3-forgetting-orientations-at-a-plus-wall), this also distinguishes the laws of the unoriented spin loops, answering [Cahen, Garban and Sepúlveda, Open Problem 2](https://arxiv.org/pdf/2610.02064#page=33) in this geometry.

Use the notation of [ratio.md](ratio.md), including the **log-odds** parameter $t$. All comparisons below are on scales below the characteristic length, uniformly for $|t|\le T$. Take an interior chart and a fixed positive-area closed square $K$ within it. Choose $d_0>0$ small enough to allow all required buffers around $K$. Write $\psi\ge0$ for a smooth function supported in $B_1$ and equal to one on $B_{3/4}$. Set
$$
      A_{u,x}=u^{-15/8}\Phi_a(\psi((\cdot-x)/u)),\qquad
      J_u=u^{-1}\int_K A_{u,x}^2\,dx .                            \tag{23}
$$
We will pass to the same notation for the limiting field. Use $a\ll u\ll d_0$. Lattice cuts and auxiliary centers throughout can be rounded by $O(a)$.

## 1. An even observable under arbitrary spin pins

Consider distinct sites $j,k$ in $B_u(x)$ a distance $s=|j-k|$ apart. With arbitrary spin pins at the boundary of $B_d(x)$, $C_0u\le d\le d_0$ for a sufficiently large $C_0$, we claim
$$
     \left|E^\tau[\sigma_j\sigma_k]-E_{\rm pl}[\sigma_j\sigma_k]\right|
                  \le C(a/s)^{1/4}(s/d).                         \tag{24}
$$
The reference is the full plane with the same temperature. It has the same pair mean in either phase. Work in a box of radius $l=c d$ centered at $j$, with fixed $c$ small and $C_0$ large enough to give a further inner buffer around both sites.

First consider an arbitrary bond event $B$ supported in $B_v(j)$ for $v\le l/100$. We have
$$
                |P^\tau(B)-P_{\rm pl}(B)|
                          \le C(v/l) P_{\rm pl}(B).               \tag{25}
$$
Here $P^\tau$ is the FK edge marginal with prescribed spins. For **ordinary** FK with arbitrary exterior wiring at $l$, this follows directly from [Duminil-Copin and Manolescu, Theorem 1.6(v)](https://arxiv.org/pdf/2011.15090#page=7), called DCM, with the estimates of [FK, holes §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/holes.md). Namely the extreme wirings can be enforced by an exterior pattern beyond a slightly smaller radius. The likelihood ratio of any intermediate wiring relative to free is increasing on the observed edges. Compare its maximum on all open and its minimum on all closed to the corresponding ratios for wired.

To include pins, the density $f$ of the edge marginal on $B_l(j)$ relative to the plane is bounded by $C$ by [SP, screening §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/screen.md), and depends only on the ordinary partition of the boundary. This dependence follows by gluing the exterior and testing compatibility of prescribed signs there. We estimate $E_{\rm pl}[f(\mathbf1_B-P_{\rm pl}(B))]$. Delete the central bonds in dyadic stages, first to radius $4v$ and finally up to a small fixed fraction of $l$, evaluating $f$ on the altered partition. Deletion up to $w$ compared to $2w$ can change $f$ only if there are four alternating arms between $Cw$ and $l/2$, as in [FK, holes §3](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/holes.md). Two formerly separate contact paths from the rim must both reach the deleted region, with a dual separator in each intervening sector. The unchanged annulus supplies these arms. Their probability is at most $C(w/l)^{1+\sigma}$ for some $\sigma>0$ by DCM. At the first change use the same estimate with $w$ of order $v$. It still holds conditional on the edges supporting $B$, up to constants, by buffered comparison of the small square given the annular data. This first contribution is at most $C P_{\rm pl}(B)(v/l)^{1+\sigma}$. At a subsequent change the difference is determined outside radius $w$. The ordinary wiring estimate just proved bounds the conditional centered expectation there by $C(v/w)P_{\rm pl}(B)$. Bounded ratios can use constant comparison. Thus each change costs at most
$$
             C P_{\rm pl}(B)(v/w)(w/l)^{1+\sigma}.
$$
The last deleted term costs $C(v/l)P_{\rm pl}(B)$ by the same conditional estimate. Summation gives (25).

Apply (25) successively to the event that the two sites are connected inside $B_{4s}(j)$ and to the disjoint increments for **first** such connection in $B_{2v}(j)$ but not $B_v(j)$, dyadically from $v=4s$ to a small fixed fraction of $l$. The initial probability is at most $C(a/s)^{1/4}$, by two arms out of disjoint small boxes at the sites and (2). Here and below a site-level arm of bounded length in lattice units can use the trivial bound. At each increment the probability is at most
$$
                        C(a/s)^{1/4}(s/v)^{1+\sigma}.
$$
Indeed, in $B_v(j)$ the two ordinary components have to be distinct and run to the boundary from the small central box. In the annular graph the two crossings are in different clusters, hence separated by a dual crossing on either side. Use the same four-arm estimate and bound the two individual site arms conditionally on the exterior of their small boxes. At bounded ratios just use the site arms.

At the last radius, if the two sites are still separate in the box, their conditional spin product given the bonds can have nonzero mean only when both reach the last rim. Otherwise a finite cluster without pins has an independent fair color. This also applies in the plane. The error under either law is bounded by the same four-arm and site estimate at $v\asymp l$, using screening. If connected, the spin product is one. Now summing (25) for all these increments proves (24), since $\sum_{v\ge 4s}(s/v)^{1+\sigma}(v/l)\le C s/l$ on dyadic scales.

In particular, multiplying (24) by the weights in (23) and summing gives
$$
         \big|E^\tau[A_{u,x}^2]-E_{\rm pl}[A_{u,x}^2]\big|
                               \le C u/d.                         \tag{26}
$$
The diagonal contributes zero to the difference. For distinct sites $s\le2u$ the right side of (24) is bounded by $C(a/u)^{1/4}u/d$, and the squared normalization times the number of ordered pairs is $O((u/a)^{1/4})$.

## 2. Variance

The fourth moments of $A_{u,x}$ are bounded uniformly. Rescale to a unit chart and apply the proof of [field (14)](field.md#3-tightness-and-integrability), using the conditional spin bound on this scale. The same holds for all fixed higher orders. When $|x-y|\ge C_1 u$ condition on the exterior of disjoint boxes of radii $d=c\min(|x-y|,d_0)$ about the two points, pinning their spins. By conditional independence the covariance of the squares equals that of their conditional means. By (26) this is at most $C(u/d)^2$ in absolute value. At smaller separations use the fourth moments. Thus in every host
$$
                     \operatorname{Var}(J_u)\le C(1+\log(1/u)).    \tag{27}
$$
Also $|E J_u-E_{\rm pl}J_u|\le C$ by (26) at a fixed radius. In particular comparisons of means up to a bounded error can all be made in the infinite plane.

## 3. Response of the square to a distant bond

In the plane let $e$ be a bond at distance $r$ from $x$, with $C_2u\le r\le d_0$, $C_2$ a sufficiently large absolute constant. We prove
$$
          \operatorname{Cov}_{\rm pl}(A_{u,x}^2,\omega_e)
                              \ge c\,\frac{a}{r}\frac{u}{r}.       \tag{28}
$$
Under Edwards–Sokal the expectation of the square given the FK configuration is
$$
        F=(a/u)^{15/4}\sum_{j,k}
             \psi((j-x)/u)\psi((k-x)/u)\,\mathbf1_{\{j\leftrightarrow k\}},
$$
with connectivity in the whole plane. This uses uniqueness of the infinite cluster when present. In particular $F$ is increasing. It suffices to bound the difference of its conditional means given $e$ open and closed, since the Bernoulli variance of $\omega_e$ is bounded below.

### Reaching the test with two distinct boundary clusters

We use the decision-tree couplings in [DCM, proof of (5.3), pp. 58–59](https://arxiv.org/pdf/2011.15090#page=58). We describe the scales explicitly. A boost is an ordered change of the partition on a flower domain that joins two previously distinct primal petals, with the comparison by intermediate compatible wirings allowed in [DCM Definition 3.5](https://arxiv.org/pdf/2011.15090#page=26). Flower scales here are given in physical units.

1. With $R$ a lattice rounding of $r/3$, run the outward coupling from $e$ to $R$ as in the first step of that proof. By [DCM Theorems 4.1(ii) and 4.8, (4.13)](https://arxiv.org/pdf/2011.15090#page=45) its probability of a separated outer boost is bounded below by $c\Delta_p(1,R/a)\ge c'a/r$.
2. Now $x$ is at distance between $2R$ and $4R$ from the starting center. [DCM Lemma 3.14](https://arxiv.org/pdf/2011.15090#page=35) gives an inner boost centered there on scale $R/4$, with conditional probability bounded below by a constant.
3. Continue inward to scale $8u$ by [DCM Theorems 4.1(i)](https://arxiv.org/pdf/2011.15090#page=36) and 4.8. The conditional probability of a $1/2$-well-separated inner boost is at least $c\Delta_p(8u/a,R/(4a))\ge c'u/r$. The estimates use $\Delta_p(n)\asymp 1/n$, $\Delta_p(m,n)\asymp m/n$ from [FK, holes (1)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/holes.md). All the required fixed separations hold by increasing $C_2$.

At any unsuccessful step the coupling may be completed monotonically. On success the remaining contribution to $F$ is the same increasing connectivity functional in the inner domain, using the induced partition for connections through the outside. All its sites are still inside. It increases with both the wiring and the open edges. We may therefore compare just a compatible intermediate boost, with lower partition $\xi$ and upper partition $\xi'$. Write $P_i,P_j$ for two primal petals joined only above.

### A macroscopic line and two small balls

Under the lower law, with probability at least $p_0>0$ the two petals belong to distinct clusters, including the wiring $\xi$, and each has a geometric open path into $B_{u/4}(x)$. Here is the precise use of the fixed-scale connection input. In the proof of [DCM Theorem 3.6(i), event $E$ on pp. 28–30 and (3.11)](https://arxiv.org/pdf/2011.15090#page=28), use their $R=4u$ and a small fixed separation parameter, for example $1/16$, with an ordinary centered square as the regular quad. The double four-petal flower of that event lies between radii $\eta R/4$ and $\eta R/2$. Its outer primal petals connect to $P_i,P_j$ respectively and stay separate in the exposed exterior. They avoid all other petals there. In the remaining inner flower the two primal petals are separately wired in the lower sample. With probability at least a constant they remain disconnected upon completion, by the same RSW bound used after (3.11) to apply Lemma 3.7. These facts give the stated event. The two chosen petals can each represent a larger block of $\xi$ since those other petals were avoided. This use only needs a fixed small $\eta$, so a still smaller fixed value works as well.

Consider the deterministic line $\partial B_{u/2}(x)$. Two distinct clusters from these petals hitting this line within $\delta u$ of each other require four alternating arms in some annulus with radii $C\delta u,c u$ about one of $O(1/\delta)$ net points on the line. Indeed the two different primal components reaching the outer radius must be separated in the annulus on both sides. The probability is at most $C\delta^\sigma$ by the bulk four-arm bound. Choose $\delta$ small enough to make this less than $p_0/4$. Next take a finer deterministic net on the line with spacing at most $\zeta u/20$ and $O(1/\zeta)$ centers, $\zeta\ll\delta$. With failure probability at most $C\zeta^{-1}(\zeta/\delta)^{1+\sigma}<p_0/4$ for suitably small fixed $\zeta$, there are **no** four alternating arms from $2\zeta u$ to $\delta u/10$ at any such center. We use only buffered interior annuli in these estimates.

Consequently, for some pair of deterministic centers $z_1,z_2$ at distance at least $\delta u/2$, an event of probability at least a fixed $p_1>0$ has all of the following properties. Put $b=\zeta u$.

* Each petal reaches the corresponding $B_{b/8}(z_i)$.
* The petals remain distinct in the lower sample.
* The two indicated four-arm events at these centers are absent.

This follows by the union bound over the bounded number of choices. The pair may depend on the flower and boundary conditions, which are already fixed.

The exterior of $B_b(z_1),B_b(z_2)$ then has the property that **every filling keeps the two petals separate**. Indeed, open all edges of one ball. A new connection would require two previously distinct open paths from that ball to the petals, possibly using the lower wiring after reaching the domain boundary. In the unchanged annulus up to radius $\delta u/10$ these paths are in distinct crossing clusters, with a dual separator on each side. This contradicts the third property. Now open the second ball in the same way, since the two annuli exclude the other ball. By monotonicity no other filling could connect them either.

Call this exterior property $D$. Conditional on the exterior the two reach events are increasing. For any sites $j_1\in B_{b/16}(z_1)$ and $j_2\in B_{b/16}(z_2)$ additionally require in each ball an open circuit between radii $b/4$ and $b/2$ and an arm from the site to distance $3b/4$ from the center. This joins each site to its corresponding petal on the reach event. The joint probability is at least the conditional probability of the two reaches times $c(a/b)^{1/4}$, by (2), buffered comparison and positive association under the conditional FK law. Since $D$ and the two reaches hold jointly with probability at least $p_1$, the lower sample has probability at least $c(a/u)^{1/4}$ that the two sites connect to the two different petal blocks and are disconnected. In a monotone upper sample they are then connected via the new identification.

There are at least $c(u/a)^4$ such ordered site pairs inside the plateau of $\psi$. All other increments of connectivity have nonnegative expectation. Thus the conditional increase of $F$ on the boost is at least
$$
                    c(a/u)^{15/4}(u/a)^4(a/u)^{1/4}=c .
$$
Multiplying by the three probabilities for reaching the boost proves (28).

## 4. Mean separation and identification

Fix $t_1<t_2$ in $[-T,T]$. Work first at fixed $a$ in increasing finite squares in the plane with plus boundary. The derivative in $t$ of the mean of $A_{u,x}^2$ is the sum of its covariances with $\omega_e$ times $a$. Every term is nonnegative, by the same representation as $F$ with the finite wiring. Integrate and discard all terms outside $C_2u\le r\le d_0$. Let the squares increase to the full plane. The spin variables on a fixed finite set converge by monotone construction of the plus phase, and the bond variables can be added by independent uniforms. Thus at fixed mesh all retained covariances converge. They are bounded for this step, which has finitely many terms. This avoids differentiating an infinite-volume state.

By (28) each dyadic shell in the retained range contributes at least $c u$ to the sum including the factor $a$, since it has at least $c(r/a)^2$ bonds. Integration in $x$ gives
$$
     E_{{\rm pl},t_2}J_u-E_{{\rm pl},t_1}J_u
                     \ge c (t_2-t_1)\log(1/u)                     \tag{29}
$$
for all sufficiently small $u$ and fine meshes. The same holds for any two of the stated host choices with a subtraction of $C$ on the right, by (26). These bounds apply equally to converging parameter sequences with distinct limits.

At fixed $u$ the functional (23) is continuous on the field space, since the translated smooth tests range over a compact set of interior tests. Uniform bounds on moments of every fixed order follow from §2 and integration. Thus (27), (29) with the bounded error pass to limiting fields. This also applies at criticality for the finite squares. For the sole purpose of comparing with **any** critical field subsequence in the full plane, (13)–(14) of [field.md](field.md) and the present estimates give the needed tightness and bounds without uniqueness.

There is even a single measuring procedure for $t$ on the field space. Let $m_u(q)$ be the expectation of (23) in the limiting fixed plus square at log-odds parameter $q$, with the same test chart. One may center the chart in this reference square. This function is nondecreasing by the finite-lattice representation. For $u_n=\exp(-n^2)$ take the largest $q\in n^{-1}\mathbb Z\cap[-n,n]$ with $m_{u_n}(q)\le J_{u_n}$, defaulting to $-n$ when the set is empty. Under the law at any fixed $t$, for any $\varepsilon>0$ the two values $m_{u_n}(t\pm\varepsilon)$ bracket the true mean by at least $c_\varepsilon n^2$ on the respective sides for large $n$. This follows from (29) with the bounded error. By (27) the probability of falling outside these brackets is $O_\varepsilon(n^{-2})$. Borel–Cantelli for a countable sequence of tolerances and monotonicity prove almost sure convergence of the procedure to $t$. This argument works in any interior square after identifying its flat coordinates in the two hosts. It recovers $\lambda=p_c t/2$.

Thus different thermal parameters give mutually singular field laws even on a common interior patch. By (15) and (22), applied in the mixture of the two laws being compared, the same is true of the two signed FK quad sets taken together and of the directed spin contours. In the fixed plus square one can erase the spin orientations by [spin §3](spin.md#3-forgetting-orientations-at-a-plus-wall). In particular the entire thermal spin ensemble there at every nonzero $\lambda$ is singular to the critical nested $\mathrm{CLE}_3$. These conclusions persist under each of the absolutely continuous magnetic tilts (20).
