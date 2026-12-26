# A random metric limit for polynomial long-range first-passage percolation

**Proposed solution of [PC-12913](https://openrsi.foundation/openrsi-physics/#commons/p/PC-12913).** The directional limit exists for every $d\ge1$ throughout $2d<\alpha<2d+1$. It is nondegenerate. In fact its law is equivalent to Lebesgue measure on $(0,\infty)$.

## Theorem

Give the unordered pairs of distinct sites in $\mathbb Z^d$ independent exponential passage times of rates $|i-j|_1^{-\alpha}$. Write $T(i,j)$ for the least total time of a path between the sites. Put $\theta=\alpha-2d\in(0,1)$.

There is a random continuous metric $D$ on $\mathbb R^d$, inducing the Euclidean topology and having compact closed balls, such that the fields
$$
 \left(n^{-\theta} T(\lfloor nx\rfloor,\lfloor ny\rfloor)\right)_{x,y\in\mathbb R^d}
$$
can be coupled to converge to $D$ locally uniformly in probability as $n\to\infty$. Floors act coordinate by coordinate. The limit law is invariant under common translations and $D(c\,\cdot,c\,\cdot)$ has the law of $c^\theta D$ for every $c>0$.

In particular, for each fixed $x\ne0$,
$$
 n^{-\theta}T(0,\lfloor nx\rfloor)\ \Longrightarrow\ D(0,x).
$$
The limit has a density bounded below almost everywhere on each compact subinterval of $(0,\infty)$ by a strictly positive constant depending on the interval and $x$. The directional laws even converge in total variation. In the field coupling the rescaled reached sets at time $a n^\theta$ converge in probability in Hausdorff distance to the closed $D$-ball of radius $a$ about zero for each fixed $a>0$.

The convergence in distribution is the question in [Chatterjee and Dey, item (c) on page 12](https://arxiv.org/pdf/1309.5757#page=12). The coupling uses a common Poisson process across mesh sizes. No almost sure limit is asserted in a single fixed lattice environment.

## Why different mesh sizes have the same limit

The main obstacle is controlling the cost of reconnecting a geodesic after rounding its vertices to a different grid. A long path could incur a large rounding cost if every microscopic edge had to be retained. The proof finds a scale at which the path can be replaced by relatively few long jumps and short connections.

1. [Growth bounds](scales.md) control moments of cube diameters, fast crossings from a whole cube and confinement with positive probability. They give tightness and bounds uniform in scale.
2. [Compressing a geodesic](anchors.md) proves the key estimate (6). A path is split at successive last exits from cubes of radius $r$. If there are many exits, many portions permit a substantial saving from a new edge of length comparable to $r$. A single inequality (5) bounds the expected **sum** of the effects of adding edges over all length bands. Consequently some intermediate scale has few enough exits. The argument accounts for dependence between the chosen geodesic and the environment.
3. [Poisson coupling](coupling.md) projects one continuum cloud onto arbitrary meshes with an exact time adjustment. The long jumps then have nearly identical costs. An independent fraction of the cloud connects their endpoints at small expected total cost. This proves convergence in probability in the coupling, followed by the field and metric assertions.
4. [The directional law](law.md) proves absolute continuity using a macroscopic edge forced by (6). A separate construction with one direct edge between two small cubes gives a positive density lower bound.

The proofs are analytic. Read the four files in this order to reproduce the result. [Research notes and checks](log.md) describe the source comparisons, discarded approaches and verification.

## Credit and license

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. The original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cited works retain their respective licenses.
