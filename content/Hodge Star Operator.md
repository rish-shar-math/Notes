10-25-25 16:09
Tags: 
#AlsoSee 
#Note 

---
Let $(V,\left< , \right>)$ be an oriented Euclidean vector space of dimension $d$, then $\left< , \right>$ defines scalar products on all the exterior powers $\bigwedge\nolimits ^{k}V$. Explicitly, if $e_{1},\dots e_{d}$ is an orthonormal basis of $V$, then $$
e_{I} = e_{i_{1}}\wedge\dots \wedge e_{i_{k}}
$$
for all $I = \{ i_{1} < i_{2} < \dots<i_{k} \} \subset [d]$ is an orthonormal basis for $\bigwedge\nolimits ^{k}V$. 
We denote by $\mathrm{vol} \in \bigwedge\nolimits ^{d}V$ the orientation of $V$ of norm 1, $$
\mathrm{vol} = e_{1} \wedge\dots \wedge e_{d}
$$ Then the __Hodge Star__ operator is defined by $$
\alpha \wedge *\beta = \left< \alpha,\beta \right> \cdot \mathrm{vol}
$$
for $\alpha,\beta \in \bigwedge\nolimits ^{k}V$. This definition naturally comes out of considering the non degenerate pairing $$
\wedge: \bigwedge\nolimits ^{k} V \times \bigwedge\nolimits ^{d-k} V \to \bigwedge\nolimits ^{d}V
$$
This is non degenerate since if $v = \sum_{I} a_{I}e_{I}$ and $v \wedge e_{J} = 0$ for all $J = \{ j_{1} < \dots < j_{d-k} \} \subset [d]$, that means that $a_{J^{c}} =0$ for all $J$. Here $J^{c}$ is the complement of $J$ in $[d]$. But this means that all $a_{I}$ are zero, hence $v = 0$.

Non degeneracy gives that there is an isomorphism $\bigwedge\nolimits ^{k}V \cong \bigwedge\nolimits ^{d-k}V$ which sends $$
e_{I} \mapsto e_{I^{c}}
$$
This is the same as saying, $\beta$ is sent to the unique element $*\beta$ such that $$
\alpha \wedge *\beta = \left< \alpha,\beta \right> \cdot \mathrm{vol}
$$
---
### Properties:
1. If $\{ i_{1},i_{2},\dots,i_{k},j_{1},\dots ,j_{n-k}\} = \{ 1,2,\dots ,d \}$, one has $$
*(e_{i_{1}} \wedge \dots \wedge e_{i_{k}}) = \varepsilon \cdot e_{j_{1}}\wedge\dots \wedge e_{j_{n-k}}
$$
where $\varepsilon = \mathrm{sgn}(i_{1},\dots,i_{k},j_{1},\dots,j_{d-k})$.
2. The $*$-operator is self adjoint upto sign. For $\alpha \in \bigwedge\nolimits ^{k}V$ one has $$
\left< \alpha,*\beta \right>  = (-1)^{k(d-k)}\left< *\alpha,\beta \right> 
$$
3. The $*$-operator is involutive upto sign: $$
(*|_{\bigwedge\nolimits^{k}V})^{2} = (-1)^{k(d-k)}
$$
4. It is an isometry on $(\bigwedge\nolimits ^{*}V, \left< , \right>)$.

--- 
## Extension of the Hodge star to $\bigwedge\nolimits ^{*}V_{\mathbb{C}}$

In [[Hermitian products on Vector spaces with Almost Complex Structures]], we extended the inner product on $V$ to a Hermitian product on $V_{\mathbb{C}}$. One can extend this further to a Hermitian product on $\bigwedge\nolimits ^{*}V_{\mathbb{C}}$, which we also denote by $\left< , \right>_{\mathbb{C}}$.

The Hodge $*$-operator associated to $(V,\left< , \right>,\mathrm{vol})$ is extended $\mathbb{C}$-linearly to $* : \bigwedge\nolimits ^{k}V_{\mathbb{C}} \to \bigwedge\nolimits ^{2n-k}V_{\mathbb{C}}$. 
Now we have the relation $$
\alpha \wedge *\bar{\beta} = \left< \alpha,\beta \right> _{\mathbb{C}}\cdot \mathrm{vol}
$$

---
# References:
