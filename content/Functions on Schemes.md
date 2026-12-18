04-25-04 20:49
Tags: 
#Note 
#AlsoSee 

---
Consider the case of an affine scheme $X = \mathrm{Spec}(R)$. The sheaf of rings on $X$ is given by $\mathcal{O}_{X}(X_{f}) = R_{f}$ for $f \in R$ any nonzero element. 
In particular this means that we can view elements of $R$ as functions on $X$. 

But these "functions" don't really mean much if we can't view them as being functions _to_ something.
There is a concrete way of looking at these functions as having values in certain fields at points of $X$.

Take $a \in R$, then for any $\mathfrak{p} \subset R$, we take the image of $a$ in the field $k(\mathfrak{p}) := R_{\mathfrak{p}} / \mathfrak{p}R_{\mathfrak{p}}$. We denote this image by $a(\mathfrak{p})$.

So we can indeed view elements of $R$ as having values at points of the scheme, the catch is that the function takes values in different fields at different points. 

But now note that a function $a \in R$ is zero at each point iff $a$ is a nilpotent element of $R$. 
In particular, we can have nonzero functions whose value at each point is zero.

For example, if $R = k[X]/(X^{2})$, then the function $X$ is non zero, but is nilpotent, so takes value 0 at each point of $\mathrm{Spec}(R)$.

---
# References:
[[Affine Schemes]]
[[Schemes]]