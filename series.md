# A thermal series with local pair subtractions

Use the notation and tests $H$ of [the hole estimates](holes.md). We establish a locally uniform radius of real analyticity in the rescaled thermal parameter and convergence from critical data. The logarithmically divergent energy variance at two states prevents using the full tilt as a uniformly integrable density.

## 1. Subtractions and the geometric bound

At a fixed real base value $|t|\le T$, put
$$
 S=a^2\sum_x Y_x,\qquad
 B=a^4\sum_{x,y} C_{xy}\,\mathbf1_{\{\rho_{xy}\le c\min(\ell_x,\ell_y)\}},
 \qquad \rho_{xy}=|x-y|\vee a .
$$
Here $c>0$ is a small fixed constant. Set
$$
                    F_H(z)=E[H\exp(z S-z^2B/2)] .
$$
Both $F_H$ and $F_1$ use the same test sides to define $B$. For real $z$ their ratio is precisely $E_{t+z}H$, by the FK weights. Constants below can depend on $T$ and the tests but are uniform over $|t|\le T$ and the mesh. We prove
$$
                  |F_H^{(k)}(0)|\le C^k k! \qquad(k\ge1).           \tag{8}
$$

The derivative is the integral with counting weight $a^{2k}$ over labeled $k$-tuples of bonds, allowing repetitions, of
$$
 W(x_1,\ldots,x_k)
  =\sum_M \prod_{ij\in M}(-C_{x_ix_j})\
           E\left[H\prod_{i\text{ unmatched}}Y_{x_i}\right],         \tag{9}
$$
where $M$ ranges over partial matchings using only pairs allowed in $B$. This follows by distributing the derivatives over the two exponentials. No independence is involved.

Let $d_i$ be the distance to the nearest other label, capped at $b$, and put $u_i=u_{x_i}(d_i)$ from (2). For $k=1$ use $d_1=b$. In determining a nearest neighbor use a deterministic tie break giving mutual pairs as the only possible directed cycles, for example a total ordering of unordered pairs tied in distance. Call a mutual pair $ij$ interior if $\rho=\rho_{x_ix_j}<b$ and $\min(\ell_i,\ell_j)>K\rho$, with $\ell_i=\ell_{x_i}$ and $K>2/c$ fixed large. For these pairs put
$$
    D_{ij}=\min\big(\ell_i,\ell_j,\min_{l\ne i,j}
                          \{\rho_{x_i x_l},\rho_{x_j x_l}\}\big).
$$
Empty minima are infinite. We claim, for any fixed $0<\delta<1/4$,
$$
 |W|\le C^k k^{k/2}\prod_i u_i
               \prod_{ij\ \mathrm{interior}}(\rho_{x_ix_j}/D_{ij})^\delta .
                                                                    \tag{10}
$$

Call an interior pair isolated if $D_{ij}\ge K'\rho$, for a sufficiently large absolute $K'$. Nonisolated interior factors are bounded below by a positive constant. Group the matchings by their edges **other than** the isolated pairs. For each untouched isolated pair sum both options, inserting $Y_{x_i}Y_{x_j}-C_{x_ix_j}$ into the expectation. This is possible because the pair is allowed and the isolated pairs are disjoint.

Use a hole of radius $\epsilon D_{ij}$ for each such combined insertion and radius $\epsilon d_i$ for each remaining unmatched singleton, with $\epsilon$ fixed sufficiently small and $K'$ sufficiently large afterwards. The tenfold enlargements are disjoint because each chosen radius is a small fraction of every distance to a different group, and the pair fits well inside its hole. Individual singletons at bounded lattice separations can simply stay exterior as in the hole proof. By (2), (5) and the product rule in §2 there, the singles cost $C u_i$ and a combined pair $C \rho^{-2}(\rho/D_{ij})$. Each fixed match in the group costs at most $C/\rho_{xy}^2$ by the bulk estimate in §4 there, since it is allowed. Compared to the single factors $1/d_i\le u_i$ this gives a saving $d_i/\rho_{xy}$ at **each endpoint**. For every isolated pair touched by a fixed match at least one endpoint gives a saving at most $\rho/D_{ij}$. Thus the bound holds per group without $k^{k/2}$. The number of groups is at most $2^k k^{k/2}$ by choosing matched labels and pairing the least remaining one successively. This proves (10).

## 2. Integrating the nearest-neighbor factors

The integral of the product on the right of (10), excluding $C^k k^{k/2}$, is at most
$$
                              C^k k^{k/2}.                         \tag{11}
$$
We give details, since allowing a logarithmic loss for each mutual nearest pair would lose the uniform radius in (8).

One can integrate with Lebesgue measure after spreading each bond over a small square of side $a/10$ at its midpoint, with density bounded by a constant per variable. Distinct lattice orientations have bounded overlap. The original truncated distances still determine all choices, but every resulting distance power in a denominator can be bounded above using ordinary point distances after spreading, up to fixed factors. Likewise use distance to the actual finite union of segments for $\ell$, capped at the same upper cutoff. Points may lie just beyond a wall after spreading. The strip estimates hold there as well.

Rescale lengths by $s=b/\sqrt{k}$ as the new unit. Extract $s^{-1}$ from each $u_i$ and $s^2$ from each area element. The rescaled host area is $O(k)$, with side lengths of order $\sqrt{k}$. Below, all lengths are in these units. Write $w(x)$ for the minimum of one and distance to the rescaled segments. If there are no segments put $w=1$. The upper cutoff on $\ell$ is now $\sqrt{k}$. For a label with $d_i\ge1$, drop any pair saving and use the terminal weight $Cw(x_i)^{-1+\gamma}$. No edge leaves this label.

For other labels draw arrows to their nearest neighbors, with the following weights on directed edges from $x$ to $y$. Write $r=|x-y|$. Apart from constants, each edge kernel is restricted to $r\le 3$.

* For a regular edge use $r^{-1}$. If $\ell_i\le(K+2)d_i$, one can instead use the boundary weight $w(x)^{-1+\gamma}r^{-\gamma}$. These two possibilities bound the rescaled $u_i$ in their respective ranges.
* For every interior mutual pair with $d_i<1$, orient it by choosing one label first. Replace its two weights and its saving by the edge $r^{-2+\delta}$ from the first to the second, followed by a factor $D_{ij}^{-\delta}$ at the second. If $D_{ij}\ge1$ end there with weight one. If its minimum comes from a wall or test side, end with $C w(y)^{-\delta}$. Otherwise draw an edge of weight $|y-z|^{-\delta}$ to a third label attaining that minimum. Distances from either member to the third are comparable by the triangle inequality and nearest-neighbor choice. The same is true of the two distances to the union of segments in this interior case. The combined bound follows directly from $\rho^{-2}(\rho/D_{ij})^\delta$.

In the last rule the first label has a heavy edge and the second a light edge or a terminal. The third label is different from both. The weights shown are bounds after spreading with the common rescaling already extracted. If $s<a$ then every label is terminal. Otherwise the allowed arrow lengths after spreading are indeed bounded by three. We can now enlarge each integral to the entire product of the rescaled regions, retaining just its indicated edge kernels and terminal weights.

For a fixed choice of coded arrows, let $l$ be their number and $m$ the number of directed cycles. The integral is at most
$$
                              C^k k^{k-l+m}.                       \tag{12}
$$
To see this, integrate first the trees into their roots or cycles, always from a leaf. Every outgoing kernel has integral at most $C$ in its source variable uniformly in the target. For boundary edges use the following elementary estimate, also valid across the torus identifications. On a ball of radius $h\le 10$, the integral of $w^{-1+\gamma}$ is at most $C h^{1+\gamma}$ by slicing normally to the segments. Thus an additional singularity of degree strictly below $1+\gamma$ centered anywhere in the ball is integrable with uniform bound by dyadic summation. A terminal weight costs at most $Ck$ on the whole region. This accounts for $k-l$ terminals.

Each cycle also costs at most $C^{\text{length}}k$. Here are details of the short-cycle issue.

* On a cycle compress each heavy edge followed by its light edge by integrating their intermediate point. This gives a bounded-range kernel at most $C(1+|\log r|)$ near zero, since the two degrees add to two. Indeed split at distance $2r$ from the first point, use scaling inside and sum equal-size dyadic bounds outside. Use $C r^{-\delta}$ instead, on the enlarged fixed range. There is no resulting self-loop since the light edge goes to a third label.
* On the remaining cycle all edge powers are at most one. For a boundary vertex, integrate that vertex using its boundary weight and its incident distance powers if the incoming edge has degree less than one. The total degree is at most $\gamma+\delta$ or $2\gamma$, below $1+\gamma$. Products of two distance singularities are bounded by the sum of their combined powers about the two centers. This breaks the cycle, leaving an ordinary chain, with any weight of the previous vertex retained there. If all incoming edges at boundary vertices are regular of degree one, take a boundary edge followed by a nonboundary edge and integrate their common vertex. It has no boundary weight and the two powers add to less than two. Again a bounded kernel suffices, retaining the source's boundary weight. Such a transition exists unless all vertices are boundary vertices, already covered. The remaining chain is integrated from leaves as above, ending with one terminal. The argument includes two-edge cycles.
* In the absence of boundary weights, two successive powers adding to less than two similarly break the cycle. An all-regular two-cycle is excluded. It would have been an interior pair already processed or a noninterior mutual pair with at least one boundary edge. In a cycle of at least three regular edges one may first combine two into a logarithmic kernel and then break it with the next edge.

This proves (12). There are at most a constant to the power $k$ choices of vertex types and terminal sets. For a fixed set of $l$ sources, the sum of $k^m$ over directed graphs is bounded by $C^k k^l$. Indeed choose the subset of $j$ cyclic vertices, sum $k^{\#\text{cycles}}$ over permutations on that subset, and allow arbitrary targets for the other $l-j$ arrows. The permutation sum is $k(k+1)\cdots(k+j-1)\le(2k)^j$, by inserting one symbol at a time. Thus the sum of (12) is at most $C^k k^k$. Reinstating $s^k$ proves (11). Combining with (10) gives (8) since $k^k\le e^k k!$.

For each fixed $k$ this argument also gives uniform integrability at all forbidden diagonals and walls. Indeed after spreading, the same finite sum of integrable kernels independent of the mesh dominates the integrand in absolute value. A shrinking neighborhood of a union of diagonals or sides has vanishing integral, including any repeated discrete bonds.

## 3. Thermal transfer

Suppose the critical joint laws of a bounded test $H$ and finitely many interior square crossings determine unique limits of
$$
                   E_0\left[H\prod_i G_{x_i,r_i}\right],\qquad
                   E_0\left[\prod_i G_{x_i,r_i}\right].             \tag{13}
$$
It suffices that these limits hold at almost all choices of centers and at a sequence of available radii tending to zero, with the rounded centers in each mesh. Here $H$ can vary with the mesh as in the hole proof. In particular it can be a function of global cluster records of the original tests. The auxiliary squares in (13) use only their own uncolored crossing statuses.

We need one universal critical normalization
$$
                \lim_{m\to\infty} m a_m\Delta_{p_c}(m)=A\in(0,\infty).
                                                                    \tag{14}
$$
First $m\Delta_{p_c}(m)$ converges to a positive constant. Use [Hongler and Smirnov, Theorem 1](https://arxiv.org/pdf/1008.2645#page=5) for both spin boundary conditions, multiplying the difference of adjacent spin product means by $p_c/2$ by Edwards–Sokal. Smooth domains inscribed in and circumscribed about the unit square give bounds by monotonicity of the wired and free means separately. Their conformal radii at the center converge to that of the square by kernel convergence. The slight boundary offset in the plus-spin discretization is absorbed in these strict inclusions. This argument also verifies the critical input of (1). Next use two concentric lattice squares of radii $m$ and $Nm$ for fixed large integer $N$. The wired-minus-free change in the probability of horizontal crossing of the smaller square has a limit as $m\to\infty$ by the critical square input, and is bounded below by $c/N$ by (1). By [the ratio estimate (9)](https://github.com/JD-AI-Research-Labs/physics-commons-pc14850/blob/bcbcd6b24d36833021dd498dfffb0588d3d957cb/partitions.md), dividing $m\Delta_{p_c}(Nm)$ by this crossing difference gives $m a_m\Delta_{p_c}(m)$ to within $O(N^{-\gamma_0})$, uniformly in $m$. Letting $N\to\infty$ proves (14), including positivity by the two-sided comparisons.

At base value zero, for fixed distinct positions off walls and sides, (7) and the hole product rule give a vanishing error on replacing all centered $Y$ insertions against $H$ by the $V$'s as the common radius tends to zero, uniformly in sufficiently fine meshes. Indeed take disjoint holes at fixed small radii about those points and telescope one replacement at a time. The same applies with $H=1$, in particular to each covariance in (9). At each fixed replacement radius the expectations converge by (13) and (14). Thus the signed integrand in (9) has a critical limit almost everywhere. One may choose $c$ generically in defining $B$ so the cutoff equalities are Lebesgue null sets, by Fubini. Represent the counting sums as integrals by assigning each lattice orientation its own mesh cells about the bond centers, extending by zero outside. The spreading proof of (11) applies equally to these cells, using a larger fixed support bound for edge kernels if needed. The uniform integrability at the end of §2 proves convergence of every derivative at zero for $F_H,F_1$.

Finally (8) gives a disc of radius independent of the mesh about every real base point in $[-T,T]$ on which $F_H$ is bounded by two and $|F_1-1|\le1/2$. This uses the Taylor series of the finite sums for each fixed mesh. Their ratio agrees on overlaps by the identity theorem. The family of crossing expectations is therefore locally bounded and holomorphic on the union of the discs. Every subsequential analytic limit agrees near zero by the just-proved coefficient limits, hence everywhere on this connected neighborhood by analytic continuation. Normal-family compactness proves full convergence, locally uniformly there, to a real analytic function on the real interval. In particular convergence holds for any $t_a\to t$.

For the spin convention of the question $p=1-e^{-2\beta}$, so for $\beta=\beta_c+\lambda a$ the limiting log-odds parameter is $t=2\lambda/p_c$. For a planar dual law the log-odds difference changes sign, since $h^*=\log 2-h$.
