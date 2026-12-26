# Growth bounds at the power scale

Let $|\cdot|$ denote maximum norm and $Q(x,r)$ the closed lattice cube of radius $r$ in that norm. Rates use $\ell_1$ distance throughout. Write $\theta=\alpha-2d\in(0,1)$. These estimates extend the two-dimensional arguments in [our companion work on PC-12915, §§1–3](https://github.com/JD-AI-Research-Labs/physics-commons-pc12915/blob/2734e68f4b7e14c99b2d5d3a140863fa50e39cd0/scale.md) to all $d\ge1$. We give the proofs.

First, the total rate $\Lambda=\sum_{v\ne0}|v|_1^{-\alpha}$ is finite. Starting at a given vertex, the expected number of simple paths of exactly $j$ edges and time at most $t$ is at most $(\Lambda t)^j/j!$ by integrating the product of the rates over the time simplex. Thus for each fixed origin and time bound almost surely only finitely many such paths of any length exist. With countably many origins and integer time bounds, every passage time is attained almost surely. We may choose a simple geodesic measurably, for example by enumerating finite paths. Ties between distinct simple paths with given endpoints also have probability zero.

## 1. Diameters

Write $D_l$ for the largest passage time between two sites in a cube of side $l$ lattice sites, restricting to edges internal to the cube. For each sufficiently large fixed $p$ there is $C_p$ with
$$
 \|D_l\|_p\le C_p l^\theta,\qquad l\ge1. \tag{1}
$$
Moreover for every $\epsilon>0$ and some fixed integer $M>1$,
$$
 \inf_{j\ge0}\Pr(D_{M^j}\le\epsilon M^{j\theta})>0. \tag{2}
$$

Choose $p,M$ so $\lambda=2M^{d/p-\theta}<1$. For $l=M^j$, $j\ge1$, split into $M^d$ equal subcubes. The fastest edge between each pair has rate at least $(l/M)^{2d}(dl)^{-\alpha}$. The maximum $E_l$ of these bridge times has $L^p$ norm at most $C_{p,M}l^\theta$. Also $\Pr(E_l\le a l^\theta)\ge c_{M,a}>0$ for every $a>0$, by independence over pairs. The bound
$$
 D_l\le 2\max_{i\le M^d}D^{(i)}_{l/M}+ E_l
$$
gives (1) at these lengths by taking norms, dividing by $l^\theta$ and iterating the contraction with factor $\lambda$. For arbitrary $l$, use the largest power $k=M^j\le l$. When $k\ge2$ cover each coordinate interval by at most $2M+2$ overlapping length-$k$ subintervals inside it, stepping by at most $k-1$ and ending flush with the far side. Their products cover the cube by a bounded number of side-$k$ cubes with connected overlap graph. The sum of their internal diameters bounds $D_l$. Bounded $l$ are immediate from the direct edges.

For (2), stop the recursion after $h$ levels. The normalized contribution bounded by $2^h$ times the maximum subdiameter divided by $l^\theta$ has $L^p$ norm at most $C_p\lambda^h$ when $j\ge h$. Fix $h$ so this contribution is at most $\epsilon/2$ with probability at least $1/2$. Require all bridge maxima in the first $h$ levels to be at most $a$ times their respective side lengths to the power $\theta$, where $a\sum_{i<h}(2 M^{-\theta})^i\le\epsilon/2$. There are finitely many independent requirements of uniformly positive probability, independent of the stopped subdiameters. If there are fewer levels, stop at singletons. This proves (2).

## 2. Lower tails of crossing times

For all sufficiently small $a>0$,
$$
 \sup_{r\ge1} \Pr\big(T(Q(0,r),Q(0,2r)^c)\le a r^\theta\big)
 \le C a. \tag{3}
$$
Here $T$ between sets is the infimum over all pairs. Paths are unrestricted. Write $p_r(a)$ for the probability inside the supremum.

First use integer radii. Fix an integer $M$ so large that $\lfloor M/16\rfloor>(2M)^\theta+2$. For $r\ge2M$ put $l=\lfloor r/M\rfloor$. The probability of an edge of maximum-norm length greater than $l$ incident to $Q(0,2r)$ with time at most $a r^\theta$ is bounded by
$$
 C r^d a r^\theta l^{d-\alpha}\le C_M a.
$$
This follows by summing rates. Otherwise every step of a proposed fast path through its first exit has length at most $l$.

Take the first vertices reaching the levels $r+16il$ in maximum norm for $i=0,\ldots,\lfloor M/16\rfloor-1$. Their radii lie within $l$ above the indicated levels. Round each to a point of $l\mathbb Z^d$ at distance at most $l/2$. From each such vertex follow the path to its first exit from the radius-$2l$ cube about its rounded center. These segments exist before or at the original exit and stay in the respective cubes of radius $3l$. The latter are pairwise disjoint by separation in radius. The initial vertices are in the cubes of radius $l$.

At most $(r/l)^\theta\le (2M)^\theta$ of the segments can cost more than $a l^\theta$. Hence at least two are fast. The possible centers number $O(M^d)$. For any specified pair having disjoint radius-$3l$ cubes, the two crossings restricted to those cubes are independent, and each has probability at most $p_l(a)$. Thus
$$
 p_r(a)\le C_M a+C'_M p_l(a)^2.
$$
For $1\le r<2M$ even the first edge costs at most $a r^\theta$ only with probability bounded by $C_M a$ after summing the rates from the initial cube. The recursion gives (3) by induction for small $a$, using $2C_M a$ as the inductive bound after enlarging $C_M$ once. For noninteger $r$ the inner cube has radius $\lfloor r\rfloor$ and the outer radius is at least $2\lfloor r\rfloor$, so only the factor $2^\theta$ in the time threshold is needed.

## 3. Confinement with positive probability

For any fixed $A>0$ and $b>0$,
$$
 \liminf_{n\to\infty}\Pr\big(T(Q(0,bn/3),Q(0,bn)^c)>A n^\theta\big)>0 .
 \tag{4}
$$
Choose $a>0$ so that (3) is below $1/2$. Fix a large integer $J$ and put $l=\lfloor b n/J\rfloor$. Require that no edge longer than $l$ incident to $Q(0,bn)$ has time at most $A n^\theta$. Its probability is at least
$$
 \exp(-C (b n)^d A n^\theta l^{d-\alpha}),
$$
bounded away from zero at each fixed $A,b,J$. Also forbid crossings costing at most $a l^\theta$ from radius $l$ to outside radius $2l$ about every center of $l\mathbb Z^d$ within distance $bn+2l$ of zero. These $O(J^d)$ restrictions each have probability at least $1/2$ by (3). All restrictions are increasing events in the independent times, so their joint probability is at least the product. One can first restrict the paths and edges to finite boxes, using positive association there by successive one-variable conditioning, then pass to decreasing events.

A path from the inner cube exiting $Q(0,bn)$ by time $A n^\theta$, stopped at first exit, can now take only steps of length at most $l$. Starting at its initial vertex, repeatedly round the current vertex to a nearest grid center and follow the path to the first exit from the corresponding radius-$2l$ cube, until the remaining portion has no such exit. Each completed portion moves at most $4l$ in maximum norm and costs more than $a l^\theta$. The final incomplete portion moves at most $3l$. At least $J/8$ full crossings are required for large $J$ because the displacement exceeds $2bn/3$. Their cost exceeds $A n^\theta$ for large $n$ on choosing $J$ sufficiently large, since $(J/8)a l^\theta/n^\theta$ tends to $a b^\theta J^{1-\theta}/8$. This proves (4).
