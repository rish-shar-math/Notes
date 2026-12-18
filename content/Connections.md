01-25-05 12:58
Tags: 
#Note 
#AlsoSee [[Lie Derivative]]

---
A __connection__ on a vector bundle $E$ over a smooth manifold $M$ is a bilinear map $$
\nabla  : \mathfrak{X}(M) \times \Gamma(E) \to \Gamma(E)
$$
$$
(X,s) \mapsto \nabla_{X}(s)
$$
satisfying the conditions $$
\nabla_{fX}(s) = f\nabla_{X}(s); \quad \nabla_{X}(fs) = L_{X}(f)s + f\nabla _{X}(s)
$$
for all $f \in C^{\infty}(M)$, $X \in \mathfrak{X}(M)$ and $s \in \Gamma(E)$.

This is in analogy to the properties of the [[Lie Derivative]]. In essence, a connection is the generalization of the Lie Derivative to general vector bundles. Note that, phrased this way, the Lie derivative works on the trivial vector bundle $M \times \mathbb{R}$.

Working over $\mathbb{C}$ is similar, we just need $\mathbb{C}$-linearity instead of $\mathbb{R}$-linearity.

# Examples:
1. We have the __canonical__ connection on the trivial vector bundle $M\times \mathbb{R}^{n}$. We denote this by $\nabla^{can}$.
   We can define this by just defining it on the canonical frame $\{e^{can}_{i}\}$. $$
\nabla_{X}(e_{i}) := 0
$$
	Giving a connection on a trivial vector bundle is the same as giving a matrix $\omega := (\omega^{i}_{j})_{i,j} \in \mathcal{M}_{n\times n}(\Omega^{1}(M))$. This can be seen via the equations $$
\nabla_{X}(e_{j}) = \sum_{i}\omega^{i}_{j}(X)e_{i}
$$
	The canonical connection corresponds to the zero matrix.

# Dual point of view

We can also view connections with respect to one-forms rather than vector fields.
We can interpret attaching to each $s \in \Gamma(E)$ an operator $$
\nabla_{\cdot}(s) : \mathfrak{X}(M) \to \Gamma(E)
$$$$
X \mapsto \nabla_{X}(s)
$$
The $C^{\infty}(M)$ linearity in $X$ says that this defines a 1-form on $M$ with coefficients in $E$ (Ref 2).
Therefore we can interpret the connection as a map $$
d_{\nabla} : \Gamma(E) \to \Omega^{1}(M,E)
$$
$$
d_{\nabla}(s)(X) := \nabla _{X}(s)
$$
satisfying $$
d_{\nabla}(fs) = df \cdot s + fd_{\nabla}(s)
$$
for all $f \in C ^{\infty}(M)$ and $s \in \Gamma(E)$.

# Examples
1. For the canonical connection as above, we again get $d_{\nabla}(e_{i}) = 0$.
2. For an arbitrary connection on the trivial bundle $E$, we get $$
   d_{\nabla}(e_{j}) = \sum_{i}\omega_{j}^{i} \wedge e_{i}
$$
where we wedge between 1-form on $M$ ($\omega$) and a 0-form on $M$ with coefficients in $E$ ($e_{i}$).

---
# References:
1. [[Lie Derivative]]
2. [[Differential Forms with Coefficients in a Vector Bundle]]
3. [[Section of Vector Bundle with a zero has a special form | Zero Section Lemma]]