10-25-12 14:27
Tags: #Note 
#AlsoSee : [[Idele Groups]]

---
Let $K$ be a global field and $S$ be a finite set of places of $K$ containing all the infinite places. We set $r = \#S -1$ if $S$ is not empty, and $r = 0$ if $S$ is empty. 
Then, 
# Theorem
```ad-note
title: Dirichlet's Unit theorem
$\mathcal{O}_{S}^{\times} \cong \mathbb{Z}^{r}\oplus \text{(finite abelian group)}$
```

For the proof, we need the following 
## Lemma:
```ad-note
title:
Let $V$ be an $n-$dimensional vector space and $\Gamma$ a discrete subgroup such that $V /\Gamma$ is compact. Then $\Gamma \cong \mathbb{Z} ^{n}$ as abelian groups.
```

##### Proof of theorem:
If $S$ is empty, then Proposition 4 of [[Idele Groups]] tells us that $\mathcal{O}_{S}^{\times} = \mathrm{ker}(R_{S})$. If $S$ is nonempty, $r = \#S-1$ and $V = (\oplus_{v \in S} \mathbb{R})^{0}$ and $\Gamma = R_{S}(\mathcal{O}_{S}^{\times})$. Then proposition 4 again tells us that $\Gamma$ is discrete and $V/\Gamma$ is compact. By the lemma, $\Gamma = \mathbb{Z}^{r}$.
Therefore, we have an exact sequence $$
0 \to \mathrm{ker}(R_{S}) \to \mathcal{O}_{S}^{\times} \to \mathbb{Z}^{r} \to 0
$$
We know by the [[Structure theorem of finitely generated abelian groups]] that $\mathcal{O}_{S}^{\times}$ is the direct sum of $\mathbb{Z}^{s}$ and a finite abelian group, for some $s \in \mathbb{N}_{0}$. Now under the surjective map in the exact sequence, the finite part of $\mathcal{O}_{S}^{\times}$ dies, therefore it is a subgroup of the kernel. But the kernel is finite therefore it cannot be bigger than the finite part of $\mathcal{O}_{S}^{\times}$. Therefore, the kernel is the finite part, but then quotienting by this, we must get that free part of $\mathcal{O}_{S}^{\times}$ but that is $\mathbb{Z}^{r}$ according to the exact sequence. Therefore, 
$$
\mathcal{O}_{S}^{\times} = \mathbb{Z}^{r} \oplus \mathrm{ker}(R_{S})
$$


---
# References:
[[Idele Groups]]
[[Structure theorem of finitely generated abelian groups]]
