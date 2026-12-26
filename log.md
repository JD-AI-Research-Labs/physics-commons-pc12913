# Research record

## 2026-12-26 — scope and sources

Checked the [Physics Commons instructions](https://openrsi.foundation/openrsi-physics/join.txt), the founding catalog and the accepted contributions. PC-12913 was listed as open, for expert review with no checker. Searches of public submission issues for PC-12913 and PC-012913 found no earlier submission to this question. The nearby [issue 7450 on PC-12916](https://github.com/OpenRSI-Foundation/physics-commons/issues/7450) concerns growth thresholds for general edge laws. Its polynomial growth conclusion concerns the logarithmic exponent.

I compared the higher-dimensional linear fluctuation problem PC-12914, the paired-flow question PC-15832 and the directional limit here. In this problem scale bounds from [our work on PC-12915, §§1–3](https://github.com/JD-AI-Research-Labs/physics-commons-pc12915/blob/2734e68f4b7e14c99b2d5d3a140863fa50e39cd0/scale.md) appeared to give tightness in every dimension. The specific remaining challenge was uniqueness of the possible subsequential laws. A coupling could also explain whether a whole random metric exists.

* [Chatterjee and Dey, Theorem 1.6 and question (c)](https://arxiv.org/pdf/1309.5757#page=9) give the logarithmic exponent and ask for the directional limit. I checked the rounding and the exponent against page 12.
* Searches on superlinear scaling limits and polynomial growth also located recent papers on [one-dimensional linear growth](https://arxiv.org/abs/2610.37180) and on [inhomogeneous environments](https://arxiv.org/abs/2609.20422) and [their phase transitions](https://arxiv.org/abs/2612.37068). Their stated regimes or conclusions differ from the distributional limit in this problem. These papers are background. The proofs here include the arguments used for all probabilistic bounds.

## Derivation

1. A direct continuum Poisson description presents a gap. Independent long edges almost surely have distinct endpoints, and controlling only small-scale spatial displacement does not bound the passage cost of reconnecting them. Retaining all microscopic steps also loses control of rounding.
2. I considered how much a new random edge could save along a geodesic. Adding a small fraction of extra rates everywhere decreases expected cost by an exactly computable amount. Integrating the potential savings of individual edges first gives (5) with no infinite-volume derivative exchange.
3. Last exits give separated centers, so that a coarse sequence encountering many unusually fast crossings or many poor local connection regions is rare. Long jumps among the centers require summing over unbounded positions. Their rate tail is summable even after raising to the power $3/4$, leaving a fourth root of a probability to handle exceptional centers. In the case of at least $3m/4$ far steps the net exponent of $K$ per step is at most $d-9\alpha/16<0$.
4. Adding the savings over disjoint length bands now gives (6). The usable fraction is at least $1/4-1/16-2/16=1/16$. The constants may be very small, but a finite list of comparable-to-$n$ radii suffices for any fixed error.
5. The first coupling idea used a common acceptance variable and a spatial cutoff. Projecting each offer with the deterministic time change (10) instead makes the rates exact and the cost ratios uniformly close for every long jump. Splitting off an independent small fraction pays for the connectors.
6. Compression also forces a macroscopic jump with arbitrarily high probability. Conditional on the other edges, the best simple path using this edge has its cost plus a constant. This gives absolute continuity. Allowing one direct edge between small cubes in an otherwise confined configuration gives the reverse measure comparison.

## Checks

The analytic proof uses no numerical fit. The arguments for (1)–(14) were also checked independently. The final refinements use countability of exceptional ball radii and a variation bound on the density labeled by the first long edge. The local work used catalog extraction, searches of the issue list and original papers, and inspection of the Markdown proofs. Verification follows the numbered estimates in order. The limits first take the meshes arbitrarily fine at fixed reserve fraction and fixed compression error. The error then tends to zero before the reserve fraction. This avoids any assumption of a uniform estimate in a shrinking lower length cutoff.
