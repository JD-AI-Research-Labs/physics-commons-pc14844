# Observing an energy insertion through a small hole

We work on squares or fixed rectangles with free boundary and on a fixed flat square torus, with mesh $a\to0$. Use the FK measure with $q=2$ and log odds
$$
          h=\log\frac{p}{1-p}=h_c+ta,\qquad |t|\le T.
$$
Write $P,E$ for the law and expectation on this host. We will apply duality to handle fixed spins. All distances in this proof are physical maximum-norm distances, with a lower cutoff $a$. Harmless changes of fixed factors in distances are allowed. Write $Y_x=(\omega_x-E\omega_x)/a$ for a bond centered at $x$.

## 1. Small scales and the test functions

Use [Duminil-Copin and Manolescu, DCM](https://arxiv.org/pdf/2011.15090). There is a fixed $b>0$, as small as needed depending on $T$ and the host, such that all tests on scales at most $100b$ are below the characteristic length in lattice units. We use

$$
 \Delta_p(r/a)\asymp a/r,\qquad
 \Delta_p(r/a,R/a)\asymp r/R,\qquad
 \pi_4(p;r/a,R/a)\le C(r/R)^{1+\sigma}
                                                              \tag{1}
$$

for $a\le r<R\le100b$, with $\sigma>0$. These follow from [DCM Theorem 1.6](https://arxiv.org/pdf/2011.15090#page=7), [equation (4.32)](https://arxiv.org/pdf/2011.15090#page=51), the critical Ising estimate $\Delta_{p_c}(n)\asymp 1/n$, and $L(p)\asymp |p-p_c|^{-1}$ by [DCM Theorems 1.3 and 1.11, equation (1.27)](https://arxiv.org/pdf/2011.15090#page=12). The proof of (1.27) in [§8.2.3](https://arxiv.org/pdf/2011.15090#page=77) treats both signs directly. The four-arm probability in (1) is for two primal and two dual arms alternating in an annulus. Its bound applies also in a buffered interior annulus with arbitrary exterior wiring by the relative mixing estimate of Theorem 1.6(v). To compare to an arbitrary wiring, first impose free or wired by an exterior pattern beyond a slightly smaller radius. Likelihood ratios between ordered wirings on a subbox increase with the local configuration, by comparing single-edge conditional odds given all other local edges. Thus extreme ratios are attained on all-open and all-closed configurations. This extends the two extreme estimates to intermediate wirings, also in a torus chart.

Consider a bounded function $H$, $|H|\le1$, of finitely many crossing tests in fixed polygonal quads. We may include the information which realized crossings belong to the same global cluster. More precisely, for each global cluster record the subset of tests that it realizes, keeping multiplicities and discarding empty records. All local crossing paths are geometric, with no jumps along any boundary identifications. Wiring enters only for assigning the global cluster of a realized crossing. A test may restrict paths to its quad. We can also use crossing tests of the complementary dual edges. In the torus the individual quads lie in charts. Reduce $b$ so that a square of radius $10b$ cannot intersect both target sides of a single test. Rounding the polygons within $O(a)$ is harmless in the estimates below.

For a square hole of radius $d\le b$ intersected with the host, reveal the following data $J_d$ on its edges.

* Record the partition of the contacts with the unrevealed graph by the open paths inside the hole.
* For every test also record the analogous partition restricted to the test graph, tagging each block by the target sides it touches. A tag is stored only on a block having a contact with the remaining graph. Include the dual version when needed. For a test with a target on the physical wall one records contacts with that target in the same way. In the wired dual graph, boundary vertices are treated as a single terminal for identifying the wired cluster. Use local geometric dual paths to tag contacts hitting this terminal and join them afterwards.

The primal global partition and the target tags suffice even for the cluster records. Inside the hole no whole crossing can occur. A crossing must therefore use at least one exterior edge, and its exterior pieces and interior connections determine its global cluster. For several disjoint holes, all data and the remaining edges together determine $H$. One can cut at half-edges to keep the sets of bonds disjoint, or simply use all vertices incident to an omitted edge as contacts. Only $O(a)$ changes to the radii below are needed for the dual graph.

Let $\ell_x$ be the distance to the physical boundary and the union of all test sides, taking the minimum with $b$ and rounding up to at least $a$. Constants below may depend on the fixed family. We prove that the total variation of the signed image, with no factor $1/2$, satisfies

$$
 \|E[Y_x\,\mathbf1_{\{J_d\in\cdot\}}]\|_{\rm TV}
       \le C u_x(d),\qquad
 u_x(d)=d^{-1}\max(1,d/\ell_x)^{1-\gamma}                         \tag{2}
$$

for some $\gamma\in(0,1/4)$. Here the hole is centered at $x$. Two more estimates below will allow both simultaneous use and subtraction of the leading pair singularity.

## 2. Boundary mixing and gluing

In a box of radius $v\le 20b$ centered at $x$, intersected with the host, vary the wiring at the **artificial** boundary, keeping the physical wall free. For the centered bond,
$$
  \operatorname{osc} E[Y_x\mid\text{exterior at }v]
      \le C v^{-1}\max(1,v/\ell_x)^{1-\eta}                      \tag{3}
$$
for some $\eta>0$. In the interior this follows by monotonicity and (1). When $v$ greatly exceeds the wall distance $l$, taken at least $a$, explore the wired artificial boundary cluster outside the radius $l/2$ square, with common uniforms for the lower wiring and closing off the cluster by all incident closed edges. If the upper cluster misses the inner square, the remaining laws there agree. Otherwise their difference in mean is bounded by $C/l$ by (1), with the trivial estimate at bounded lattice distance. The hitting probability is at most $C(l/v)^\eta$. Indeed, enlarging the free portion to the full square with wired outer boundary increases the chance of an ordinary open arm to the outer boundary. Dual circuits in spaced interior annuli block such an arm with conditional probability uniformly positive by [DCM Theorem 2.1](https://arxiv.org/pdf/2011.15090#page=16) and the spatial Markov property. The same argument bounds the probability of a geometric open arm from any smaller scale $u$ to $v$ by $C(u/v)^\eta$ with free physical walls. One may expose annuli one at a time, keeping a buffer from the next test. In the interior the analogous dual bound also holds.

Here and below the extremal coupling follows the order of the upper exploration. The lower sample retains its law by using its own successive conditional probabilities. When the upper cluster stops, all lower boundary contacts lie behind the same closed barrier.

We will use the following density bound. For holes whose tenfold enlargements are disjoint, the density of their joint edge marginal relative to the product of free reference marginals defined by restricting free laws on the respective radius-$8d$ boxes to the holes is at most $C^m$ for $m$ holes. This extends to holes meeting free walls. For a single hole of radius $d$, compare the extreme artificial wirings on the square of radius $8d$ with the same free walls. The likelihood ratio on the hole is maximized at all open. In the upper sample, **even conditional on all open in the hole**, the wired cluster from the artificial boundary misses the hole with probability at least $c$. Indeed the free portions may again be extended to full annuli with wired inner and outer boundaries, where a blocking dual circuit in the middle has probability at least $c$. At bounded lattice distances use finite energy, enlarging the buffer by a bounded number of steps if needed. On this miss the upper and lower samples agree on the hole, hence
$$
 c\,P_{\rm wired}(\text{all open in hole})
           \le P_{\rm free}(\text{all open in hole}).
$$
The same upper comparison of any larger wiring to free follows by monotonicity at the maximum. The proved upper comparison to free then suffices for the joint density by successive conditioning. Estimate (3), and hence (2) as proved below, continue to hold under each such reference marginal with the original host centering. The same is true of the pair estimate below because it uses only interior holes.

The density is a function of the ordinary internal contact partitions. Given these partitions, the weight of the exterior and its conditional law depend on no other data in the holes, by the FK component count. Thus for products of signed insertions in these holes, after testing against $H$, the absolute expectation is at most $C^m$ times the product of their total variations projected to $J_d$. We use the free reference choice throughout.

## 3. Projecting one insertion

First use only primal tests. For any function $|F|\le1$ of $J_d$, compute its value $F_v$ by forbidding paths inside the concentric square of radius $v$. Use this deletion for every partition and tag, without changing the outside edges. Telescope from the original value up to deletion at $d/8$ by doubling $v$ from order $a$. The term $F_{d/8}$ costs at most $C u_x(d)$ in expectation against $Y_x$ by (3), taking $\gamma<\eta$. In each difference the test depends only on edges outside $v$, and we may multiply (3) by twice the probability that the recorded data change. For the first difference from no deletion use $1/a$ in place of (3).

A change requires a geometric arm from $2v$ to the contacts at $d$. Moreover if $v\ll L=\min(\ell_x,d)$ it requires alternating four arms from $O(v)$ to $cL$. In fact no target lies in that smaller annulus and each test graph there is either absent or unrestricted. A connection affected by deletion joins two different pieces in the graph with the larger deletion. They go out to the contacts or to a target, so must remain distinct throughout the annulus. Between the two primal arms in the two intervening sectors are dual separations. The dual case exchanges colors. The first and last bounded factors in the annulus are immaterial. This argument also applies if a tag is lost from a contact, since reaching the tagged side still requires continuing beyond the smaller annulus.

Consequently, making the annuli disjoint with fixed buffers, a bound for the change probability is
$$
  C(v/L)^{1+\sigma}(L/d)^\eta\quad(v\le L),\qquad
  C(v/d)^\eta\quad(L\le v\le d).
$$
For the first bound condition on the outer arm edges, using (1) inside, and decrease $\eta$ as necessary. Summing the contributions first to $L$ costs at most $C L^{-1}(L/d)^\eta$, and from $L$ to $d$ at most this times $1+\log(d/L)$, proving (2).

This also proves a boundary RSW estimate we will use for **dual** tests. Take a single primal crossing of an entire fixed free rectangle with bounded aspect ratio. When $|t|\le1$,
$$
  \left|\partial_t P(H)\right|
    =\left|a^2\sum_x E[H Y_x]\right|
    \le C a^2\sum_x u_x(b)\le C'.                                  \tag{4}
$$
Use one hole in the preceding gluing rule. The last bound is uniform by the elementary strip area estimate near finitely many segments. At criticality the free crossing probability is bounded below by the free-boundary RSW theorem for FK-Ising, for instance [Duminil-Copin, Hongler and Nolin](https://arxiv.org/abs/0912.4253). Thus there is a uniform positive lower bound at $|t|$ sufficiently small. The proof is uniform over bounded aspect ratios by rescaling and rounding. Rescale any rectangle of diameter $s$ for the original parameter $t$, giving rescaled parameter $st$. After reducing $b$ if needed, this proves free boundary RSW on the required small scales. It holds also with larger wiring by monotonicity.

It follows that the dual geometric arm used above also costs $C(v/d)^\eta$ for a possibly smaller exponent, including at a physical wall. Block it by a primal open circuit, or a connected arch ending on the wall on either side of the inner square. At a corner use the two adjacent walls for the ends. Such barriers have uniformly positive probability by gluing a bounded number of fixed-aspect rectangles using the free lower bound and FKG. More explicitly, on a scale $s$ away from a wall-distance transition, every wall either misses the radius-$4s$ square or lies within $s/4$ of the center. Use the four strips between radii $s$ and $2s$ crossed in their long direction with full corner overlaps. Omit strips beyond near walls, and extend the remaining ones up to those walls. Only boundedly many dyadic scales are excluded by the transitions. For the wired dual contact the arm is measured up to **first** touching the terminal, without jumps along it. A change to the terminal tag must involve an ordinary arm from the altered area to a contact, since the terminal identifications themselves are fixed. This proves (2) also with dual tests. Independent edges between vertices already wired together can be omitted for identifying their global cluster and interior crossings.

## 4. Subtracting a close pair

Let $\rho=|x-y|\vee a$, allowing repeated bonds. Suppose $d\ge C_0\rho$ and the enlarged hole about $x$ of radius $10d$ misses the walls and all test sides. Take $C_0$ sufficiently large. With $C_{xy}=E[Y_xY_y]$, under the host law or the reference of §2,
$$
 \left\|E_{\rm ref}[(Y_xY_y-C_{xy})\,\mathbf1_{\{J_d\in\cdot\}}]\right\|_{\rm TV}
                     \le C\rho^{-2}(\rho/d).                       \tag{5}
$$
Within this hole the only relevant data are ordinary primal and dual partitions.

First, the spread of conditional means of $Y_xY_y$ for all wirings at distance $v\ge C_1\rho$ is at most
$$
                          C\rho^{-2}(\rho/v).                       \tag{6}
$$
Indeed, the marginal on the concentric box of radius $3\rho$ for any two such wirings has relative density differing from one by $O(\rho/v)$, by (1) and the relative mixing estimate as in §1. The likelihood ratio is a function only of its boundary partition. In integrating the density difference against $Y_xY_y$, use two smaller holes of radius $c\rho$ with disjoint buffers as in §2. For the likelihood ratio only the ordinary partitions in the holes are required. By (2) their cost is $C/\rho$ each. At separation $O(a)$ use the trivial $1/a^2$ bound. This proves (6). The host mean belongs to the range being compared. The same small-hole argument without the relative comparison yields $|C_{xy}|\le C/\rho^2$.

Now telescope as in §3. Start with deletion of radius $C_1\rho$ all at once. The initial change is supported on the four-arm event from $C_2\rho$ to $cd$ for $C_2$ a sufficiently large multiple of $C_1$. With the edges of this annulus fixed, testing the difference against $Y_xY_y$ still costs at most $C/\rho^2$ by the two small holes. Their ordinary partitions suffice because the first deletion removes both entire holes and the undeleted test uses only connectivity. Thus the initial change contributes $C\rho^{-2}(\rho/d)^{1+\sigma}$ by (1), including also the subtraction. For each later difference use (6) at $v$ times $C(v/d)^{1+\sigma}$, and for the final term just (6). The geometric sum proves (5).

Throughout the proof one may use constants to cover bounded distances. In particular a pair estimate at $d/\rho$ below any fixed threshold follows from the same two small holes or from finite energy, as long as the data on the larger hole only need ordinary connectivity. In products with marks separated by a bounded number of lattice steps, one may leave such individual bonds outside all holes and pay $1/a$ each by absolute values. All facts about conditional laws used above concern either a whole host or a buffered square inside it with arbitrary exterior wiring, so this convention does not affect the bounds.

## 5. Critical replacement at a fixed point

In this section only, set $t=0$. In a hole as in §4 away from sides and walls, with $a\ll r\ll d$, let $G_{x,r}$ be horizontal crossing of a lattice square of physical radius $r$ at an endpoint of $x$. Round $m=r/a$ down to an integer. Use the coefficient $a_m$ of the [ratio theorem and its square normalization](https://github.com/JD-AI-Research-Labs/physics-commons-pc14850/blob/bcbcd6b24d36833021dd498dfffb0588d3d957cb/partitions.md#3-the-square-observable) and set
$$
 V_{x,r}=a_m\Delta_{p_c}(m)(G_{x,r}-E G_{x,r})/a .
$$
Then the signed projection of $Y_x-V_{x,r}$ on $J_d$ under either of the same reference choices has total variation at most
$$
                            C d^{-1}(r/d)^\nu                       \tag{7}
$$
for some $\nu>0$. Indeed the oscillation of its conditional mean at $v\ge C_1 r$ is $C v^{-1}(r/v)^{\gamma_0}$ by [equation (9) there](https://github.com/JD-AI-Research-Labs/physics-commons-pc14850/blob/bcbcd6b24d36833021dd498dfffb0588d3d957cb/partitions.md). Centering by the host mean puts zero in the range. Repeat the telescoping in §4 using this estimate in place of (6), and $C/r$ for the first deletion from (2) and the pointwise bound on $V$. Take $\nu<\min(\sigma,\gamma_0)$. The same result holds in every bond direction. In particular both $Y_x$ and $V_{x,r}$ cost at most $C/d$ on this hole.
