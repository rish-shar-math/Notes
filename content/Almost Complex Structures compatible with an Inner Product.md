10-25-26 10:38
Tags: 
#AlsoSee : [[Hermitian products on Vector spaces with Almost Complex Structures]]
#Note 

---
Let $V$ be a real vector space with an almost complex structure $I$, and let $\left<,\right>$ be a positive definite symmetric bilinear form on $V$ that is compatible with the complex structure $I$.

```ad-note
title:Definition
An almost complex structure $I$ on $V$ is **compatible** with the scalar product if 
$$\left< I(v),I(w) \right>  = \left< v,w \right> $$
for all $v,w \in V$.
```

We can build an orthonormal basis for $V$ using the complex structure. 
Pick a vector $x_{1} \in V$ such that $\left< x_{1},x_{1} \right> = 1$ and then note that $$
\left< x_{1},Ix_{1} \right> = \left< Ix_{1},-x_{1} \right> = -\left< x_{1},Ix_{1} \right>
$$
Therefore, $\left< x_{1},Ix_{1} \right> = 0$. So we find another vector $Ix_{1}$ with norm 1 and orthogonal to $x_{1}$. Now repeat this process with the orthogonal complement of $\mathrm{span}\left< x_{1},Ix_{1} \right>$.


---
# References:
[[Complex Structures on Real vector spaces]]
