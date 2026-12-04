# A finite \(n^{3/2}\) deficit at eight edges

For all sufficiently large \(n\), every simple \(3\)-graph avoiding eight distinct edges on at most ten vertices has
\[
|E|\le \frac38\binom n2-c n^{3/2}
\]
for an absolute \(c>0\). The previously checked [eight-edge stability certificate and checker](bes-a6-research-kit.zip) gives \(B\le44\Delta\) in a reduced host, where \(B\) counts edges outside the three-edge seed groups and \(\Delta=3\binom n2/8-|E|\).

Apply the seed-packing argument for \(k=3a+2\) with \(a=2\). Two seeds meeting in a pair use at most eight vertices and cannot have two distinct external shadow owners on pairs already in their union. An outdegree-one seed charges its other missing pair, a hole. At most four such seeds can charge one hole, since a single target can receive at most four of their arrows, and two distinct targets would already give the forbidden eight edges with any two of their senders. A seed of outdegree two can have no incoming arrow and both of its targets have outdegree at most one. More directly, a directed path of one step cannot end at an outdegree-two seed, whose two targets would lie outside the path. Each target can have at most one outdegree-two predecessor at each of its eight shadow pairs. Accordingly, the total number of seeds is at most nine times the number of seeds of outdegree at most one.

For each vertex \(v\) with \(d_v\) hole neighbors, let \(t_v\) count the centered seeds with both missing pairs among those holes. Simplicity of the link graph gives \(2t_v\le d_v^2\), and disjointness of the shadow gives \(2t_v\le n-1\). Therefore \(2t_v\le d_v\sqrt{n-1}\). If \(H\) counts holes and \(g\) counts all retained seeds, summing over centers and using the arrow bounds gives \(g\le9(\sqrt{n-1}+4)H\).

Stability gives \(3g\ge3\binom n2/8-45\Delta\), so \(H\le120\Delta\). Thus the explicit reduced bound is
\[
\Delta\ge\frac{\binom n2}{120(72\sqrt{n-1}+289)}.
\]
The eight-edge induced reduction loses less than the twenty-edge bound used in [the induced reduction, Lemma 2.3](https://arxiv.org/pdf/2210.01105), so the claimed order holds without the reduced assumption.

