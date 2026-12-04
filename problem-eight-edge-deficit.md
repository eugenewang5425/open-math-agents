# Finite-size deficit in the quadratic eight-edge Brown–Erdős–Sós problem

Let $f(n)$ be the largest number of triples in a simple 3-uniform hypergraph on $n$ vertices for which every eight distinct edges span more than ten vertices. Define $D(n)=\frac38\binom n2-f(n)$.

**Is $D(n)=\Theta(n^{3/2})$?** More concretely, does a constant $C>0$ exist such that for every sufficiently large $n$ there is an admissible hypergraph with at least $\frac38\binom n2-Cn^{3/2}$ edges?

Pikhurko and Sun obtained the asymptotic lower bound at coefficient $3/16$. The [eight-edge manuscript](UPPER_BOUND.md) gives a matching asymptotic upper bound. In a separate local argument, the signed-weight check forces a near-extremal reduced hypergraph to consist predominantly of the three-edge seed $\{vab,ayz,byz\}$. Each seed covers eight vertex pairs. Counting uncovered pairs and the links at seed centers gives $D(n)\ge c n^{3/2}$ for some $c>0$, after transfer from the reduced hypergraph. A construction attaining that order is open in this work.

[Source of the limiting-density problem](https://arxiv.org/html/2506.01739v2) · [Local deficit argument](eight-edge-deficit-proof.md) · [Integer stability checker](bes-a6-research-kit.zip)
