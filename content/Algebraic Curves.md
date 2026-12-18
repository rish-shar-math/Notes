03-25-30 20:47
Tags: 
#Note 
#AlsoSee

---
An algebraic curve or sometimes just a _curve_ is defined as a [[Projective Variety]] of dimension 1.
Typical examples include 
1. conic sections in $\mathbb{P}^{2}$ given by equations of the form $$
aX^{2}+bY^{2}+cZ^{2}+dXY+eYZ+fZX
$$where the coefficients belong to a fixed field $k$.
2. [[Elliptic Curves]] $$
y^{2}+a_{1}xy+a_{2} = a_{3}x^{3}+a_{4}x^{2}+a_{5}x+a_{6}
$$ where again the coefficients belong to some $k$.

---
# Local properties of Curves

>[!note] Proposition
> Let $C$ be a curve over a field $K$ and $P$ a [[Smoothness of Varieties| smooth point]] on it. Then the local ring $\bar{K}[C]_{P}$ is a [[DVR]].

>[!tldr] Proof
> The tangent space $\frac{\mathfrak{m}_{P}}{\mathfrak{m}_{P}^{2}}$ is 1 dimensional over the field $k := \bar{K}[C]_{P} /\mathfrak{m}_{P}$ because of smoothness. Then using the characterisation of DVRs which says a local ring is a DVR iff $\mathrm{dim}_{k}(\mathfrak{m}_{P} /\mathfrak{m}_{P}^{2}) = 1$, we get our result.

# Global Properties of Curves

>[!note] Proposition
> Let $C$ be a curve over a field $K$. Then $K(C)$ is a finitely generated field extension of $K$ with transcendence degree 1.

There is a similar result for general varieties that relates their dimension with the transcendence degree of the function field.
##### JUMP TO:
[[Uniformisers on Curves]]
[[Principal Divisors]]




---
# References:
[[Projective Variety]]
[[Dimensions of Varieties]]
[[Smoothness of Varieties]]
[[DVR]]
