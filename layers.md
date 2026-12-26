# Finitely many spin layers are equivalent in law across temperatures

In the fixed plus square, every fixed finite number of outer nesting layers of the limiting spin loops has a law mutually absolutely continuous with the corresponding critical law. Densities in both directions belong to every finite $L^p$ for $p\ge1$, and both relative entropies grow at most linearly in the number of layers. This answers [Cahen, Garban and Sepúlveda, Question 1](https://arxiv.org/pdf/2610.02064#page=33) in the square. In conjunction with [the full-ensemble singularity](temperature.md), the distinction between observing finitely many layers and all layers is essential.

The entropy method here is adapted from [Feng, §§3–6](https://arxiv.org/pdf/2610.32860) and the [boundary comparison in PC-2571](https://github.com/JD-AI-Research-Labs/physics-commons-pc2571/blob/5495e5cbde6b59207687fe04fe3659beff8d54ba/comparison.md). We reveal a set grown from the boundary instead of following a single interface. All comparisons take place between plus squares.

## 1. A common exploration

Work in lattice units at $a=1/n$ with fixed plus spins on the square's perimeter. Fix $k\ge1$. At a spin site define its cost to be the minimum number of sign changes along a path to the perimeter using side **or diagonal** steps. Reveal all sites of cost at most $k$ and all their neighbors in these eight directions. This is a legitimate exploration. Start with the pins and reveal neighbors of every site reached with cost at most $k$, updating costs on the observed subgraph until there are no further queries. Each reveal can use a fixed tie-breaking order. At termination a path of cost at most $k$ is entirely known by induction along the path. Write $g$ for the resulting transcript, including the revealed spins.

Every revealed site has cost at most $k+1$. Every revealed site adjacent to a site left unobserved has cost exactly $k+1$, hence has sign $(-1)^{k+1}$. Conditional on $g$ the unobserved nearest-neighbor components have independent Ising laws with monochromatic boundary. Indeed the adaptive transcript imposes only the observed spin values. All tests below use the same local noncrossing rule at each checkerboard.

The outermost $k$ layers of the spin drawing are determined by $g$. Here the layer number of a loop is one plus the number of loops strictly containing it, in the rounded disjoint Jordan drawing. To verify the assertion, fix one completion. From the exterior, any point on the outside bank of a loop at depth at most $k$ can be approached through its successive ancestor regions, crossing just those ancestors. In a finite family of disjoint Jordan curves these regions are the connected components between parent and children. In spin cells this gives a path with at most $k-1$ changes. Within one region the side steps or diagonal joins of the chosen resolution suffice. The transverse crossings of ancestors may be taken across ordinary disagreement bonds. Such paths, including the spins needed for their local turns, are all revealed, since the four cells at any turning face are mutual neighbors in the exploration graph. This applies along the entire loop on its exterior bank. Thus its oriented edges and turns persist in every completion. The approach path still crosses exactly the same ancestors, giving the same depth. Reversing the roles of the completions proves the assertion.

## 2. Proximity to the revealed set

Use the bonds $e$ incident to at least one unpinned site and Euclidean midpoint distances. Write $D_e$ for distance to the pinned sites, $L_e$ for distance to the set of all observed sites, including the pins. Define
$$
              \Pi(g)=1+n^{-2}\sum_e W_e,\qquad
              W_e=\log^+\frac{D_e}{1\vee L_e}.
$$
We will use
$$
             \sup_{n,\ |\beta-\beta_c|\le M/n} E_\beta e^{t\Pi}<\infty
                              \qquad(t>0).                         \tag{30}
$$
Constants may depend on $k,M,t$. It suffices to work at sufficiently large $n$.

For an ordered list of $m$ bonds, possibly repeated, let $s_i$ be the minimum of $D_{e_i}$ and the distances to the other listed midpoints, truncated below at one. Then for arbitrary $r_i\ge1$
$$
               P_\beta\big(L_{e_i}\le r_i\text{ for all }i\big)
                    \le C_k^m\prod_i(1\wedge r_i/s_i)^\alpha      \tag{31}
$$
for some $\alpha>0$. Indeed use disjoint buffered annuli between radii $C r_i$ and $c s_i$ at the respective centers. Take $c>0$ small enough also for the thermal rectangle bounds, depending on $M$. Require the five alternating dual and primal circuits of [spin §2](spin.md#2-reading-spin-crossings) in separated strips of each fixed-ratio annulus. Each such event has conditional probability bounded below given the exterior FK bonds. The two isolated primal circuits have opposite signs with probability one half independently across successful annuli given the bonds, since the selected clusters are finite, mutually disjoint and avoid the pins. Thus the numbers of opposite-sign pairs dominate independent binomial counts with a fixed positive parameter, by successive conditioning on the disjoint annuli and then thinning.

Every path to the boundary from a queried site near the center must meet these two nearest-neighbor circuits in radial order. A diagonal step cannot cross a horizontal or vertical lattice edge in its interior. In each successful annulus this costs at least one sign change. Since the queried site has a path costing at most $k+1$, at most $k+1$ successes are possible there. For each center there are at least $c'\log(s_i/r_i)-C'$ trials whenever this lower bound is positive. Bounding the lower binomial tails exponentially gives (31), with constants absorbing small ratios.

Integrating (31) over $r_i=D_{e_i}e^{-v_i}$, $0\le v_i\le\log^+D_{e_i}$, yields
$$
             E_\beta\prod_i W_{e_i}\le C_k^m
                        \prod_i(1+\log^+(C n/s_i)).
$$
The cases $D_{e_i}<1$ give zero on the left. To sum the bound with $n^{-2}$ per bond, use $1+\log^+(C n/s_i)\le C'(n/s_i)^{1/8}$ and the fourth-power argument of [field §3](field.md#3-tightness-and-integrability). After scaling by $1/n$ there is a constant term, a wall term and at most $m-1$ pair terms per factor. The fourth powers of the distance products use exponent $1/2$, and the integral per directed graph costs at most $C^m$ as before. The same sums work on bond midpoints since the truncation is at $1/n$ and there are two grid orientations. Thus $E_\beta(\Pi-1)^m\le C_k^m m^{m/4}$, which proves (30) by the exponential series.

## 3. Comparing variances

Put $H=\sum_e\sigma_{e_-}\sigma_{e_+}$ on the indicated bond set. Write $\chi_\beta(e;r)$ for the sum of full-plane energy covariances against all bonds at midpoint distance at most $r$ from $e$. Set
$$
                X_\beta=\sum_e \chi_\beta(e;1\vee(D_e/3)).
$$
By [Feng, Theorem 6.1](https://arxiv.org/pdf/2610.32860#page=35), $\operatorname{Var}_\beta H\le X_\beta+C n^2$. The size parameter of that square can be taken to be the side length in lattice sites of the unpinned square, changing the window bound by a fixed factor. For the other direction of the comparison we have
$$
              \operatorname{Var}_\beta(H\mid g)
                      \ge X_\beta-C n^2\Pi(g).                    \tag{32}
$$
Indeed, the variance conditional on $g$ is the sum of component variances by §1. Spin reversal within a minus component with its boundary gives the plus energy law there. All its energy covariances are nonnegative by the Griffiths inequalities. For $L_e\ge90$ keep only the pairs about $e$ out to radius $\lfloor L_e/3\rfloor$. All sites up to twice this radius belong to the same unobserved component. [Feng, Theorem 5.11](https://arxiv.org/pdf/2610.32860#page=33) gives the full-plane sum to this radius up to bounded additive error. The omitted shells up to $1\vee(D_e/3)$ in the full-plane sum cost $C(1+W_e)$ by (28) of Feng. For $L_e<90$ discard the terms about $e$ entirely and bound the whole full-plane sum by $C(1+\log^+D_e)\le C'(1+W_e)$ by the same estimate. This proves (32).

## 4. Likelihoods and limits

For an admissible transcript let $Q_g(z)=\log P_{\beta_c+z\lambda_a/n}(g)$ where the temperature of interest is $\beta_c+\lambda_a/n$ with bounded $\lambda_a\to\lambda$. A derivative of the logarithm of a restricted partition sum gives the conditional mean of $H$ and a second derivative the conditional variance, with the respective chain factors. Hence
$$
             Q_g''(z)=\frac{\lambda_a^2}{n^2}
                   \big(\operatorname{Var}_\beta(H\mid g)
                                 -\operatorname{Var}_\beta H\big)
                            \ge -C\Pi(g).
$$
For fixed $h>1$ or $h<0$, choose the window to include the segment between $\min(h,0)$ and $\max(h,1)$. Convexity after adding $C z^2\Pi(g)/2$ shows
$$
          hQ_g(1)+(1-h)Q_g(0)\le Q_g(h)+C h(h-1)\Pi(g)/2 .
$$
Exponentiate and sum using (30) under the law at $h$. This bounds the $h$-th moment under the critical law of the transcript likelihood ratio uniformly in mesh. For $h<0$ it also bounds the order $1-h$ moment of the reciprocal ratio under the thermal law. The same positive moment bounds in both directions pass to every function of the transcript by conditional Jensen.

Take the first $k$ layers, using the same fixed turns at both temperatures. They converge as collections in the macroscopic curve metric. Indeed by [spin §3](spin.md#3-forgetting-orientations-at-a-plus-wall) the limiting loops are simple, disjoint and avoid the boundary, and at every positive diameter cutoff avoiding atoms there are finitely many matched loops. Their layer numbers stabilize by winding and the fact that every enclosing loop is at least as large as the enclosed one. These macroscopic restrictions at decreasing cutoffs determine the law of the locally finite loop collection. For a finite list of such restrictions pass the Hölder inequalities for bounded continuous tests to the limit. By duality the limiting likelihood ratios have the same $L^p$ bounds for each $1<p<\infty$. The bounds are independent of the cutoff, so they persist on the full generated sigma field by increasing finite restrictions and conditional expectation, or martingale convergence. This proves the claimed equivalence of the first $k$ layers. The dependence of (30) on $k$ prevents taking a uniform bound as $k\to\infty$.

There is a direct growth bound for the relative entropies. In (31) at a single midpoint one can take $C_k\le C e^{Ck}$ and $\alpha$ independent of $k$, by bounding the probability of at most $k+1$ successes among $N$ trials by $e^{k+1}(1-c)^N$ using the negative exponential moment of their count. Hence $E_\beta W_e\le C(1+k)$ by integrating $\min(1,C e^{Ck-\alpha v})$ in $v$, and $E_\beta\Pi\le C'(1+k)$. Taylor's inequality from the lower bound on $Q_g''$ gives
$$
      Q_g(1)-Q_g(0)\le Q'_g(1)+C\Pi(g)/2,\qquad
      Q_g(0)-Q_g(1)\le -Q'_g(0)+C\Pi(g)/2 .
$$
Each score has mean zero at its own parameter. Thus both transcript relative entropies are at most $C(1+k)$. The same bounds pass to the layers by data processing, lower semicontinuity at the finite restrictions and exhaustion.
