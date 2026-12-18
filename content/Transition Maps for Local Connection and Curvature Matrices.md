01-25-07 09:43
Tags: 
#Note 
#AlsoSee : [[Local View of Connections]], [[Curvature]]

---
We know from [[Local View of Connections]] and [[Curvature]] that we can completely specify the connection $\nabla$ using a matrix $(\omega^{i}_{j})_{i,j}$ of one forms over some open set $U$ of $M$, and same for the curvature $k_{\nabla}$.

# Changing frames
Let $(E,\nabla)$ be given. Assume $e = \{ e_{1},\dots,e_{r} \}$ be a local frame for $U$ and $e' = \{ e_{1}',\dots,e_{r} '\}$ be a local frame for $U'$ and let the transition matrix for the vector bundle from $U$ to $U'$ be $g = (g^{i}_{j})_{1 \le i,j \le r}$. 
That means $e'_{i} = \sum_{j}g^{j}_{i}e_{j}$.

>[!note] Proposition
> $$\omega' = g^{-1}dg + g^{-1}\omega g$$
> $$k' = g^{-1}kg$$
> over $U \cap U'$.

>[!tldr] Proof
>TODO

---
# References:
[[Local View of Connections]]
[[Curvature]]