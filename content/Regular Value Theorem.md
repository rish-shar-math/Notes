01-25-11 23:50
Tags: 
#Note 
#AlsoSee: [[Regular and Critical Values]]

---
>[!note] Proposition
> Let $f : M\to N$ smooth map of manifolds where the dimensions are $m,n$ with $m \ge n$. Let $y \in N$ be a regular value for $f$, then $f^{-1}(y)$ is a smooth $(m-n)$ embedded submanifold of $M$.

>[!tldr] Proof
> Can work locally and so assume $f : \mathbb{R}^{m} \to \mathbb{R}^{n}$. Let $x \in f ^{-1}(y)$ then $df_{x}$ is surjective. Let $\eta := \mathrm{ker}(df_{x})\subset T_{x}\mathbb{R}^{m}  =\mathbb{R}^{m}$. Choose linear map $L : \mathbb{R}^{m} \to \mathbb{R}^{m-n}$ such that it is an isomorphism on $\eta$.
> Then define $F : \mathbb{R}^{m} \to \mathbb{R}^{m}$ with $F(x) := (f(x),L(x))$. Then we have $dF_{x}(v) = (df_{x}(v),L(v))$. $dF_{x}$ is surjective since $x$ is a regular value of $f$. Therefore $dF_{x}$ is an isomorphism and so $F$ is a local diffeomorphism around $x$.
> Let $U \subset \mathbb{R}^{m}$ such that $F|_{U} : U \to F(U)$ is a diffeomorphism. Then $f^{-1}(y) = F^{-1}(\{ y \} \times \mathbb{R}^{m-n})$ then $$F : f^{-1}(y) \cap U \to \{ y \}\times \mathbb{R}^{m-n} \cap F(U)$$
> Therefore $f^{-1}(y)$ is an $m-n$ embedded submanifold.





---
# References:
