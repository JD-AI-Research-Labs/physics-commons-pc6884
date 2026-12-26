# Simultaneous thermal and magnetic scaling

The local reconstruction has a consequence for a second perturbation. Fix the thermal parameter and boundary or plane-state choice of the main result. Let $g$ be any real continuous function on the observed closed square, periodic in the torus case. Add to the **logarithm of the weight** the term
$$
                   a^{15/8}\sum_x g(x)\sigma_x=\Phi_a(g) .
$$
Retain the Edwards–Sokal bond rule given the spins. For a plane state this means reweighting that state using sites of the window only. There is no assumption about a homogeneous magnetic perturbation throughout the infinite plane.

Let $\mathbb P$ be the limiting joint law in the absence of this term. The joint law of all the geometric variables and the field under the new weights converges to
$$
               \frac{d\mathbb P_g}{d\mathbb P}
                  =\frac{\exp(\Phi(g))}{E\exp(\Phi(g))}.           \tag{20}
$$
In particular this density is measurable from the **two colored quad sets**. For a continuous $g$ the evaluation denotes the mean-square extension from smooth interior tests in [field §3](field.md#3-tightness-and-integrability), using the collar argument also at the observation cutoff. To prove (20), that approximation and joint convergence give convergence including the evaluation at $g$. Equation (14) gives uniform integrability of its exponential at any fixed real multiplier. Pass to the limit in both the numerator with any bounded continuous test and the denominator, which has strictly positive limit. Formula (15) and approximation give the measurability statement. Thus, for example, the conditional law of the rest of the picture given the signed crossing sets has a common version at every fixed magnetic tilt.

There is also a finite-mesh approximation in total variation, even for observables that need not have limits. For a smooth interior $f$ and $A>0$ put
$$
      W_{a,u,A}(f)=
             \min\big(\exp(b_*^{-1}P_{a,u}(f)),A\big).
$$
Reweight the original configurations by this variable divided by its mean. Then
$$
  \lim_{A\to\infty}\limsup_{u\downarrow0}\limsup_{a\downarrow0}
   \left\|\frac{W_{a,u,A}(f)}{E W_{a,u,A}(f)}
               -\frac{\exp(\Phi_a(f))}{E\exp(\Phi_a(f))}\right\|_{L^1}=0 .
                                                                    \tag{21}
$$
Indeed $s\mapsto\min(e^s,A)$ is $A$-Lipschitz. At each fixed $A$ use (11) to compare to the same truncation of the exact tilt, then remove the truncation by (14). The normalizers of the exact weights are bounded away from zero by Jensen and the first absolute moment bound. The $L^1$ distance between normalized weights is at most twice the distance before normalization divided by the exact normalizer. This proves (21). For general $g$ one more outer limit, approximating by bounded smooth interior $f$, suffices by the same truncation and the collar estimate. Each square at a given scale uses only the two bits recording the signs present among its horizontal crossings.

## Finite sets of squares suffice to prescribed accuracy

In fact there is a uniform statistical version that places **no smoothness condition** on the magnetic profile. Keep the thermal sequence, the domain convention and the state selection fixed. Fix $M<\infty$ and $\epsilon>0$. There is a finite deterministic list of interior horizontal squares, independent of the mesh, such that for every sufficiently fine mesh one can recover the distribution of the **entire discrete sample** to total variation error below $\epsilon$ from the two bits per square. Precisely, the same randomization given the bits works for all deterministic arrays $|g_a(x)|\le M$ in the scaled tilt $\exp(\Phi_a(g_a))$. Use the lattice roundings of the specified squares. The statement concerns sampling from the correct law, and gives no bound on computational cost.

To prove this, fix a small error target $\xi>0$. By (14) and Jensen we can truncate the unnormalized exact weights at a common $A$ with $L^1$ error below $\xi$, and their means have a uniform positive lower bound. Omit a sufficiently thin wall collar before evaluating the truncated exponential, at additional cost below $\xi$ for fine meshes, by its Lipschitz bound and the uniform collar estimate. On the torus use the whole domain. Apply (11) to the array on the remaining region. The proof there uses only the norm bound and this fixed distance from the walls. Thus one fixed sufficiently small $u$ works uniformly for the clipped finite-mesh approximation at cost below $\xi$.

It remains to replace $Z_u(x)$ by $Z_u(y_a(x))$ with centers taken from a fixed finite list. Use a deterministic net of mesh size $v$ on the retained region, with $y_a(x)$ a rounded nearest net point. Then
$$
      \lim_{v\downarrow0}\limsup_{a\downarrow0}
                 a^2\sum_x E|Z_u(x)-Z_u(y_a(x))|=0 ,
$$
where the sum is restricted to that region. Indeed for any sequences $v\to0,a\to0$ take a further subsequence in the list coupling of [field §2](field.md#2-interpreting-the-integral-in-the-limit). Spread the sum over mesh cells. At almost every continuous location in the region the site and the chosen rounded point both tend to that location. Both statuses therefore stabilize to the same bits in probability. Boundedness at the fixed $u$ proves the assertion by integration. This argument also allows net points chosen off exceptional side levels. Taking $v$ sufficiently small yields a function of the finite bits whose $L^1$ difference from the exact weight is at most $4\xi$ uniformly for fine meshes, by $|g_a|\le M$ and truncation Lipschitz continuity.

Normalize these approximating weights as in (21). Call the law of the whole sample obtained this way $Q$, and the target tilted law $P$. They have total variation distance $O_M(\xi)$, uniformly in the array. Use the zero-field conditional distribution given the list of bits as the randomization. It is also the conditional distribution under $Q$, since the approximating weight depends only on these bits. Feeding it the true bit marginal under $P$ instead of the marginal under $Q$ changes the output law by at most $\|P-Q\|_{\rm TV}$, by contraction. Thus the total error is at most twice that distance. Taking $\xi$ sufficiently small proves the claim.
