12-24-14 00:16
Tags:
#Note 
#AlsoSee: [[Divisors on Curves]], [[Divisors on varieties]], [[Valuations on Prime Divisors]]

---
## The $\mathrm{div}$ map

Let $X$ be a smooth connected quasi projective variety of dimension $d$. In particular, $X$ is irreducible.

>[!info] The $\mathrm{div}$ map is defined as
> $$
> \mathrm{div} : K(X)^{\times} \to \mathrm{Div}(X), \quad f \mapsto \mathrm{div}(f) := \sum_{Z \text{ prime}} v_{Z}(f)Z
$$

where $v_{Z}$ is defined in [[Valuations on Prime Divisors]].

In the case when $X$ is a curve, we take $Z$ to range over all points of $X$ and obtain the $\mathrm{div}$ map on curves. 

>[!note] Proposition 
>This sum is finite

>[!tldr] Proof
> Reduce to the case when $X$ is affine (it is covered by finitely many affine opens). Then write $f = \frac{g}{h}$ and see that the $Z$'s for which $v_{Z}$ is non zero are the irreducible components of $Z(g)$ and $Z(h)$.

>[!info] Principal Divisor
>A divisor of the form $\mathrm{div}(f)$ is called a Principal Divisor.

---
# References:
[[Valuations on Prime Divisors]]
[[Valuations on Divisors]]