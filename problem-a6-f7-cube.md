# Exact arithmetic six-point avoidance in the three-dimensional space over $\mathbb F_7$

Let $R$ be the maximum of $|A|$ over subsets $A\subseteq\mathbb F_7^3$ with this property. For all $c,u,v\in\mathbb F_7^3$, if each of the six slots $c+u,c-u,c+v,c-v,c+(u+v),c-(u+v)$ belongs to $A$, then $u=v=0$. The six slots may repeat.

**Determine $R$.** A quadratic graph gives $R\geq49$. The current case classification excludes 53 points, giving $R\leq52$. The four possibilities are therefore $49,50,51,52$.

The arithmetic pattern is related to the integer $A_6$ question of Füredi and Ruszinkó. This question asks for the exact finite-field maximum with the displayed repetition convention. The proof record explains how the classified cases were checked, including Lean verification of the relevant LRAT certificates for the 53-point exclusion. A construction or exclusion of 52 points would give the next improvement.

[Original integer question motivating the pattern](https://arxiv.org/pdf/1103.1691#page=12) · [Proof record and certificate details](bes-a6-research-kit.zip "A6_SEVEN_SPACE.md in the research kit") · [Lean paraboloid construction](bes-a6-research-kit.zip "A6Paraboloid.lean in the research kit")
