# A common Poisson construction for every mesh

We use the [scale estimates](scales.md) and [compression lemma (6)](anchors.md). Continue to write $|\cdot|$ for maximum norm and $|\cdot|_1$ for the rate norm. Let $n\ge1$ be real, set
$$
 \pi_n x=\lfloor n x\rfloor/n,
$$
and let $\Pi$ be a Poisson process on ordered pairs of distinct points $u,v\in\mathbb R^d$ and positive costs $t$, with intensity
$$
 \tfrac12 |u-v|_1^{-\alpha}\,du\,dv\,dt .
$$
This is a sigma-finite intensity, finite on bounded regions away from the spatial diagonal. For each mesh $1/n$ project the endpoints of every atom by $\pi_n$, discard coincidences and give the undirected projected edge the offer
$$
 t_n=t\,\left(\frac{|\pi_n u-\pi_n v|_1}{|u-v|_1}\right)^\alpha .
 \tag{10}
$$
Keep the smallest offer per edge. For each fixed mesh the result is an independent exponential family. The change of time variable cancels the original spatial density up to the factor $\tfrac12|\pi_n u-\pi_n v|_1^{-\alpha}$, which is constant on each cell pair. The two orientations cancel the half. The rate on the edge between $i/n$ and $j/n$ is therefore
$$
 n^{-2d} |(i-j)/n|_1^{-\alpha}
 =n^\theta |i-j|_1^{-\alpha}.
$$
Independence follows from disjoint cell pairs. Thus the resulting distance $D_n(x,y)$ between $\pi_n x$ and $\pi_n y$ has exactly the joint law of $n^{-\theta}T(\lfloor nx\rfloor,\lfloor ny\rfloor)$ as $x,y$ vary. We use infima for the construction, noting that minima are attained almost surely on every fixed mesh.

## 1. Comparing two arbitrary fine meshes

We show that for every fixed $x,y$
$$
 D_m(x,y)-D_n(x,y)\longrightarrow 0
 \quad\text{in probability as }\min(m,n)\to\infty .
 \tag{11}
$$
Give the atoms independent uniform marks on $[0,1]$. Use the fraction $1-\epsilon$ with marks at most $1-\epsilon$ as the first process and the remaining fraction $\epsilon$ as an independent reserve, with $0<\epsilon<1/2$. Let $D_n^0$ use just the first process. It is at least $D_n$ and has the law of $D_n/(1-\epsilon)$. Hence by (1)
$$
 \mathbb E(D_n^0(x,y)-D_n(x,y))\le C_{x,y}\epsilon.
$$

On this first process take the geodesic on mesh $1/n$ and apply (6) in lattice units. The path law is unchanged by a common scaling of passage times. Given $0<\eta<1$, with probability at least $1-\eta$ there is an $r$ in $[\delta n,\Delta n]$ with $m_r(r/n)^\theta\le\eta$ and $(r/n)^\theta\le\eta$. Choose the first successful radius according to the fixed list. This choice, the anchors and all selected offers are measurable in the first process alone.

For each transition keep the offer on its last edge $\{w_i,u_{i+1}\}$ if that edge has lattice length at least $r$. Use the **same Poisson atom** on the mesh $1/m$. For such atoms $|\pi_n u-\pi_n v|\ge\delta$, so the second projected endpoints are distinct for sufficiently large $m,n$ and
$$
 t_m/t_n\le \left(1+2d(m^{-1}+n^{-1})/\delta\right)^\alpha .
$$
The sum of these new offers is at most $(1+o(1))D_n^0(x,y)$ for fixed $\eta$. The estimate uses no bound on where the path goes.

Keep one waypoint on mesh $1/m$ for every anchor $u_i$. Use the actual arrival site of the reprojected atom if the preceding transition had a kept edge, use $\pi_m x$ for the first waypoint and otherwise round $u_i/n$ by $\pi_m$. Each waypoint is within $m^{-1}+n^{-1}$ of its anchor in rescaled coordinates. For a kept edge we need to connect the current waypoint to the departure site of the reprojected atom. Since $|w_i-u_i|\le r$ in lattice units, the connection has length at most $r/n+2(m^{-1}+n^{-1})$. When the last edge was shorter than $r$ we instead connect directly to the next waypoint, at distance at most $2r/n+2(m^{-1}+n^{-1})$. The last anchor is within $r/n$ of $\pi_n y$, so one last connection to $\pi_m y$ suffices. This gives at most $m_r+1$ connecting pieces, each of length at most $2r/n+2(m^{-1}+n^{-1})$.

Use the reserve process on mesh $1/m$ to join these pieces. Conditional on the first process, (1) gives expected total connecting cost on the successful event at most
$$
 C\epsilon^{-1}(m_r+1)(r/n)^\theta\le 2C\epsilon^{-1}\eta
 \tag{12}
$$
for all sufficiently large $m,n$, since $r/n\ge\delta$. The bound for one piece follows by fitting its endpoints into a lattice cube of side at most $C m r/n$. No independence between different connecting costs is needed. The resulting walk, allowing repeated vertices, gives an upper bound on $D_m(x,y)$.

For any fixed $a>0$, Markov's inequality and the preceding estimates give
$$
 \limsup_{\min(m,n)\to\infty}\Pr(D_m(x,y)>D_n(x,y)+a)
 \le \eta + (C_{x,y}/a)(\epsilon+\eta/\epsilon).
$$
First send $\eta$ to zero and then $\epsilon$ to zero. Interchange $m,n$ for the other direction. This proves (11). The variables in (11) use the full unmarked cloud, so the marks introduced for the comparison do not enter the limit.

## 2. A continuous limiting distance

For compact boxes $K\subset\mathbb R^d$, $0<h<1$ and $a>0$, (1) gives
$$
 \limsup_{n\to\infty}
 \Pr\!\left(\sup_{x,y\in K,\ |x-y|\le h}D_n(x,y)>a\right)
 \le C_{K,p} a^{-p}h^{p\theta-d} . \tag{13}
$$
Indeed, cover $K$ by $O_K(h^{-d})$ boxes of side $h$, enlarged to include all such pairs with first point in the box. On mesh $1/n$ their projections fit inside lattice cubes of side at most $C n h$ for $n h\ge1$. Apply (1), Markov's inequality and the union bound. Take $p\theta>d$.

The triangle inequality controls a change of both arguments by the sum of the two corresponding short distances. Thus (11) on finite nets, followed by (13) with $h\downarrow0$, shows that $D_n$ are Cauchy in probability in uniform distance on $K\times K$. To realize continuous limits, interpolate the grid values multilinearly in the two arguments. The supremum difference from $D_n$ is bounded by twice the supremum of distances between grid neighbors in maximum norm on a slightly enlarged box. By (1) and the union bound over $O_K(n^d)$ such pairs the probability this exceeds $a$ is $O_{K,p}(a^{-p}n^{d-p\theta})$. The interpolated fields are therefore Cauchy in probability as well. A subsequence with summable probabilities of successive differences exceeding $2^{-j}$ on boxes of radius $j$ converges locally uniformly almost surely. By the Cauchy property the full family converges to the same continuous limit $D$ locally uniformly in probability. We may choose the subsequence so that the original step fields converge locally uniformly almost surely along it. Their symmetry, diagonal zeros and triangle inequalities pass to the limit.

Almost surely $D$ separates all points. In fact fix a rational center $z$ and rational $h>0$. If some $|x-z|\le h$, $|y-z|>3h$ have $D(x,y)=0$, then along the almost surely converging subsequence, for any $a>0$, eventually a crossing from radius $5nh/4$ to outside radius $5nh/2$ about $\lfloor nz\rfloor$ costs at most $a n^\theta$ in the unscaled model. This follows by rounding the two points, with $y$ in some finite box. By (3) the probability of the event is at most $C a h^{-\theta}$ for small $a$, hence zero. Countably many such choices separate every distinct pair.

Likewise for fixed $A>0$ the probability of any $|y|>3R$ with $D(0,y)\le A$ is at most $C(A+1)R^{-\theta}$ for large $R$, by the same subsequence argument and (3). Thus almost surely all finite-radius closed $D$-balls are Euclidean bounded, using integer thresholds at the origin and the triangle inequality. Continuity makes them Euclidean compact and hence compact for $D$. This also gives the Euclidean topology, since a continuous bijection from a compact set to a metric space has continuous inverse on its image.

The law of $D$ is translation invariant. For a common displacement $b$, use the grid translation $\pi_n b$ at mesh $1/n$ and then (13) for the vanishing rounding error. It also satisfies
$$
 (D(c x,c y))_{x,y}\ \stackrel{\rm law}{=}\ (c^\theta D(x,y))_{x,y},
 \qquad c>0,
$$
by $D_n(c x,c y)\stackrel{\rm law}{=} c^\theta D_{cn}(x,y)$ jointly and convergence for real mesh parameters. These field identities follow already from the finite-dimensional laws by continuity. The common Poisson construction concerns convergence of the rescaled laws. It does not assert almost sure convergence on one fixed unscaled lattice.

## 3. Convergence of the growth sets

For each fixed $a>0$, the rescaled lattice balls
$$
 \{i/n:D_n(0,i/n)\le a,\ i\in\mathbb Z^d\}
$$
also converge in probability in Euclidean Hausdorff distance to $K_a=\{y:D(0,y)\le a\}$.

First, almost surely $K_a$ is the closure of $\{y:D(0,y)<a\}$. For a given continuous proper metric the exceptional positive levels are countable. A point of $K_a$ outside that closure lies in a rational Euclidean ball on which the infimum of $D(0,\cdot)$ equals $a$. One can equivalently test the existence of a closed rational ball with minimum $a$ and a minimizer in its interior, using a countable exhaustion of the interior by compact balls. Thus failure is measurable. By scaling the probability of failure is constant over positive levels. Integrating over levels and using countability gives zero probability at each fixed level.

Now restrict the comparison to outcomes where both balls are in a fixed large Euclidean box. The probability of the complement is uniformly small as the box grows, by (3) and §2. Along any subsequence with almost sure local uniform convergence, every limit of lattice-ball points in that box lies in $K_a$. Conversely each strict sublevel point is approached by its rounded sites in the lattice balls, and such points are dense in the compact $K_a$. A finite net of them gives the inner approximation. Thus a fixed positive Hausdorff error with both balls in the box is eventually impossible on such a subsequence. Every subsequence admits a further one with the required almost sure convergence, proving the assertion after increasing the box.
