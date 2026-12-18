04-25-03 19:25
Tags: 
#AlsoSee : [[Affine Schemes]], [[Affine Varieties]], [[Scheme Theory]]
#Note

---
A scheme is a direct generalisation of the idea of Varieties (see [[Scheme Theory]]).
The idea to define a scheme is the same as to define a variety or a manifold. A space that locally looks like (is isomorphic to, in the correct category) an "affine" piece. Such that the transition maps between different charts are in the correct category as well.

In the category of smooth manifolds, this would be a space that is locally $\mathbb{R}^{n}$, and the transition maps are smooth.
In the category of varieties, this would be a space that is locally an affine variety, and the transition maps are regular.

>[!info] Definition
> A scheme is a topological space $X$, together with a sheaf of rings $\mathcal{O}_{X}$ on $X$, such that there exists an open covering $\{ U_{\alpha} \}$ of $X$ such that for all $\alpha$, $(U_{\alpha}, \mathcal{O}_{X}|_{U_{\alpha}})$ is isomorphic to $(\mathrm{Spec}(R_{\alpha}), \mathcal{O}_{\mathrm{Spec}(R_{\alpha})})$ for some ring $R_{\alpha}$.

Note that we do not need the transition map condition, since we require the sheaf of rings to be isomorphic as well on these patches. Check that this automatically enforces the transition map condition.
In the case of smooth manifolds, we needed the condition because apriori, the space is just a topological space without a sheaf of rings. We identify the local patches to $\mathbb{R}^{n}$, and transport the sheaf of rings from $\mathbb{R}^{n}$ to the local patch. Now to make sense of the notion of smooth function on $X$, we must require that the patches have smooth transition maps.
We don't need to do this in the case of schemes or varieties because we already start with a sheaf of rings on $X$.

>[!info] Remark 
> An affine scheme $X = \mathrm{Spec}(R)$ has a basis of open sets $U$, such that $(U,\mathcal{O}_{X}|_{U})$ is again an affine scheme. Take $U = D_{f}$ for $f \in R$.

>[!info] Remark
> For any scheme $X$, and $U$ an open set, $(U,\mathcal{O}_{X}|_{U})$ is a scheme as well. (Exercise, follows from previous remark)
> 

# Morphism of Schemes
#AlsoSee : [[Functions on Schemes]]

Let $X,Y$ be schemes. A morphism from $X$ to $Y$ is a continuous map $f : X \to Y$ and a map of sheaves $f^{\#} : \mathcal{O}_{Y} \to f_{*}\mathcal{O}_{X}$ such that 
1) For $V_{1}\subset V_{2}$ open in $Y$, we have $$
f^{\#}(V_{1}) \circ res_{V_{2},V_{1}} = res_{f^{-1}(V_{2}), f^{-1}(V_{1})}\circ f^{\#}(V_{2})
$$
2) For every $x \in X$ the induced map on stalks, $$
f^{\#}_{x} : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}
$$
is a local homomorphism of local rings, i.e., $$
f^{\#}_{x}(\mathfrak{m}_{f(x)}) \subset \mathfrak{m}_{x} 
$$
>[!info] Remark
>Note that $f^{\#}$ also induces a map on the residue fields of stalks. $$f^{\#}_{x}:k(y) \to k(x)$$

## Examples
1. Let $A : R \to S$ be a ring homomorphism. This gives a natural morphism of schemes $f : X = \mathrm{Spec}(S) \to Y = \mathrm{Spec}(R)$ which sends a prime ideal in $S$ to its preimage under $A$. Also, define $f^{\#}(Y_{a}) : R_{a} \to S_{A(a)}$ where $a \in R$ is any element. This defines the complete sheaf map since it is enough to define it on a basis. One can check that this is compatible with restriction.
   We call this map $f = \mathrm{Spec}(A)$.

---
# References:
[[Affine Schemes]]
[[Sheaves]]
