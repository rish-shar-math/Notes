10-25-25 15:52
Tags: #Note 
#AlsoSee : [[Hodge Star Operator]], [[Counting Operator]]

---
```ad-note
title: Definition
Let $(V,\left<  \right>)$ be a euclidean vector space and let $I$ be a compatible almost complex structure and $\omega$ be the associated fundamental form. Then the __Lefschetz operator__ $L : \bigwedge\nolimits ^{*} V_{\mathbb{C}}^{*} \to \bigwedge\nolimits ^{*}V_{\mathbb{C}}^{*}$ is given by $$
\alpha \mapsto \omega \wedge \alpha
$$ 
```

```ad-tldr
title: Properties
1. $L$ is the $\mathbb{C}-$linear extension of the real operator $\bigwedge\nolimits ^*V \to \bigwedge\nolimits ^{*}V$, $\alpha \mapsto \omega \wedge \alpha$.
2. $L$ is of bidegree $(1,1)$, i.e. $$L(\bigwedge\nolimits ^{p,q}V^{*}) \subset \bigwedge\nolimits ^{p+1,q+1}V^{*}$$
3. $L$ induces bijections $$ L ^{n-k} : \bigwedge\nolimits ^{k}V ^{*} \xrightarrow{\simeq} \bigwedge\nolimits ^{2n-k}V ^{*} $$	
	for all $k \le n$ where $\mathrm{dim}_{\mathbb{R}}V = 2n$.
 
```

---
## Dual Lefschetz Operator

The __dual Lefschetz Operator__ $\Lambda$ is the operator $\Lambda : \bigwedge\nolimits ^{*}V ^{*} \to \bigwedge\nolimits ^{*}V^{*}$ that is adjoint to $L$ with respect to $\left<  ,\right>$, i.e., $\Lambda\alpha$ is uniquely determined by the condition $$
\left< \Lambda\alpha,\beta \right> = \left< \alpha,L\beta \right> \quad \text{for all } \quad \beta \in \bigwedge\nolimits ^{*}V ^{*}
$$
The $\mathbb{C}$-linear extension $\bigwedge\nolimits ^{*} V_{\mathbb{C}}^{*} \to \bigwedge\nolimits ^{*}V_{\mathbb{C}}^{*}$ of $\Lambda$ is also denoted $\Lambda$.

```ad-note
title: Lemma
The dual Lefschetz operator $\Lambda$ is of degree -2, i.e., $\Lambda(\bigwedge\nolimits ^{k}V ^{*}) \subset \bigwedge\nolimits ^{k-2}V ^{*}$. Moreover, one has $\Lambda = *^{-1}\circ L \circ *$.
```

```ad-hint
title:Proof
For the first assertion, note that the decomposition $\bigwedge\nolimits ^{*}V^{*}=\bigoplus \bigwedge\nolimits ^{k}V^{*}$ is orthogonal. Now since $L$ is of degree 2, and $\Lambda$ is adjoint to it, it must be of degree -2.

Now by definition of the Hodge star, one has 
$\left< \alpha,L\beta \right> \cdot \mathrm{vol} = \left< L\beta, \alpha \right>\cdot \mathrm{vol} = L\beta \wedge*\alpha = \omega \wedge \beta \wedge *\alpha = \beta \wedge(\omega \wedge*\alpha) = \left< \beta,*^{-1}L*\alpha \right> \cdot \mathrm{vol} = \left< \Lambda \alpha, \beta \right>\cdot \mathrm{vol}$
```

---

## Extension to $\bigwedge\nolimits ^{*}V_{\mathbb{C}}^{*}$
Since the Hodge star operator can be extended to the complexified exterior algebra, we get an extension of the Lefschetz operator $L$ and its dual $\Lambda$ as well. 

$L$ can be extended naturally, since it is defined as wedging with a 2 form. 
$\Lambda$ can be extended since it is still adjoint to $L$ with respect to $\left< , \right>_{\mathbb{C}}$ and also $\Lambda = * ^{-1}L*$ on $\bigwedge\nolimits ^{*}V_{\mathbb{C}}^{*}$.

```ad-note
title: Proposition
1. The decomposition $$\bigwedge\nolimits ^{k}V_{\mathbb{C}}^{*} = \bigoplus \bigwedge\nolimits ^{p,q}V^{*}$$
	is orthogonal with respect to $\left< , \right>_{\mathbb{C}}$. 
2. The Hodge $*$-operator maps $\bigwedge\nolimits ^{p,q}V^{*}$ to $\bigwedge\nolimits ^{n-q,n-p}V ^{*}$, where $n = \mathrm{dim}_{\mathbb{C}}(V,I)$.
3. The dual Lefschetz is of bidegree $(-1,-1)$.
```
```ad-hint
title:Proof
1. We know that $V_{\mathbb{C}} = V ^{1,0} \oplus V^{0,1}$ is an orthogonal decomposition. Let $e_{1},\dots,e_{n}$ be an orthonormal basis for $V^{1,0}$ and let $f_{1},f_{2},\dots,f_{n}$ be the same for $V ^{0,1}$. Then $\{ e^{i_{1}}\wedge e^{i_{2}}\wedge\dots\wedge e^{i_{p}}\wedge f^{j_{1}}\wedge\dots \wedge f^{j_{q}} \}$ forms an orthogonal basis for $\bigwedge\nolimits ^{k}V ^{*}$ where $\{i_{1} < i_{2} < \dots<i_{p}\} \subset [n]$ and $\{ j_{1}<j_{2}<\dots<j_{q} \}\subset[n]$ and $p+q=k$.
2. Note that $\alpha \wedge *\bar\beta = \left< \alpha,\beta \right>_{\mathbb{C}} \cdot \mathrm{vol}$ . So now if $\alpha,\beta \in \bigwedge\nolimits ^{p,q}V^{*}$, then $*\bar{\beta} \in \bigwedge\nolimits ^{n-p,n-q} V ^{*}$ so that the wedge product can be equal to the volume form. But then $*\beta \in \bigwedge\nolimits ^{n-q,n-p}V^{*}$. 
3. This is true because it is the adjoint of $L$, which is of bidegree $(1,1)$.   
```


---
# References:
[[Complex Structures on Real vector spaces]]
[[Fundamental Form]]
[[Hodge Star Operator]]
