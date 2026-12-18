10-25-22 21:50
Tags: 
#Note 
#AlsoSee 

---
Let $V$ be a real vector space. An endomorphism $I : V \to V$ with $I ^{2} = -\mathrm{Id}$ is called an **almost complex structure** on $V$. 

It is easy to see that an almost complex structure induces the structure of a complex vector space on $V$. Then why is this called an almost complex structure? The terminology comes from the theory of manifolds, where an almost complex structure is defined on the tangent spaces at every point of the manifold in the same way as above. We require that this almost complex structure varies ˝smoothly˝. In certain nice cases, this almost complex structure actually gives rise to a complex structure on the manifold, making it into a complex manifold.

We denote by $V_{\mathbb{C}} := V \otimes_{\mathbb{R}} \mathbb{C}$

```ad-note
title: Definition
Let $I:V_{\mathbb{C}} \to V_{\mathbb{C}}$ be the $\mathbb{C}$-linear extension of $I$. Then the $\pm i$ eigenspaces of $I$ are denoted $V^{1,0}$ and $V^{0,1}$ respectively.
```

By basic linear algebra, we have the eigenspace decomposition:
$$
V_{\mathbb{C}} = V^{1,0}\oplus V^{0,1}
$$
because $T^{2}+1$ is the minimal polynomial of $I$, hence it is diagonalisable. 

Also note that $V^{1,0} \cong V^{0,1}$ as $\mathbb{R}$ vector spaces, and the isomorphism is given by complex conjugation. This can be seen by realising that $V$ has a basis of the form $$
e_{1},e_{2},\dots,e_{n}, Ie_{1},\dots,Ie_{n}
$$
and that $V^{1,0}$ has basis $$
e_{j}+iIe_{j}
$$
whereas $V^{0,1}$ has basis
$$
e_{j}-iIe_{j}
$$

---
## Complex structure induced on the dual $V^{*}$

The dual $V^*:= \mathrm{Hom}_{\mathbb{R}}(V,\mathbb{R})$ has a natural induced complex structure given by $I(f)(v):=f(I(v))$.

This induces a decomposition on $(V^{*})_{\mathbb{C}} = \mathrm{Hom}_{\mathbb{R}}(V,\mathbb{C}) = (V_{\mathbb{C}})^{*}$ given by:
$$
(V^{*})^{1,0} = \{ f \in \mathrm{Hom}_{\mathbb{R}}(V,\mathbb{C}) \mid f(I(v)) = if(v) \} = (V^{1,0})^{*}
$$
$$
(V^{*})^{0,1} = \{ f \in \mathrm{Hom}_{\mathbb{R}}(V,\mathbb{C}) \mid f(I(v)) = -if(v) \} = (V^{0,1})^{*}
$$

Also note that $(V^{*})^{1,0} = \mathrm{Hom}_{\mathbb{C}}((V,I),\mathbb{C})$.

--- 
## Playing the same game with exterior algebras

If $V$ is a real vector space of dimension $d$, then the natural decomposition of the exterior algebra is of the form $$
\bigwedge\nolimits^{*}V = \bigoplus_{k=0}^{d}\bigwedge\nolimits^{k}V
$$
Analogously, we also have that $$
\bigwedge \nolimits^{*}V_{\mathbb{C}} = \bigoplus_{k=0}^{d}\bigwedge\nolimits^{k}V_{\mathbb{C}}
$$
Moreover, $\bigwedge^{*}V_{\mathbb{C}} = \bigwedge^{*}V \otimes_{\mathbb{R}}\mathbb{C}$ and $\Lambda^{*}V$ is the real subspace of $\Lambda^{*}V_{\mathbb{C}}$ that is left invariant under complex conjugation. For $f \in \bigwedge\nolimits ^{k} V_{\mathbb{C}}$, $\bar{f}$ is defined as $$
\bar{f}(v_{1},\dots,v_{k}) := \overline{f(\bar{v_{1}},\dots,\bar{v_{k}})}
$$

```ad-note
title:Definition
$$\bigwedge\nolimits^{p,q}V := \bigwedge\nolimits^{p}V^{1,0}\otimes_{\mathbb{C}}\bigwedge\nolimits^{q}V^{0,1}$$
```
Here, the exterior products of $V^{1,0}$ and $V^{0,1}$ are taken as complex vector spaces. An element $\alpha \in \bigwedge\nolimits ^{p,q}$ is said to have **bidegree** $(p,q)$.

### Proposition:
```ad-note
title:
i. $\bigwedge\nolimits ^{p,q} V$ is in a canonical way a subspace of $\bigwedge\nolimits ^{p+q}V_{\mathbb{C}}$.
ii. $\bigwedge\nolimits ^{k}V_{\mathbb{C}} = \bigoplus_{p+q=k} \bigwedge\nolimits ^{p,q}V$
iii. Complex conjugation on $\bigwedge\nolimits ^{*}V_{\mathbb{C}}$ defines a $\mathbb{C}$-antilinear isomorphism $$\bigwedge\nolimits ^{p,q}V \cong \bigwedge\nolimits ^{q,p}V$$
iv. The exterior product is of bidegree $(0,0)$ i.e. $(\alpha,\beta) \mapsto \alpha \wedge \beta$ maps $\bigwedge\nolimits ^{p,q}V \times \bigwedge\nolimits ^{r,s} V$ to the subspace $\bigwedge\nolimits ^{p+r,q+s} V$.
```

Note that here, the tensor product works as a wedge product because, $\bigwedge\nolimits ^{p} V ^{1,0} \subset \bigwedge\nolimits ^{p} V_{\mathbb{C}}$ and the same for the other factor. Since we are tensoring inside the bigger space, it must be the tensor product on the bigger space. But that is just the wedge product by definition. 
This also shows part i, since both factors are subspaces of $\bigwedge\nolimits ^{*}V_{\mathbb{C}}$, we just need to look at their degrees and part i follows. 

Part ii follows from dimension considerations.

Part iii follows because complex conjugation is multiplicative, i.e. $\overline{w_{1}\wedge w_{2}} = \overline{w_{1}}\wedge \overline{w_{2}}$ and the fact that $\overline{V^{1,0}} = V^{0,1}$.

## Projections onto components

```ad-note
title: Definition
We have natural projections 
$$\Pi ^{k} : \bigwedge\nolimits ^{*} V_{\mathbb{C}} \to \bigwedge\nolimits ^{k} V_{\mathbb{C}} \quad \text{and} \quad \Pi^{p,q} : \bigwedge\nolimits ^{*}V_{\mathbb{C}} \to \bigwedge\nolimits ^{p,q} V$$
and also
$$\mathbf{I} : \bigwedge\nolimits ^{*}V_{\mathbb{C}} \to \bigwedge\nolimits ^{*} V_{\mathbb{C}}$$
is the linear operator that acts on $\bigwedge\nolimits ^{p,q}V$ with multiplication by $i^{p-q}$. This is the natural extension of $I$ to $\bigwedge\nolimits ^{*}V_{\mathbb{C}}$. In other words (symbols?):
$${\bf{I}} = \sum_{p,q}i^{p-q}\cdot\Pi^{p,q}$$
```

We can define the corresponding operators on the dual space $\bigwedge\nolimits ^{*}V_{\mathbb{C}}^{*}$ and denote them the same way, because we are evil. Note that:
$$
\mathbf{I}(\alpha)(v_{1},\dots,v_{k}) = \alpha(\mathbf{I}(v_{1}),\dots,\mathbf{I}(v_{k})) \quad \text{for} \quad \alpha\in \bigwedge\nolimits ^{k}V_{\mathbb{C}}^{*}, v_{i} \in V_{\mathbb{C}}
$$
---
## Almost Complex Structures induce orientation
Since an almost complex structure $(V,I)$ induces an isomorphism with $(\mathbb{C}^{n},i)$ and $\mathbb{C}^{n}$ has a natural orientation given by the form $x^{1}\wedge y^{1}\wedge x^{2}\wedge y^{2}\wedge\dots \wedge x^{n}\wedge y^{n}$. Where $x_{j} + iy_{j} = z_{j}$, and $x^{j}$ is the one form associated to $x_{j}$. $y^{j}$ is analogously defined.

Or, transporting this back to $(V,I)$, we would get $$
y_{j} = I(x_{j}) 
$$
where $x_{j},Ix_{j}$ then form an orthogonal basis as described in [[Almost Complex Structures compatible with an Inner Product]].

And then again the volume form will be given by $$
\mathrm{vol} = x^{1}\wedge y^{1}\wedge x^{2}\wedge y^{2}\wedge\dots \wedge x^{n}\wedge y^{n}
$$


---
# References:
