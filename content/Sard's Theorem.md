01-25-10 14:30
Tags: 
#Note 
#AlsoSee : 

---
>[!note] Theorem
> Let $U \subset \mathbb{R}^{m}$ be an open set. Let $f : U \to \mathbb{R}^{m}$ smooth. Denote $C := \{ \text{critical points of } f \} \subset U$. Then $f(C) \subset \mathbb{R}^{m}$ has measure zero.

>[!tldr] Proof
> Define $C_{i} = \{ x \in U \mid \text{all derivatives of } f \text{ of order at most } i \text{ vanish at } x \}$. Then note that $$C \supset C_{1} \supset C_{2} \supset \dots$$
> We go forward in steps: 
> 	1. $f(C\setminus C_{1})$ has measure 0
> 	2. $f(C_{i}\setminus C_{i+1})$ has measure 0
> 	3. $f(C_{k})$ has measure 0 for large $k$.
> For 1,2 use Lindelofness of $\mathbb{R}^{m}$ (Ref [[Lindelof Space]])
> For 3, Taylor's theorem.

>[!note] Corollary (A.B. Brown)
>If $f : M \to N$ smooth, the set of regular values of $f$ is dense in $N$.

>[!tldr] Proof
>Cover $M$ by countably many open subsets of $\mathbb{R}^{m}$, apply Sard's to each of those subsets. Then use the fact that countable union of measure 0 sets = measure 0.

---
# References:
[[Regular and Critical Values]]
[[Lindelof Space]]