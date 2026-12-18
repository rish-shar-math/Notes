01-25-10 10:31
Tags: 
#Note 
#AlsoSee : [[Fundamental Group]], [[Homology Group]]

---
# Homotopy Group

*Homotopy Groups* are a tool used to classify [[Topological Spaces]] based on the number and type of "holes" in the space.

>[!definition] $n^\text{th}$ Homotopy Group $\pi_n$
>The $n^\text{th}$ Homotopy Group is the set of functions from $S^n$ with a base point to a topological space with a base point. These functions form a group where the group operation corresponds to "concatenation" of these function. And the constant function acts as the identity element of the group.

So the $n^\text{th}$ Homotopy group talks about the number of holes of size up to $n$.

The first Homotopy group is also called the [[Fundamental Group]]

>[!info] Homotopy Group
> $$
\pi_{n}(X,x_{0}) := \{ \alpha : S^{n} \to X \mid \alpha(s_{0}) = x_{0} \} / \sim
$$

Where $s_{0}$ is a chosen base point of $S^{n}$ and $\alpha \sim  \beta$ iff they are base point homotopic.

**OR**

Equivalently we can also define:

>[!info] Homotopy Group Definition 2
> $$\pi_{n}(X,x_{0}) := \{ \alpha : I^{n} \to X \mid \alpha(\partial I^{n}) = \{ x_{0} \} \}/\sim$$

Where $\alpha\sim  \beta$ iff $\alpha$ and $\beta$ are homotopic via a homotopy that always sends the boundary of $I^{n}$ to $x_{0}$.

## Group structure on $\pi_{n}$
TODO

>[!note] Proposition
> All $\pi_{n}$'s are abelian for $n \ge 2$.

>[!tldr] Proof
> Use the [[Eckmann-Hilton Argument]].




---

## Functoriality of $\pi_{n}$

>[!note] Proposition
> If $f : (X,x_{0}) \to (Y,y_{0})$ is a base point preserving map, then it induces $$
f_{*} : \pi_{n}(X,x_{0}) \to  \pi_{n}(Y,y_{0})
$$



---
# References
[[Fundamental Group]]
[[Homology Group]]