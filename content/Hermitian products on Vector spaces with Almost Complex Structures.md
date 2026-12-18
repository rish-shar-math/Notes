10-25-25 15:30
Tags: 
#AlsoSee : [[Complex Structures on Real vector spaces]], [[Fundamental Form]]
#Note 

---
Let $(V,\left< , \right>)$ be a euclidean vector space with a compatible complex structure $I$. The form given by $$
(,) := \left< , \right> -i \cdot \omega
$$
is a positive hermitian form on $(V,I)$. Here $\omega$ is the [[Fundamental Form]].

This is easy to see, one just needs to check that $(x,x) = \left< x, x\right> > 0$ for $0 \neq x \in V$, $(v,w) = \overline{(w,v)}$ , and that $(Iv,w) = i(v,w)$. 

We also have the extension of the scalar product $\left< , \right>$ to a positive definite Hermitian form $\left< , \right>_{\mathbb{C}}$ on $V_{\mathbb{C}}$. This is defined by $$
\left< v \otimes \lambda, w \otimes \mu \right>_{\mathbb{C}} := \lambda  \bar{\mu} \cdot \left< v,w \right>
$$
for all $v,w \in V$ and $\lambda, \mu \in \mathbb{C}$.

```ad-note
title: Lemma
$V_{\mathbb{C}} = V^{1,0}\oplus V ^{0,1}$ is an orthogonal decomposition with respect to the hermitian product $\left< , \right>_{\mathbb{C}}$.
```

```ad-hint
title: Proof
Let $v - iIv \in V ^{1,0}$ and $w + iIw \in V ^{0,1}$ with $v,w \in V$. Then one can check $$\left< v-iIv,w+iIw \right> _{\mathbb{C}} = 0$$
```

```ad-note
title:Lemma
Under the canonical isomorphism $(V,I) \cong (V^{1,0},i)$, we have $$\frac{1}{2}(,) = \left<,\right>_\mathbb{C}\mid_{V^{1,0}}$$
```

```ad-hint
title:Proof
The natural isomorphism is given by $v \mapsto \frac{1}{2}(v - iI(v))$. Now, 
$$\left< v-iIv, v'-iIv' \right>_{\mathbb{C}}= \left< v,v' \right> +i\left< v,Iv' \right> -i\left< Iv,v' \right> +\left< Iv,Iv' \right> $$
$$=2\left< v,v' \right> +2i\left< v,Iv' \right>  = 2(v,v')$$
```


---
# References:
[[Fundamental Form]]
[[Complex Structures on Real vector spaces]]
[[Almost Complex Structures compatible with an Inner Product]]