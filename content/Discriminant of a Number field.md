10-25-11 22:59
Tags: #Note 
#AlsoSee : [[Discriminant of an n-tuple]] 

---
Let $K/\mathbb{Q}$ be a number field, with ring of integers $\mathcal{O}_{K}$ and an integral basis $\alpha_{1}, \alpha_{2}, \dots,\alpha_{n}$. Let $\sigma_{1},\dots,\sigma_{n} : K \to \mathbb{C}$ be all the embeddings of $K$ into $\mathbb{C}$.

Then the discriminant of the number field $K$ is given by $$
\mathrm{disc}(\alpha_{1}, \dots,\alpha_{n}) := \det\begin{pmatrix}
\sigma_{1}(\alpha_{1})&  \dots & \sigma_{1}(\alpha_{n}) \\ 
\vdots & \ddots & \vdots  \\
\sigma_{n}(\alpha_{1}) & \dots & \sigma_{n}(\alpha_{n})
\end{pmatrix}^2
$$
This is also the same as $$
\det\begin{pmatrix}
\mathrm{Tr}_{K / \mathbb{Q}}(\alpha_{i}\alpha_{j})
\end{pmatrix}
$$
## Theorem:
```ad-note
title:
1. The discriminant is independent of the choice of integral basis. 
2. The absolute value of the discriminant is equal to the index $[\mathcal{O}_K : \mathfrak{D}(\mathcal{O}_K/\mathbb{Z})]$. Where $\mathfrak{D}(\mathcal{O}_K/\mathbb{Z})$ is the [[Different of a Number Field]].
3. A prime $p \in \mathbb{Z}$ is ramified in $K$ iff $p \mid D(K)$.
```

---
# References:
[[Number Rings]]
