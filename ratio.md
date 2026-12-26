# A local magnetization test from two crossing bits

We give a reconstruction in the thermal window using only a horizontal crossing of a small square with each of the two cluster signs. The calibration is the same at all the temperatures in the window. An important point is uniformity under arbitrary pinning at a positive distance. Compare [Camia, Garban and Newman, Proposition 2.7](https://arxiv.org/pdf/1205.6610#page=19), which uses arm counts in a critical field approximation.

Put $a$ for lattice spacing. Write $h=\log(p/(1-p))=h_c+ta$ for the log odds of Edwards–Sokal bonds, with $p=1-e^{-2\beta}$ and $|t|\le T$. Work in flat lattice coordinates and use the maximum norm. In the box $B_u(x)$ of radius $u$ at a lattice site $x$ use the two *geometric* left-to-right FK crossing indicators $H_u^+(x),H_u^-(x)$, one per sign. The path has to be in one cluster. Both indicators may be one. Use lattice boxes rounded inward. Let
$$
      X(x)=a^{-1/8}\sigma_x,\qquad
      Z_u(x)=u^{-1/8}\big(H_u^+(x)-H_u^-(x)\big).
$$
We will prove that there is a constant $b_*\in(0,\infty)$ such that at every fixed sufficiently small $d>0$
$$
    \lim_{u\downarrow0}\limsup_{a\downarrow0}
       \sup_{\tau,\ |t|\le T}
       \left|E^\tau_{B_d(x)}[Z_u(x)-b_* X(x)]\right|=0.            \tag{1}
$$
Here $\tau$ is an assignment of spins on the boundary of the box. By the spatial Markov property we may also average over the pins. Throughout the proof all boxes used in small-scale estimates are below the characteristic length. Choose the upper cutoff $d_0=d_0(T)$ sufficiently small to allow the fixed enlargements. Subsequent choices of long annuli still have their **outer** radii below that cutoff. Center boxes at $x$ unless indicated otherwise.

## 1. Arm estimates and the wired comparison

We detail the inputs used throughout. Fixed-aspect crossings in buffered rectangles and annuli have probability bounded away from zero and one under arbitrary exterior wirings. We use [Duminil-Copin and Manolescu, Theorems 1.4, 1.6 and 2.1](https://arxiv.org/pdf/2011.15090#page=6), abbreviated DCM, with the local comparisons in [PC-14844, §§1–3](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/22708931723bfb1c8a223903e730a9d693e0206a/holes.md). These include the comparison for arbitrary exterior partitions on a buffered smaller box. In particular its FK marginal has density bounded above and below by constants relative to the free reference marginal. To see the lower bound directly, the likelihood ratio against free has its minimum on all closed, by the conditional odds. Compare there with the wired law. When exploring the artificial boundary cluster in that law, a dual circuit in the buffer gives a positive chance to miss the smaller box. On a miss the cut is free, so the probability of all closed inside is at least that in the original free box by domain monotonicity. This gives the lower bound. For the upper bound use the same miss even after conditioning that all the bonds in the smaller box are open, as in the cited proof. Fixed nested ratios such as $2:9$ cost only fixed constants.

We use the one-arm estimate
$$
                 P(x\longleftrightarrow\partial B_v)
                             \asymp (a/v)^{1/8} .                 \tag{2}
$$
This holds for $a\le v\le d_0$ in a buffered box and also with wired boundary on $B_v$. At criticality the wired version follows from [Chelkak, Hongler and Izyurov, Theorem 1.2](https://arxiv.org/pdf/1202.2838#page=6), with the constant adjusted to our mesh convention. The full-plane version is comparable. For the less immediate direction, restrict the wired arm to a fixed smaller radius, compare there by the buffered density bound, and extend to the larger radius with a circuit and an overlapping radial crossing by positive association. The wired asymptotic on a fixed larger box multiple can be used in this argument to bound the plane arm at $v$ below directly. DCM (1.10) gives stability of the plane probabilities, and the same buffered comparisons give (2). In an arbitrary spin pinning an upper bound on the absolute mean spin follows by comparison with the plus and minus extremes.

Let $D$ be a box or the inside of a lattice circuit, with its boundary $T_D$ wired and fixed plus, containing $B_{16u}$ strictly inside. Set
$$
             b(D)=\frac{E_D^+ Z_u}{E_D^+X} .
$$
Suppress $x,a,u,t$ in this notation. We have
$$
                          c\le b(D)\le C .                        \tag{3}
$$
Indeed $E_D^+\sigma_x=P_D(x\leftrightarrow T_D)$. Conditional on the bonds, the signed difference of crossing indicators has zero mean if the wired cluster does not cross the test. If it crosses and $k$ other clusters cross, the conditional mean is $2^{-k}$. In particular this quantity is nonnegative. It follows that
$$
 \begin{split}
 E_D^+(H_u^+-H_u^-)&\asymp P_D(B_u\leftrightarrow T_D),\\
 P_D(x\leftrightarrow T_D)&\asymp
                   (a/u)^{1/8}P_D(B_u\leftrightarrow T_D).
 \end{split}                                                       \tag{4}
$$
For the first lower bound require also an open circuit between $2u$ and $3u$, a path to it from a central subbox of radius $u/4$, a circuit between $u/3$ and $u/2$, and a central horizontal crossing of the test along with a vertical crossing. Require the central connection and the horizontal path to run through the smaller circuit, for instance by a chain of overlapping rectangles. The outer circuit meets the arm to the wiring. The vertical crossing makes all horizontal crossings part of a single cluster. These additional requirements cost a fixed factor by positive association and rectangle bounds. For the second lower bound join the arm to $T_D$ with an arm from $x$ to $4u$ via the outer circuit in the same way, using (2). For the second upper bound condition outside $B_{u/2}$ and use the wired upper bound there. The event from $B_u$ to the wiring can be tested by paths starting on its boundary and using no interior edge. These arguments apply when $u/a$ is sufficiently large, which is all we need. This proves (3).

## 2. Forgetting the shape of the outer wiring

Fix $a,u,t$ for now. Consider the oscillation of $b(D)$ over all the domains above containing $B_r$ in their interior, for $r\ge16u$. Denote it by $\mathcal O(r)$. We allow any finite wired disc outside the indicated box. The bounds only involve scales on which we use (2), buffered comparison or crossing estimates.

Take an integer $m\ge1$ and put $R=8^m r$, with $32R\le d_0$. Use the $m$ separated annuli of radii $[v,2v]$ with $v=R,R/8,\ldots,8r$. Search from outside in for the first of these annuli with an open circuit around $x$. In that annulus take its outermost such circuit $\Gamma$. This choice is determined from the exterior up to and including the circuit. Indeed one can explore from its outer side, or take the exterior envelope of surrounding open circuits, joining at common vertices and erasing excursions off the enclosing boundary. An alternative reaching farther out would already have an outside excursion between two points of the chosen circuit, or would surround it. This is the usual outermost-circuit domain Markov rule.

On finding $\Gamma$, connectivity of the circuit to $T_D$ is determined outside. If connected, the inside has plus boundary. Otherwise the independent fair sign of the circuit makes both odd expectations vanish. Consequently $b(D)$ is a sum of the ratios $b(\operatorname{int}\Gamma)$ with weights
$$
             \nu_D(\gamma)
              =P_D(\Gamma=\gamma\mid x\leftrightarrow T_D)
$$
plus the contribution to the numerator from failure, divided by $E_D^+X$. Use the convention that the circuit is the wired boundary of its interior. In particular each term lies in the range defining $\mathcal O(r)$.

Failure has probability at most $C e^{-c m}$ by successive conditioning. Since failure is decreasing, its probability conditioned on $x\leftrightarrow T_D$ is at most the same by positive association. Likewise the numerator on failure is bounded by
$u^{-1/8}P_D(B_u\leftrightarrow T_D)\,C e^{-cm}$, by conditioning on the bonds and applying the same inequality. Thus the missing mass and the ratio error are both at most $C e^{-cm}$ by (4).

The key is a **common submeasure of positive mass independent of $m$**. We give details. Suppose $D$ contains $B_{32R}$. For a set $A$ of circuits of the very first annulus let $E_A$ say that it succeeds and its selected circuit lies in $A$. This is an event on $B_{2R}$, which may have no monotonicity. Let $F$ require $x\leftrightarrow\partial B_{12R}$ and an open circuit surrounding $x$ between $10R$ and $11R$. Let $G$ require a connection from $B_{9R}$ to $T_D$. Both $F,G$ are increasing. Their intersection implies $x\leftrightarrow T_D$ by the circuit. Conditional on $B_{2R}$, positive association on the remaining edges and buffered comparison give
$$
 \begin{split}
 P_D(E_A,\ x\leftrightarrow T_D)
    &\ge E_D[\mathbf1_{E_A} P_D(F\mid B_{2R})P_D(G\mid B_{2R})]\\
    &\ge c P_D(G) P_D(E_A,F)\\
    &\ge c' P_D(G) P_{\rm ref}(E_A,F).
 \end{split}                                                       \tag{5}
$$
Here the reference is the marginal of a free box of radius $24R$. For the middle inequality, $G$ is exterior to $B_{9R}$ up to rounding. Conditional on its exterior edge data the law inside $B_{2R}$ has the same two-sided density bounds, so $P_D(G\mid B_{2R})\ge c P_D(G)$ by Bayes' formula. The last line uses the comparison on $B_{12R}$ in the larger boxes. Fixed-factor adjustments or a one-layer gap can be used at cuts. Similarly
$$
 P_D(x\leftrightarrow T_D)\le C(a/R)^{1/8}P_D(G)
$$
by conditioning outside $B_{4R}$ and using (2). By (2), positive association and the circuit estimates, $P_{\rm ref}(E_{\rm all},F)\ge c(a/R)^{1/8}$. Thus (5) gives the claimed common submeasure, supported on circuits from the first annulus.

Complete any missing mass of $\nu_D$ by an arbitrary point in the inner range. The failure bound and the common submeasure yield constants $c_0>0,c_1>0$ with
$$
              \mathcal O(32\cdot 8^m r)
             \le (1-c_0)\mathcal O(r)+C e^{-c_1m}.                 \tag{6}
$$
Iterate with $m$ fixed, then increase $m$. It follows that for each tolerance there is a finite $K$ so that
$$
                          \mathcal O(Ku)\le\text{tolerance}        \tag{7}
$$
whenever $K u\le d_0$ and $u/a$ is sufficiently large. Constants can be taken uniform over the chosen temperature window. To avoid endpoint equalities one can start the iteration at $20u$ and enlarge $K$ strictly at the end.

## 3. Calibrating in a square

Consider $b(B_{Ku})$ for fixed $K>20$ as $u\to0$, $a/u\to0$. Use $s=a\lfloor Ku/a\rfloor$ for the physical outer radius. Dilation by $1/s$ gives mesh $a/s$ and thermal parameter $st\to0$. For a full-measure set of $K$ the numerator
$$
      u^{1/8}E^+_{B_s}Z_u=E^+_{B_s}(H_u^+-H_u^-)
$$
converges to its critical fixed-square value. We use [PC-14844, critical crossing tests](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/critical.md) and [the transfer at parameters tending to zero, (13)–(14)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/series.md). For fixed plus the crossing can use paths only inside the test, with the rim color set to plus. The countable side extrema and null projections of double points in the critical crossing argument allow generic $1/K$ on the four sides simultaneously. Corner avoidance also holds, by the one-arm bound for a contour at each fixed point. Thus these tests allow the rounding of the test sides. Equivalently sandwich the test by slightly harder and easier fixed rectangles, using the critical stability as those rectangles approach the test.

For clarity we give a bound for the denominator uniform as the temperature approaches criticality. The critical asymptotic of $s^{1/8}E^+_{B_s}X$ is a fixed positive finite constant by the one-point result used for (2). We claim
$$
                    |\partial_t E^+_{B_s}X|\le C s^{7/8}.         \tag{8}
$$
Under the joint law, changing $t$ gives the centered score $a^2\sum_y Y_y$, with $Y_y=(\omega_y-E\omega_y)/a$ at bond midpoints. This follows by assigning weight proportional to $\exp(h)$ to an open edge with compatible spins and weight one to a closed edge. For $r=|x-y|\gg a$ take disjoint holes of radius $c r$ for a sufficiently small fixed $c>0$ about $x$ and $y$, clipped at the true wall. Given their exterior, including the spins on their artificial cuts, the conditional expectations of $X$ and $Y_y$ are bounded respectively by
$$
                 C r^{-1/8},\qquad C r^{-1}\max(1,r/\ell_y)^{1-\eta},
$$
where $\ell_y$ is distance to the true wall truncated below at $a$, and $0<\eta<1$. These bounds follow from (2) and the first line of [PC-14845, (S1)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/screen.md), respectively. The screening proof there is local. One may also rescale the whole square first to use it in a fixed host. Conditional independence gives the product bound for $|E[XY_y]|$. For $r=O(a)$ use $C a^{-9/8}$. With the area weight $a^2$, dyadic shells up to $s/2$ cost at most $C r^{7/8}$ each. The rest cost at most $C s^{7/8}$ in total, by summation of $(s/\ell_y)^{1-\eta}$ over wall layers. This gives (8). Integration shows that $s^{1/8}E^+_{B_s}X$ has the same limit as at criticality.

Hence $b(B_{Ku})$ tends to a limit $B_K$ for each of the indicated $K$, independently of the bounded temperature sequence. The limits are uniformly bounded above and away from zero by (3). They are Cauchy as $K\to\infty$ in this set. Indeed compare two fixed sufficiently large $K$ by (7) on the same sequence of meshes and test radii, then take limits. Define
$$
                     b_*=\lim_{K\to\infty} B_K .                   \tag{9}
$$
Comparison with a single such square by (7) now gives $b(D)=b_*+o(1)$ uniformly for domains containing $B_{r(u)}$ as $u\to0,\ a/u\to0,\ r(u)/u\to\infty$. Only the intermediate radii used in (7) must be small. The common constant is for the lattice normalization and test shape specified here.

## 4. Arbitrary spin pinning

In $B_d$ use the same search from the outside for an open circuit around $x$ in separated annuli between $\sqrt{ud}$ and $d/M$, with $M$ a large fixed constant. On finding $\Gamma$, expose the exterior bonds through $\Gamma$. A circuit connected to prescribed spins has their sign. The conditional law in the interior is plus or minus accordingly. A circuit without such a connection has a symmetric sign, and both conditional odd expectations vanish. On summing over successes, the absolute contribution to (1) is bounded by
$$
       \sup_\Gamma |b(\operatorname{int}\Gamma)-b_*|\,
                   a^{-1/8}P^\tau(x\leftrightarrow\partial B_d).
$$
Indeed the interior mean spin in absolute value with a known circuit sign is the probability of reaching that circuit. The arm factor including $a^{-1/8}$ is at most $C d^{-1/8}$ by shortening to $d/M$ and using [PC-14845, screening §1](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/screen.md) and (2). The supremum tends to zero by §3.

On failure, conditional on the bonds, the mean of the sign difference vanishes unless $B_u$ reaches the pins. Similarly the spin needs a connection from $x$. Shorten these arms to $d/M$. The joint event of failure and the shortened arm is local, so screening bounds its probability by a constant times that for ordinary FK in the free box. In **that** law failure is decreasing, the arm is increasing, and positive association gives an upper bound by the product of their probabilities. Failure has probability $o(1)$ by the annulus estimates. The arm bounds are $C(a/d)^{1/8}$ for $x$ and $C(u/d)^{1/8}$ for $B_u$. The latter follows by increasing the wiring at $d/M$ to wired and using (4) and (2). Thus both errors after normalization vanish. This proves (1), also along arbitrary joint sequences $u\to0,\ a/u\to0$. The same arm argument alone yields
$$
  |E^\tau X|\le C d^{-1/8},\qquad
  |E^\tau Z_u|\le C d^{-1/8}\quad (u\le d/(32M)),                 \tag{10}
$$
for $u/a$ sufficiently large. Constants can absorb bounded $d/a$ for the first bound.
