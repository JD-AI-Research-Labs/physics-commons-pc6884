# The signed crossing integral

This proof works for a free or fixed plus square, the flat square torus, and the window in a full-plane spin state. In the plane the observed square boundary is simply a cutoff. We need the colored FK crossing limit only. In particular we may use the argument at criticality before establishing any joint limit with spin contours.

Write $D$ for the open square or torus. Put
$$
       \Phi_a(f)=a^{15/8}\sum_{x\in\overline D}\sigma_x f(x),
       \qquad
       P_{a,u}(f)=a^2\sum_x f(x) Z_u(x),
$$
summing over lattice sites and taking each periodic site once. Start with smooth real $f$ compactly supported in $D$, and use $u$ small enough for its support. In this file $X,Z_u,b_*$ are from [the local comparison](ratio.md).

## 1. Mean square approximation

We claim that
$$
       \lim_{u\downarrow0}\limsup_{a\downarrow0}
       E\left|P_{a,u}(f)-b_*\Phi_a(f)\right|^2=0.                  \tag{11}
$$
Cut the support into cells of side comparable to $d$, for $d$ small and fixed. We can put a box of radius $d$ around each point of the support. For pairs of cells at distance more than $4d$, condition for each pair $x,y$ of summands outside the two boxes of radius $d$ centered there, keeping all spins on their artificial cuts. The interiors are independent with the respective pinned laws. For sufficiently small $u$ all four observations are internal. Thus the sum of these contributions in absolute value tends to zero by (1).

In one cell the two unscaled cell sums with summands $a^2 f(x)X(x)$ and $a^2 f(x)Z_u(x)$ each have second moment at most $C_f d^{4-1/4}$. Indeed for the first, the absolute expectation of the product of the two $X$ variables at distance $r$ is bounded by $C(r\vee a)^{-1/4}$, by conditioning in disjoint boxes at a fixed small fraction of that separation and using (10). At $O(a)$ separation use the pointwise bound. For the second use $C(r\vee u)^{-1/4}$ by the same reasoning, using the pointwise bound for $r\le C' u$ with a large fixed $C'$. Summation gives the stated cell estimates. There are $O(d^{-2})$ near cell pairs, including each cell paired with itself. Cauchy–Schwarz bounds their total by $C_f d^{7/4}$, which proves (11) upon decreasing $d$. All estimates are uniform on bounded thermal intervals.

## 2. Interpreting the integral in the limit

Let $\mathcal Q^\pm$ be the two closed lower sets of crossed quads in a subsequential limit. Write $Q_u(x)$ for the horizontal quad of radius $u$ centered at the continuous point $x$. Define
$$
     P_u(f)=u^{-1/8}\int_D f(x)
       \left(\mathbf1_{\{Q_u(x)\in\mathcal Q^+\}}
                -\mathbf1_{\{Q_u(x)\in\mathcal Q^-\}}\right)\,dx .
                                                                    \tag{12}
$$
The integral need use only $x$ on the support. The incidence condition is measurable by closedness of the membership graph in the quad topology.

Here is the continuity detail needed for (12). Include the colored, oriented FK contours in a subsequential coupling, using the tightness and macroscopic list convention of [PC-14844, loops §2](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/loops.md). In every compact interior chart, at **any** of the temperatures considered, the estimates used in [PC-14844, periodic §2](https://github.com/JD-AI-Research-Labs/physics-commons-pc14844/blob/caeed92705e25258ea75c5400549b32e968481c2/periodic.md) hold. They require the one-arm bound for medial traversals, an alternating four-arm exponent strictly above one, and uniformly positive probabilities for fixed-aspect buffered circuits of both types. They use just the local drawing with signs on its primal banks. The argument works in a planar chart and in an embedded torus disc. In particular the following statements hold for almost every translation $x$ at fixed $u$.

* On the limiting contours the four vertices are missed, there are no normal projection extrema on the respective sides, and no point of a side is visited twice. These are simultaneous statements by the one-arm estimate, countability of extremum levels and the four-arm estimate on the segments, followed by Fubini.
* The crossing statuses stabilize in a macroscopic list coupling. The argument of the cited §2 uses different-side traversals, and in their absence uses a corner witness to determine the central region. A witness of positive diameter exists with arbitrarily high probability as the cutoff decreases. In particular many small arcs at a corner cause no instability. The witness used here can be found on a contour contained in an arbitrarily small neighborhood of the vertex. Thus for a clipped picture it suffices to keep the drawing in a slightly larger region. The same proof allows sides tending to the given sides, including mesh centers tending to $x$ and lattice rounding. More explicitly, on each limiting finite list away from the vertices the different-side arcs persist under small perturbations by strict excursions across the sides, and extra ones would have separated limiting parameter endpoints. With a fixed witness all possible separators of its corner from the central region have positive minimum diameter. Their finitely many relevant endpoints have strictly ordered positions. One can first impose the witness at a fixed cutoff and then let the failure probability go to zero.

For a coupling of the closed lower sets as well, the status just obtained equals membership of the given square. In detail take countable strictly harder and easier rectangular perturbations tending to the square, moving all four sides. For almost every translation they meet the same genericity conditions. The preceding argument gives the same limiting status for sufficiently close perturbations, with probability tending to one. In the positive case use closedness, or persistence of the harder test. In the negative case a miss on a strictly easier quad excludes membership of the given square, since any hit in a small neighborhood of it would force the easier test. This uses the hit neighborhoods of the closed lower set topology. One may insert a second perturbation between the tests to pass between the thickened drawing and the graph. Thus the mesh bits at nearest lattice centers tend in probability to the bits in (12) in this coupling. This reasoning requires only the macroscopic lists on the containing chart for a local test, and it also applies to a full-plane window by using larger windows for the coupling.

Spread the sums over the mesh cells. Bounded convergence of the mean absolute errors at fixed $u$, followed by integration in $x$, proves convergence in probability of $P_{a,u}(f)$ to $P_u(f)$ in the coupling. Boundedness at fixed $u$ gives the same for every finite moment of the difference.

## 3. Tightness and integrability

We give a uniform estimate that will also allow a magnetic perturbation. For $m$ spin sites, write $d_i$ for the minimum of a small fixed constant, the distance to the true wall if present, and the distances to all other sites in the tuple, truncated below at $a$. By conditioning in disjoint boxes of radii small multiples of $d_i$, and using (10), we obtain
$$
                  \left|E\prod_{i=1}^m X(x_i)\right|
                           \le C^m\prod_{i=1}^m d_i^{-1/8}.       \tag{13}
$$
Leave sites at bounded lattice separations or within a bounded number of lattice layers of the wall outside the boxes, using the pointwise bound there. This includes repeated sites. As in [PC-14845, (P2)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14845/blob/47c806621f3b154caae9a94ebdf5ddcdafdd1548/torus.md), absolute values are taken after conditional integration.

For even $m\ge2$ and any real bounded $f$, we have
$$
               E|\Phi_a(f)|^m\le (C\|f\|_\infty)^m m^{m/4}.       \tag{14}
$$
Indeed expand and use (13). Apply Hölder with power four to the spatial sum with mesh area weights $a^2$ per site. The fourth power of the distance product contributes exponents $1/2$. Bound each such factor by a constant times one plus the wall power plus the sum of pair powers, retaining the mesh truncation. The expansion has at most $(m+1)^m$ terms, represented by directed graphs of outdegree at most one. A vertex with no outgoing edge can carry a wall factor. Integrate leaves pointing into their parent first. Each sum of a single inverse square-root power is uniformly bounded in the parent, including for a wall at a root. In each remaining cycle integrate one vertex by Cauchy–Schwarz using the uniform summability of the truncated inverse distance in two dimensions, then integrate the remaining path. This includes two-cycles. Each term therefore costs at most $C^m$. Taking the fourth root proves (14), since the total area is bounded. In particular all exponential moments of the absolute field evaluation are uniformly bounded for each fixed norm bound and exponent.

Use periodic Fourier series directly on the torus. For the other cases regard the fields as extended by zero to a larger fixed torus containing the closed square strictly inside. Each Fourier coefficient has bounded second moment by (14). The expected squared $H^{-s}$ norm is uniformly bounded for every $s>1$, by summability in dimension two. The compact embedding into $H^{-s'}$ for $s'>s$ gives tightness. This proves in particular tightness in $H^{-3}$, with the restriction to the open square understood by duality against the closure of compactly supported smooth tests in $H^3$.

All continuous tests on the closed square can be approximated in mean square by smooth interior ones, uniformly in the fine-mesh limit. To see the only extra issue, remove a collar of width $v$ along the boundary. The argument of (14) at $m=2$, applying Hölder on the restricted product set, supplies a factor $O((v+a)^{3/2})$ from its area. This applies also to the observation cutoff for a full-plane state. Uniform approximation away from the collar then suffices. Thus even the zero extensions have laws determined by the interior evaluations.

## 4. Reconstruction

Let $(\mathcal Q^+,\mathcal Q^-,\Phi)$ be any subsequential joint limit of the signs and the field. At fixed small $u$, §2 and tightness give joint convergence including (12), and uniform integrability follows from (14). Passing (11) to the limit yields
$$
             \Phi(f)=b_*^{-1}\lim_{u\downarrow0} P_u(f)
                     \qquad\text{in }L^2.                        \tag{15}
$$
In particular whenever the sign data have a unique limiting law, so do their joint laws with the field and with any other jointly convergent data. For clarity, take any two candidate limits in equal mixture. Each interior evaluation has the common approximation (15), hence is measurable with respect to the sign data under that mixture. A countable determining list of evaluations suffices. The preceding tightness and collar argument apply also to the zero extensions. This proves the claimed reconstruction, using just two crossing bits per square.
