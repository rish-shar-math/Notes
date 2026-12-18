01-25-06 23:30
Tags: 
#Note 
#AlsoSee : [[Curvature as a Failure of Commutativity of Mixed Partial Derivatives]], [[Curvature]]

---
Curvature can also be seen as failure of the usual property of deRham differentials that is $d^{2}=0$.

>[!note] Proposition
> Given a connection $\nabla$ on a vector bundle $E\to M$, the curvature $k_{\nabla}(X,Y)(s) = d_{\nabla}^{2}(s)(X,Y)$, for all $s \in \Gamma(E)$, $X,Y \in \mathfrak{X}(M)$.

>[!tldr] Proof
>Everything is of local nature so we can use connection and curvature matrices (See [[Connection Matrices]], [[Curvature]]). Let $e_{i}$ be a local frame over an open subset $U \subset M$.
>Then after some computation $$d_{\nabla}(d_{\nabla})(e_{j}) = \sum_{\ell=1}^{r}k^{\ell}_{j} \cdot e_{\ell}$$
> which is the required result.

This means that a connection $\nabla$ is flat iff $d_{\nabla}^{2} = 0$.





---
# References:
1. [[Connection Matrices]]
2. [[Curvature]]