# Compressing a geodesic at a suitable scale

Use maximum norm $|\cdot|$ for geometric distances unless the subscript $1$ appears. Put $\theta=\alpha-2d\in(0,1)$, $Q(z,r)=\{v\in\mathbb Z^d:|v-z|\le r\}$, and $\lambda_e=|u-v|_1^{-\alpha}$ for $e=\{u,v\}$. Fix lattice endpoints $x,y$ with $|x-y|\le C_0 n$, and write $T=T(x,y)$ for their unscaled passage time. All constants may depend on $C_0,d,\alpha$. The [scale estimates](scales.md) give $\mathbb E T\le C n^\theta$ and a geodesic almost surely. We use a simple geodesic in its path order.

## 1. An inequality from adding edges

For an unordered edge $e$ and $h\ge0$, let $T^{e,h}$ be the passage time with one additional copy of $e$ at cost $h$. On the original configuration put
$$
 b_e=\lambda_e\int_0^T (T-T^{e,h})\,dh.
$$
Then
$$
 \mathbb E\sum_e b_e\le\mathbb E T. \tag{5}
$$
In fact, add independent exponential copies of **all** edges with rates $z\lambda_e$, $z>0$. The new passage time has law $T/(1+z)$ by taking minima. Conditional on the original environment, for any finite list of distinct edges the expected decrease is at least
$$
 e^{-zT\sum_{e\ {\rm listed}}\lambda_e}
 \,z\sum_{e\ {\rm listed}} b_e.
$$
For each listed edge in turn allow its new time $h\le T$ and require all other listed copies to cost above $T$. The events are disjoint, the other unlisted edges can only help, and the density for the new time on the indicated interval is at least $z\lambda_e e^{-zT\lambda_e}$. Take expectations, divide by $z$ and let $z\downarrow0$, then increase the finite lists. This proves (5) with no differentiability assumption.

## 2. Last exits

For an integer radius $r$, start with anchor $u_0=x$. If $y$ is within distance $r$ of the current anchor $u_i$, stop. Otherwise let $w_i$ be the **last** vertex of the geodesic in $Q(u_i,r)$ and take the next vertex as $u_{i+1}$. This gives $m=m_r$ transitions and $|u_m-y|\le r$. All anchors have mutual distances greater than $r$ because of the last-exit rule. The transitions from $u_i$ through $w_i$ to $u_{i+1}$ are edge-disjoint portions of the geodesic. Write $t_i$ for their costs.

We will prove the following statement for every $0<\eta<1$.

**Compression lemma.** There exist constants $0<\delta<\Delta<1$ with $\Delta^\theta\le\eta$, and a fixed finite collection of radii depending on $n$, all in $[\delta n,\Delta n]$, such that for all large $n$
$$
 \Pr\left\{\text{some such }r\text{ has }m_r r^\theta\le\eta n^\theta\right\}
 \ge 1-\eta. \tag{6}
$$
The choices work for every fixed pair as above with the same constants. We do not require one event to work simultaneously over all pairs.

The next steps show why a path with many anchors typically incurs a large sum in (5) from edges of length comparable to $r$. We give the counting details because the path and its anchors depend on the whole random environment.

## 3. Events for a proposed sequence of centers

Take $r$ sufficiently large. Round each $u_i$ to a nearest center $z_i$ of the grid $l\mathbb Z^d$, $l=\lfloor r/20\rfloor$, using deterministic ties. Then $|z_i-u_i|\le r/20$. The centers have mutual distances greater than $9r/10$ and $z_0$ is fixed. For a candidate ordered sequence of $m+1$ such centers call a transition far if $|z_{i+1}-z_i|>Kr$, for a large constant $K>10$.

**Far jumps.** Suppose $T\le B n^\theta$ and $m\ge\eta(n/r)^\theta$, where $B$ is fixed. Every far transition requires its own distinct edge from $Q(z_i,2r)$ to $Q(z_{i+1},r/10)$, namely $\{w_i,u_{i+1}\}$. The sum of the costs of these distinct edges is at most $(B/\eta)m r^\theta$. For fixed centers the probability of existence of such edges is at most
$$
 e^{(B/\eta)m}\prod_{i\ {\rm far}}
 C\left(\frac{|z_{i+1}-z_i|}{r}\right)^{-\alpha}.
 \tag{7}
$$
Indeed, use the exponential Markov bound with the negative of the sum divided by $r^\theta$. The Laplace transform for each edge is at most $r^\theta\lambda_e$. Sum over distinct choices, then drop distinctness in the resulting product of nonnegative weights. There are at most $C r^{2d}$ choices per transition, and $2d+\theta=\alpha$ cancels the scale. Call the indicated edge-existence event $F$.

**Fast crossings.** A transition with $t_i\le a r^\theta$ implies a crossing from $Q(z_i,r/6)$ to outside $Q(z_i,r/3)$ at cost at most $a r^\theta$, since $|u_{i+1}-u_i|>r$. Stop such a crossing at first exit. It is determined by edges having an endpoint in $Q(z_i,r/3)$. These outer boxes are disjoint. The probability of each crossing is at most $C a$ by [the crossing estimate (3)](scales.md) for small $a>0$. For any $j$ specified starting centers the probability of all the crossings is at most $(C a)^{j/2}$. Indeed each independent edge can enter at most two of these tests, one per endpoint. The integral of the product of their indicators is bounded by the product of the $L^2$ norms. Integrate one edge variable at a time, applying Cauchy–Schwarz to the at most two factors containing it and replacing each by its root mean square in that variable. First truncate allowable edges to a finite box, then pass to the increasing limit of crossing events.

**Local connections.** Fix $a$ and any $\rho>0$. Choose $0<\sigma<1/20$ sufficiently small. A center $z$ is called good if each $u\in Q(z,r/20)$ can reach every point of $Q(u,\sigma r)$ at cost at most $a r^\theta/4$ using edges internal to $Q(z,r/3)$. For all sufficiently large $r$ the probability of failure is below $\rho$. Indeed cover the possible $u$ by $O(\sigma^{-d})$ boxes of side $\lceil\sigma r\rceil$. Enlarge each box to cover all corresponding $Q(u,\sigma r)$, with side at most $C\sigma r$ still inside $Q(z,r/3)$. By [the diameter estimate (1)](scales.md) with $p\theta>d$, the union bound gives failure probability at most $C a^{-p}\sigma^{p\theta-d}$. Failures at prescribed distinct centers of our sequence are independent by disjointness of the outer boxes.

## 4. Counting the centers

There are constants $K,a,\sigma$ such that, except on an event of probability at most
$$
 C\exp[-c\eta(n/r)^\theta],
 \tag{8}
$$
the conditions $T\le Bn^\theta$ and $m_r\ge\eta(n/r)^\theta$ imply that at least $m_r/16$ transitions are **usable**, meaning they are not far, cost more than $a r^\theta$ and have two good centers.

Here is the sum. For each fixed center sequence we may intersect $F$ with any other required event $G$ at cost bounded above by
$$
 \Pr(F)^{3/4}\Pr(G)^{1/4}.
$$
No independence of these two events is assumed. Raise (7) to the indicated power. Each non-far step has at most $C K^d$ choices. For a far step the sum over possible next centers of its powered factor is at most
$$
 C K^{d-3\alpha/4}
$$
by the grid spacing, since $3\alpha/4>d$. In summing these weights we can drop the separation constraint after using all estimates valid for separated centers. This procedure is uniform in the current center.

For $f$ far steps the bound after summing centers, ignoring $G$, is at most
$$
 e^{C_B m} K^{dm-3\alpha f/4},
$$
including choices of which steps are far, where $C_B$ can depend also on $\eta$. For $f\ge 3m/4$ this is exponentially small in $m$ on taking $K$ large since $9\alpha/16>d$. The sum over all $f$ costs at most a factor $m+1$.

With $K$ now fixed, the sum of $\Pr(F)^{3/4}$ over center sequences is at most $e^{C_{B,K} m}$. For $G$ take the event that at least $m/16$ starting centers have fast crossings, or that at least $m/16$ centers among all $m+1$ fail the local connection test. The union bound over subsets and §3 give
$$
 \Pr(G)\le 2^{m+1}\left((C a)^{m/32}+\rho^{m/16}\right).
$$
Choose $a,\rho$ sufficiently small, then $\sigma$ as in §3. Even the fourth root of this probability now absorbs the exponential count with an exponentially decreasing remainder. Outside these events more than $m/4$ transitions are not far. Fewer than $m/16$ can be fast, and fewer than $2m/16$ can be incident to failed centers. This yields the usable count. Summing over integers $m\ge\eta(n/r)^\theta$ proves (8).

## 5. Charging usable transitions and selecting the scale

For a usable transition take all edges between $Q(u_i,\sigma r)$ and $Q(u_{i+1},\sigma r)$. These edges have maximum-norm lengths in
$$
 I_r=[r/2,(K+2)r]
$$
and total rate at least $c r^{-\theta}$. A new copy of any of them at cost at most $a r^\theta/4$ permits replacing the whole transition at cost at most $3a r^\theta/4$ by goodness at both ends. The passage time decreases by at least $a r^\theta/4$. The new walk is allowed to repeat vertices since loops can be discarded. Thus the sum of $b_e$ over this family is at least $c' r^\theta$. These edge families are disjoint for distinct transitions, since the anchor boxes are disjoint and no unordered pair of anchors occurs twice.

Consequently under the implications of §4, when $T\le Bn^\theta$ and $m_r\ge\eta(n/r)^\theta$,
$$
 \sum_{e:\,|e|\in I_r} b_e \ge c_* m_r r^\theta\ge c_* \eta n^\theta ,
 \tag{9}
$$
where $|e|$ denotes maximum-norm length and $c_*>0$ is fixed once $B,\eta$ and the auxiliary choices are fixed.

Choose $B$ so the probability of $T> Bn^\theta$ is below $\eta/3$. With the choices in §§3–4 made, take $J$ sufficiently large that $C/(c_*\eta J)<\eta/3$, using $\mathbb E T\le C n^\theta$. Take radii
$$
 r_j=\lfloor\Delta n\, D^{-j}\rfloor,\quad 0\le j<J,\qquad D>4(K+2).
$$
The bands $I_{r_j}$ are disjoint for all large $n$. Choose $\Delta$ sufficiently small with $\Delta^\theta\le\eta$ so the sum of (8) over these $J$ radii is below $\eta/3$. Then choose $\delta=\Delta D^{1-J}/2$. All radii are large enough for the preceding estimates for sufficiently large $n$.

If every radius fails the desired count, outside the two exceptional events just bounded the sum in (5) is at least $c_* \eta J n^\theta$ by (9). Its probability is below $\eta/3$ by (5) and Markov's inequality. This proves (6).
