12-24-21 23:30
Tags:
#Note 
#AlsoSee [[Existence of a Line on a Cubic Surface]]

---
Let $k$ be a field. For any positive integers $m \le n$, denote by $\mathrm{Gr}(m,n)$ the set of $m-$dimensional $k$-linear subspaces $V \subset k^{n}$.
We can give this a structure of a smooth variety as well as that of a smooth manifold.
## Grassmannian as a smooth variety

Any $m$-dimensional subspace $V$ of $k ^{n}$ can be represented with an $n \times m$ matrix over $k$, with rank $m$. The columns of this matrix give a basis for $V$. Two matrices represent the same $V$ if they are related by $A = Bg$ with $A,B \in M_{n\times m}(k)$ and some $g \in \mathrm{GL}_{m}(k)$. 

For any matrix $A \in M_{n\times m}(k)$, and index set $I = \{ i_{1},\dots,i_{\ell} \}$ with $1 \le i_{1} < \dots < i_{\ell} \le n$, we denote by $A_{I}$ the $\ell \times m$ submatrix of $A$ consisting of the rows index by $I$.

Let $I = \{ i_{1},\dots,i_{m} \}$ with $1 \leq i_{1}<\dots < i_{m} \leq n$. Denote by $U_{I}\subset \mathrm{Gr}(m,n)$ the set of all $V$ such that $V$ has a representative matrix $A$ with $A_{I}$ invertible. It is easy to check that if $V$ has one such representative then all its representatives are of this nature. 
Define a map $$
\varphi_{I} : U_{I} \to \mathbb{A}^{m(n-m)}
$$
sending $A \mapsto (AA_{I}^{-1})_{\{ 1,\dots,n \}\setminus I}$
Check that this is independent of the choice of basis for $V$.
Easy to see that $\varphi_{I}$ is bijective. $\{ U_{I} \}_{I}$ forms an open cover for the Grassmannian.
Let $I,J$ be two index sets of length $m$.
Then look at the transition function $$
\varphi _{I} \circ \varphi_{J}^{-1} : \mathbb{A}^{m(n-m)} \to \mathbb{A}^{m(n-m)}
$$
It is easy to see that this is a regular function and hence this is an isomorphism of varieties. Therefore $\mathrm{Gr}(m,n)$ becomes a smooth variety (since each open in this open cover is smooth).

## Grassmannian as a smooth manifold
TODO

---
# References:
