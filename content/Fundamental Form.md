10-25-25 13:49
Tags: #Note #AlsoSee 

---
Let $V$ be a real vector space with an almost complex structure $I$, and let $\left<,\right>$ be a positive definite symmetric bilinear form on $V$ that is compatible with the complex structure $I$.

```ad-note
title:Definition
An almost complex structure $I$ on $V$ is **compatible** with the scalar product if 
$$\left< I(v),I(w) \right>  = \left< v,w \right> $$
for all $v,w \in V$.
```

```ad-note
title:Definition
The **fundamental form** associated to $(V,\left< , \right>,I)$ is the form $$
\omega := -\left< (),I() \right> = \left< I(),() \right> $$

```

```ad-note
title: Lemma
The fundamental form $\omega$ is real and of type $(1,1)$, i.e., $\omega \in \bigwedge\nolimits ^{2}V^{*} \cap \bigwedge\nolimits ^{1,1} V^{*}$. 
```

```ad-hint
title:Proof
It is easy to see that the form is alternating and since it is defined as a form on $V$, it is real in the sense that it belongs to $\bigwedge\nolimits ^{*}V^*$ , hence $\omega \in \bigwedge\nolimits ^{2} V ^{*}$. 

Now we also have $$\mathbf{I}(\omega)(v,w) = \omega(\mathbf{I}v,\mathbf{I}w) = \left< I(Iv), Iw \right> = \omega(v,w)$$.
This holds because for $v \in \bigwedge\nolimits ^{1,0}V$, we have $\mathbf{I}(v) = iv = Iv$ and for $v \in \bigwedge\nolimits ^{0,1}V$ we have $\mathbf{I}(v) = -iv = Iv$. Therefore, on $\bigwedge\nolimits ^{1}V$, we have that $\mathbf{I}$ acts as $I$.
```

---
## Expression in terms of coordinates

As described in [[Complex Structures on Real vector spaces]], we have a natural volume form on $V$ in terms of the coordinates $x_{1},Ix_{1},\dots,x_{n},Ix_{n}$ which form an orthonormal basis for $V$.

From the definition of $\omega$, one has $$
\omega = \sum_{i=1}^{n}x ^{i} \wedge y ^{i}
$$
where $x ^{i}, y^{i}$ are one forms associated to the basis vectors $x_{i}, y_{i}:= I(x_{i})$.

```ad-note
title: Proposition
Let $\mathrm{vol}$ denote the volume form on $V$ as in [[Complex Structures on Real vector spaces]]. Then $$\omega^{n} = \mathrm{vol}\cdot n!$$
```

```ad-hint
title:Proof
Calculate the expression for $\omega^{n}$ from the expression for $\omega$ and notice that one just has to choose one term from each $\omega$ in the product, and the only way for this to be non zero is to choose distinct terms from each $\omega$. Then the product just becomes $\mathrm{vol}$ and this is done $n!$ many times.
```



---
# References:
[[Complex Structures on Real vector spaces]]