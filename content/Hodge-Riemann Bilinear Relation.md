10-25-26 16:26
Tags: 
#Note 
#AlsoSee 

---
Let $V$ be a real vector space of dimension $2n$. Let $I$ be an almost complex structure on it, and let $\left< , \right>$ be a compatible inner product. Let $\omega$ be the associated [[Fundamental Form]].

```ad-abstract
title: Definition
The __Hodge-Riemann pairing__ is the bilinear form $$Q: \bigwedge\nolimits ^{k}V^{*}\times \bigwedge\nolimits ^{k}V^{*} \to \mathbb{R}$$
$$(\alpha,\beta)\mapsto (-1)^{k(k-1)/2} \alpha \wedge\beta \wedge \omega^{n-k}$$
where $\bigwedge\nolimits ^{2n}V^{*}$ is identified with $\mathbb{R}$ via the volume form $\mathrm{vol}$.
```

We will also denote $Q$ to be the $\mathbb{C}$-linear extension of the Hodge-Riemann pairing to $\bigwedge\nolimits ^{*}V_{\mathbb{C}}^{*}$.

```ad-note
title: Proposition
$$Q(\bigwedge\nolimits ^{p,q}V^{*}, \bigwedge\nolimits ^{p',q'}V^{*})= 0$$
for $(p,q) \neq (q',p')$ and $$i^{p-q}Q(\alpha,\bar{\alpha})= (n-(p+q))!\cdot \left< \alpha,\alpha \right> _{\mathbb{C}} > 0$$
for $0 \neq \alpha \in P^{p,q}$ with $p+q \le n$.
```




---
# References:
[[Fundamental Form]]
[[Complex Structures on Real vector spaces]]
[[Almost Complex Structures compatible with an Inner Product]]
