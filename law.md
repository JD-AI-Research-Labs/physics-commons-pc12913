# Nondegeneracy and the law in one direction

Fix $x\ne0$, set $y_n=\lfloor n x\rfloor$ and let $Z_n=n^{-\theta} T(0,y_n)$. By [the coupling](coupling.md), these variables converge in law to $Z=D(0,x)$, finite and strictly positive almost surely. We prove that the law of $Z$ is equivalent to Lebesgue measure on $(0,\infty)$. We use the [scale estimates](scales.md) and [compression lemma](anchors.md).

## 1. Absolute continuity

For each small $\eta>0$, with probability at least $1-\eta$ the geodesic contains a jump of length at least $\delta n$ for some $\delta>0$ depending on $\eta,x$. Indeed on the event in (6) take the indicated radius $r$. If each last-exit jump had length below $r$, the displacement would be at most
$$
 2m_r r+r
 \le (2\eta\Delta^{1-\theta}+\Delta)n
$$
using the final anchor and $r\le\Delta n$. This contradicts $|y_n|/n\to |x|>0$ for small enough $\eta$, since $\Delta^\theta\le\eta$. The conclusion holds for all large $n$.

Also with probability at least $1-\eta$ the geodesic lies within $Q(0,R n)$ for some fixed large $R$. By (1) its total time is at most $B n^\theta$ except with probability $\eta/2$ for a large fixed $B$. Exiting the box by that time requires a crossing of radii $Rn/2,Rn$ at such a cost, with probability at most $C B R^{-\theta}$ by (3).

Fix one edge $e$ in the large box of length at least $\delta n$. The cheapest simple path using it costs its exponential time plus the infimum of all the remaining costs over those paths. The latter is independent of that edge time. Thus the probability that a geodesic uses $e$ and $Z_n$ belongs to a Borel set $G$ is at most $n^\theta\lambda_e\,\mathrm{Leb}(G)$, using the bound on the density. There are $O_R(n^{2d})$ candidate edges, each of rate at most $(\delta n)^{-\alpha}$. Hence
$$
 \Pr(Z_n\in G)\le 2\eta+C_{R,\delta}\mathrm{Leb}(G).
$$
For open $G$ the upper bound passes to the limit by the open-set inequality for weak convergence. Cover any Lebesgue null set by open sets of arbitrarily small measure and then send $\eta$ to zero. This proves absolute continuity.

## 2. A positive lower bound on each compact interval

Fix $0<a<b<\infty$. We prove that for some $c_{a,b,x}>0$ and all large $n$
$$
 \Pr(Z_n\in G)\ge c_{a,b,x}\mathrm{Leb}(G),\qquad G\subset[a,b]\ \text{Borel}.
 \tag{14}
$$

Choose $0<s<|x|/4$, take $A=Q(0,s n/3)$ and $B=Q(y_n,s n/3)$. Separate three independent groups of edges.

* For edges internal to $A$ or internal to $B$ require both internal diameters to be at most $a n^\theta/4$. For sufficiently small fixed $s$ this has probability at least $1/2$ by (1).
* Set aside all edges directly joining $A$ and $B$. Their total rate $\Lambda_n$ satisfies $c\le n^\theta\Lambda_n\le C$ by counting pairs and using their order-$n$ distances.
* In the remaining edges require the infimum of passage times between $A$ and $B$ to be greater than $b n^\theta$. Its probability is bounded below by a positive constant by (4), since even in the full graph there is such a probability of no exit from $Q(0,s n)$ starting from all of $A$ by this time.

On the first and third events every path from $0$ to $y_n$ avoiding direct $A$–$B$ edges costs more than $b n^\theta$. Indeed stop it at its first visit to $B$ and trim up to its last previous visit to $A$. The intervening path uses only the third group.

Fix one edge $e$ of the second group. Conditional on the first and third groups let $L_e$ be the least remaining cost of a simple path using $e$ and no other edge of the second group, omitting the cost of $e$. We have $0\le L_e\le a n^\theta/2$ by the internal connections. Require all other second-group edges to cost above $b n^\theta$ and the cost of $e$ to belong to $n^\theta G-L_e\subset(0,b n^\theta]$. Then $Z_n\in G$, and the events for distinct choices of $e$ are disjoint. The sum of their conditional probabilities is at least
$$
 e^{-b n^\theta\Lambda_n}\, n^\theta\Lambda_n\,\mathrm{Leb}(G).
$$
Multiplying by the probability of the two independent requirements proves (14).

For compact $G\subset[a,b]$ the lower bound passes to the limit by the closed-set inequality. Inner regularity of Lebesgue measure then gives the same bound on Borel subsets of the interval. This proves the claimed equivalence and in particular rules out deterministic limits.

## 3. Total variation convergence

In fact $Z_n\to Z$ in total variation of the laws. Label a geodesic satisfying both restrictions of §1 (contained in the box and using a long edge) by its **first** long edge. Restrict the law to these labeled outcomes, losing mass at most $2\eta$. Conditional on all other edge times, the best simple path through a specific $e$ is fixed independently of its time, since each such path pays this time exactly once. The minimum over remaining costs exists by the finite-path argument of [the scale estimates](scales.md), for example after fixing that one edge time to one. Indeed paths through it with bounded remaining cost use a prefix and suffix of bounded cost starting from the fixed endpoints. Ties among distinct remaining sums have probability zero. The test that this best path stays in the box and has first long edge $e$ thus uses only the other times.

This path wins precisely when the time on $e$ is below the best cost avoiding $e$ minus the remaining cost, up to null ties. Consequently the conditional subprobability density of $Z_n$ with this label is either zero or a shifted exponential density cut off at its upper end. Its variation as a function on the real line is at most $2n^\theta\lambda_e$. Summing over the same candidate edges as in §1 and averaging gives a subdensity of variation at most $C_{R,\delta}$.

Convolve with a nonnegative smooth probability kernel supported in $[-h,h]$. The change of that subdensity in $L^1$ is at most $h C_{R,\delta}$, by the translation bound for functions of bounded variation (integrate the variation over intervals of length $h$). The discarded mass contributes at most $4\eta$ in total variation norm. At fixed $h$ the convolved laws converge in $L^1$ by weak convergence, since their densities converge pointwise and all integrate to one. The convolved limit approaches the limit in $L^1$ as $h\downarrow0$ by absolute continuity. Sending $n\to\infty$, then $h\downarrow0$, then $\eta\downarrow0$ proves the assertion.
