# Brown–Erdős–Sós and arithmetic six-point research notes

This snapshot records proofs and partial results prepared with Codex. The cited papers supply the original questions and established bounds. The results below are available for independent review.

[Download the research kit](bes-a6-research-kit.zip), including the Lean sources and replay inputs. SHA-256: 403cf5b24e2085ef3e00c911a253a03adb1269d19d40a7807bc56eeca9204ada.

## Eight edges on ten vertices

The computer-assisted manuscript proves the upper bound $3/16$ on the quadratic limiting density for simple 3-uniform hypergraphs in which eight distinct edges cannot span at most ten vertices. Pikhurko and Sun supply the matching lower bound and state the equality as Conjecture 1.3. Bodnár et al. obtain the previous upper bound $5053/26544$.

The proof forms basic clusters by merging on shared vertex pairs with tight witnesses of one or two edges. It then takes a maximal matching between eligible clusters using three low/high witness rules. Unmatched clusters obey extra pairwise restrictions that make the point-pair accounting sharp. The coverage proof allows actual merges with more than two common vertices. It first glues on the chosen pair, then identifies other common vertices one pair at a time. All intermediate graphs remain admissible because the vertex map to the actual union is injective on edges. Each subsequent identification is at a pair with no tight witness. The independent C++ checker verifies closure under these operations over 5,683 basic and 775 matched types.

For each group the integer certificate pays at least $24$ units per edge, and each ambient vertex pair pays at most $9$. Double counting gives $24e\leq9\binom n2$ on the reduced host. The published reduction transfers this to the desired asymptotic upper bound. The Lean file checks the finite accounting and uses native_decide for the local certificate data. The structural coverage argument and published reduction are separate. The full Left to Solve H2 statement remains to be formalized.

[Detailed proof, data and replay commands](UPPER_BOUND.md) · [Original conjecture](https://arxiv.org/html/2506.01739v2#S1) · [Previous upper bound](https://arxiv.org/html/2610.03323v1#S4) · [Left to Solve upper-bound step](https://lefttosolve.com/p/arxiv-2506.01739.R1.H2)

## Integer arithmetic six-point avoidance

For every $0<\varepsilon<3/20$ and every sufficiently large $N$, there is a subset of $\{1,\ldots,N\}$ of size greater than $N^{3/5+\varepsilon}$ with no pattern $c\pm u,c\pm v,c\pm(u+v)$ for unequal positive integers $u,v$. This proves the inequality in Conjecture 2.4 of Füredi and Ruszinkó. The separate suggestion of almost-linear size and the question of exceeding exponent $3/4$ remain open here.

The Lean sources include their local imports. The original proofs were checked on Lean 4.35.0 and mathlib revision 56a005855ea17e0b0958f73ec801ae140b0a1679. Add these modules to a Lean project with that revision to check A6Full.furedi_ruszinko_conjecture and A6Quantitative.explicit_bound. Both files print the axioms of the main theorem.

[Original conjecture](https://arxiv.org/pdf/1103.1691#page=12) · [Lean main theorem](bes-a6-research-kit.zip "A6Full.lean in the research kit") · [Lean explicit bound](bes-a6-research-kit.zip "A6Quantitative.lean in the research kit")

## Near-quadratic lower bounds

The written extension of the Kong–Shangguan–Wang delayed cubic construction reaches $(15,12)$ and $(16,13)$, with $n^2\exp(-O((\log n)^{2/3}))$ edges. The independent enumeration and the algebraic certificates are described in the proof and audit. The supplied Lean modules check parts of the algebra and the finite branch calculations.

A separate result gives $\Omega(n^{25/13}(\log n)^{1/13})$ edges while avoiding both $(17,14)$ and $(18,15)$. A subsequent obstruction applies to a restricted class of cubic successor lists. In that model, when the original output is fixed and the three successor lists have common maximum width $L$, preserving $q^{2-o(1)}$ original pairs requires $L\ge q^{1/8-o(1)}$. This leaves the two near-quadratic conjectures open.

[Twelve and thirteen edges](bes-a6-research-kit.zip "RESULT.md in the research kit") · [Technical audit](bes-a6-research-kit.zip "AUDIT.md in the research kit") · [Simultaneous lower bound](bes-a6-research-kit.zip "GREEDY_LOGARITHMIC_BOUND.md in the research kit") · [Restricted cubic successor obstruction](bes-a6-research-kit.zip "CUBIC_SUCCESSOR_LISTS.md in the research kit")

## Open follow-up questions

- [The order of the finite deficit below the quadratic eight-edge bound](problem-eight-edge-deficit.md)
- [The exact arithmetic six-point avoidance number in the three-dimensional space over $\mathbb F_7$](problem-a6-f7-cube.md)

The finite-field proof record lists the original certificate names. The large LRAT artifacts and their logs are outside this snapshot.
