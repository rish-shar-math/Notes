01-25-10 10:32
Tags: 
#Note 
#AlsoSee : [[Homotopy Group]]

---
We want to study $\pi_{m}(S^{n})$ for arbitrary $m,n \in \mathbb{N}$.

This requires studying continuous maps $f : S^{m}\to S^{n}$.

>[!note] Proposition
> There is no surjective smooth map $f : S^{m} \to S^{n}$ for $m < n$.

>[!tldr] Proof
> $m < n \implies$ every $x \in S^{m}$ is a critical point since $\mathrm{rk}(df_{x}) \le m < n$. (Ref 1)
> This implies $S^{n}\setminus f(S^{m})$ is dense in $S^{n}$ by [[Sard's Theorem]], and hence non empty.

>[!note] Proposition (Corollary of [[Whitney Approximation Theorem]])
> If $m < n$, then $\pi_{m}(S^{n},y_{0}) = \{ 0 \}$ for any choice of base point $y_{0} \in S^{n}$.

>[!tldr] Proof 
> Denote $x_{0} \in S^{m}$ basepoint. Then $[\alpha] \in  \pi_{m}(S^{n},y_{0})$ is given by the map $$\alpha : (S^{m},x_{0}) \to (S^{n},y_{0})$$ but then $\alpha \simeq \beta$ which is smooth and $\beta(x_{0}) = y_{0}$. By Whitney's approximation, $\beta$ is not surjective, hence $\beta : S^{m} \to S^{n}\setminus\{ z \} \cong \mathbb{R}^{n}$. But $\pi_{m}(\mathbb{R}^{n}) = 0$. This implies $\beta \simeq 0$. Therefore $\pi_{m}(S^{n},y_{0}) = \{ 0 \}$.



---
# References:
1. [[Regular and Critical Values]]
2. [[Sard's Theorem]]
3. [[Whitney Approximation Theorem]]