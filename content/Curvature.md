01-25-06 18:59
Tags: 
#Note 
#AlsoSee : [[Connections]]

---
Given a connection $\nabla$ on a vector bundle $E$, the **curvature** of $\nabla$ is the map $$
k_{\nabla} : \mathfrak{X}(M) \times \mathfrak{X}(M) \to \mathrm{End}(\Gamma E)
$$$$
(X,Y) \mapsto (s \mapsto \nabla_{X}(\nabla_{Y}(s)) - \nabla_{Y}(\nabla_{X}(s)) - \nabla_{[X,Y]}(s))
$$
We call $\nabla$ **flat** if $k_{\nabla} = 0$.

>[!note] Proposition 1
> $k_{\nabla}$ is $C^{\infty}(M)$-linear in $X,Y$ and $s$ and thus $k_{\nabla} \in \Omega^{2}(M,\mathrm{End}(E))$

>[!tldr] Proof
> _Exercise_

Now note that the value of $k_{\nabla}(X,Y)(s)$ at a point $x \in M$, depends only on the vectors $X_{x}$, $Y_{x}$ and the section on a nbhd $U$ of $x$, since this is true of the RHS of the expression in terms of the connections above (Look at [[Local View of Connections]]). 

This means we can treat the curvature locally as well. 
Choose a local frame $\{ e_{i} \}_{i=1}^{r}$ for some open set $U$ of $M$. Then $k_{\nabla}$ is completely determined by a matrix $(k^{i}_{j})_{1 \le i,j \le r}$ with $k^{i}_{j} \in \Omega^{2}(U)$.
This can be obtained by writing $$
k_{\nabla}(X,Y)(e_{j}) = \sum_{i}k^{i}_{j}(X,Y)e_{i}
$$
---
## $k_{\nabla}$ in terms of $\omega$

>[!note] Proposition
> $k_{\nabla} = d\omega + \omega \wedge \omega$, or equivalently, $$
k^{i}_{j} = d\omega^{i}_{j} + \sum_{\ell}\omega^{i}_{j}\wedge \omega^{\ell}_{j}
$$

>[!tldr] Proof 
>Routine computation.

---
# References:
[[Local View of Connections]]