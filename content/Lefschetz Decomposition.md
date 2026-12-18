10-25-26 15:48
Tags: 
#Note #AlsoSee 

---
Let $V$ be a real vector space of dimension $2n$. Let $I$ be an almost complex structure on it, and let $\left< , \right>$ be a compatible inner product.

Denote by $H$ the [[Counting Operator]], and by $L$ the [[Lefschetz Operators|Lefschetz Operator]] and by $\Lambda$ its dual. 

An element $\alpha \in \bigwedge\nolimits ^{k}V ^{*}$ is called __primitive__ if $\Lambda\alpha = 0$.
The linear subspace of primitive elements $\alpha \in \bigwedge\nolimits^{k}V^{*}$ is denoted by $P^{k}$.
Accordingly, an element $\alpha \in \bigwedge\nolimits ^{k}V_{\mathbb{C}}^{*}$ is called primitive if $\Lambda\alpha=0$. The subspace of these primitive elements is just the complexification of $P^{k}$.

```ad-note
title: Lefschetz Decomposition
1. There exists a direct sum decomposition of the form $$\bigwedge\nolimits ^{k}V^{*} = \bigoplus_{i\ge 0} L^{i}(P^{k-2i})$$
This is the __Lefschetz decomposition__.
2. If $k > n$, then $P^{k} = 0$.
3. The map $L^{n-k} : P^{k} \to \bigwedge\nolimits ^{2n-k}V^{*}$ is injective for $k \leq n$.
4. The map $L ^{n-k} : \bigwedge\nolimits ^{k}V ^{*} \to \bigwedge\nolimits ^{2n-k}V ^{*}$ is bijective for $k \le n$.
5. If $k \le n$, then $P^{k} = \{  \alpha \in \bigwedge\nolimits ^{k}V ^{*} \mid L ^{n-k+1}\alpha = 0 \}$.
```

```ad-note
title:Proposition
For all $\alpha \in P^{k}$, one has $$*L^{j}\alpha =  (-1)^{\frac{k(k+1)}{2}} \frac{j!}{(n-k-j)!}\cdot L^{n-k-j}\mathbf{I}(\alpha)$$
```

Since $L,\Lambda,H$ are of pure type $(1,1),(-1,-1)$ and $(0,0)$, the Lefschetz decomposition is compatible with the bidegree decomposition. Thus $P^{k}_{\mathbb{C}} = \bigoplus_{p+q=k}P^{p,q}$ where $P^{p,q} = P^{k}_{\mathbb{C}}\cap\bigwedge\nolimits ^{p,q}V^{*}$.
One also has $P^{p,q} = \overline{P^{q,p}}$ since $L,\Lambda$ are real.


---
# References:
[[Counting Operator]]
[[Lefschetz Operators]]
[[Complex Structures on Real vector spaces]]
[[Almost Complex Structures compatible with an Inner Product]]

