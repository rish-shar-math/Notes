10-25-12 10:16
Tags: #Note 
#AlsoSee 

---
Class field theory is a branch of algebraic number theory, which aims to describe how primes split in [[Abelian Extensions]]. 

The criteria for such splitting is always a simple modulo condition. For example, the primes that split completely in $\mathbb{Q}(i)$ are exactly the ones that are $1 \ (\text{mod } 4)$. 
In general, the primes that split completely in an abelian extension are given by $p \in H \le (\mathbb{Z} / N\mathbb{Z}) ^{\times}$, for some appropriate positive integer $N$.

Few more examples, 
1. $\mathbb{Q}(\zeta_{5}) / \mathbb{Q}$. In this extension, a prime $p$ splits completely iff $p = 1 \ (\text{mod } 5)$.
2. $\mathbb{Q}(\sqrt{ -5 }) / \mathbb{Q}$. In this extension, a prime $p$ splits completely iff $p = 1,3,7,9 \ (\text{mod } 20)$.

These can be proved using the [[Kummer-Dedekind Theorem]].

One of the key results of Class Field theory is:
## Theorem 1
```ad-note
title:
$\mathrm{Spl}_{L /K}$ determines the abelian extension $L /K$ completely.
```

Here, $\mathrm{Spl}_{L/K}$ denotes the set of primes of $K$ that split completely in $L$.

## Theorem 2
```ad-note
title: Chebotarev Density Theorem (Weak)
The density of primes that split completely in an extension $L /K$ is given by $\frac{1}{[L:K]}$.
```

---

# Non Abelian Extensions
CFT can also describe splitting behaviour in non abelian extensions. The conditions for splitting in these extensions is not as simple as a modular condition, often a certain number being a power residue of the prime under consideration is involved.

For example,
$L = \mathbb{Q}(\zeta_{3}, \sqrt[3]{ 2 })$ is non abelian over $\mathbb{Q}$, but we can break it down as $L / K$ and $K / \mathbb{Q}$ where $K = \mathbb{Q}(\zeta_{3})$ and then use CFT on both these extensions.

We know that $\mathcal{O}_{K} = \mathbb{Z}[\zeta_{3}]$. Then, CFT tells us that primes of the form $$
\mathfrak{p} = (\alpha), \text{where } \alpha = 1 \ (\text{mod }  6)
$$
split completely in $\mathcal{O}_{L}$. $(1-\zeta_{3})$ and $(2)$ are completely ramified. The rest are inert.

If we want to find primes in $\mathbb{Z}$ that split completely in $\mathcal{O}_{L}$, then they must split completely in $\mathbb{Z}[\zeta_{3}]$, so $p \equiv 1 \ (\text{mod } 3)$. Also, $p$ must split into $p\mathbb{Z}[\zeta_{3}] = (\alpha)(\beta)$ with $\alpha,\beta \equiv 1 \ (\text{mod }  6)$.

One can try finding conditions on $p$ using this approach, but it seems a bit tedious. 

Another approach would be to see how $p$ splits in $\mathcal{O}_{L}$ knowing the splitting behaviour in $\mathbb{Z}[\sqrt[3]{ 2 }]$ and $\mathbb{Z}[\zeta_{3}]$. 

Suppose $p$ is not ramified in $\mathcal{O}_{L}$. Then,$$
2 \text{ is a C.R.} \iff p \text{ splits into } \mathfrak{q}_{1}\mathfrak{q}_{2}\mathfrak{q}_{3} \text{ or } \mathfrak{q}_{1}\mathfrak{q}_{2} \text{ in } \mathbb{Z}[\sqrt[3]{ 2 }]
$$
If $p$ splits into $\mathfrak{q}_{1}\mathfrak{q}_{2}$, then one of them has $f = 2$. Therefore, $f \ge 2$ for all primes above $p$ in $\mathbb{Z}[\sqrt[3]{ 2 }, \zeta_{3}] = \mathcal{O}_{L}$.
If $p$ has 3 primes above it in $\mathcal{O}_{L}$, then all must have $f = 2$. If $p$ has only 2 primes above it in $\mathcal{O}_{L}$, then $f = 3$ for both, but then $f = 2$ in $\mathbb{Z}[\sqrt[3]{ 2 }]$ gives a contradiction. Therefore, $p$ has 3 primes above it and so it has to be inert in $\mathbb{Z}[\zeta_{3}]$. This means that $p = 2 \ (\text{mod } 3)$.

We conclude that $$
p \equiv 2 \ (\text{mod }  3) \text{ and } \left[ \frac{2}{p} \right] _{3} = 1 \iff p = \mathfrak{q}_{1}\mathfrak{q}_2 \mathfrak{q}_{3} \text{ in } \mathcal{O}_{L} \text{ with all } f_{i} = 2
$$
Similarly, $$
p \equiv 1 \ (\text{mod }  3) \text{ and } \left[ \frac{2}{p} \right] _{3} = 1 \iff p \text{ is split completely in } \mathcal{O}_{L}
$$
and, $$
\left[ \frac{2}{p} \right] \neq 1 \iff p \text{ is inert in } \mathcal{O}_{L}
$$
Therefore, for non Abelian extensions, just a modular condition is not sufficient, often some kind of reciprocity comes into play. 

---
## Kronecker-Weber Theorem

This theorem states that any abelian extension of $\mathbb{Q}$ is a subextension of some cyclotomic extentsion. So, for any $K /\mathbb{Q}$ abelian, there exists an $N \in \mathbb{N}$, such that $K \subset \mathbb{Q}(\zeta_{N})$. The smallest such $N$ is called the _conductor_ of the extension $K /\mathbb{Q}$. This conductor dictates the modular condition as described in the introduction above. 

See [[Kronecker-Weber Theorem]].

The KW theorem _is_ basically the CFT over $\mathbb{Q}$, it describes everything that CFT aims to describe over $\mathbb{Q}$. There are other analogues of KW above general number fields, which describe the CFT over those fields.

---
###### How does KW describe the prime decomposition in abelian extensions over $\mathbb{Q}$?

## Theorem 3:
```ad-note
title:
Let $N \in \mathbb{N}$, then Galois theory tells us 
$$\left\{ H \le (\mathbb{Z} /N\mathbb{Z}) ^{\times} \right\} \xleftrightarrow{1-1} \{\mathbb{Q} \subset L \subset \mathbb{Q}(\zeta_{N}) \}$$
For all $p \nmid N$, 
1. $p$ is unramified in $L$
2. $p$ totally splits in $L \iff p \ (\text{mod } N) \in H$
3. if $f$ is the smallest natural number such that $p^{f} \ (\text{mod } N) \in H$, then $p\mathcal{O}_{L}$ is a product of $[L:\mathbb{Q}] /f$ many distinct prime ideals.
```

## Theorem 4:
```ad-note
title:
Let $L /\mathbb{Q}$ be an abelian extension, and $N$ is the conductor of $L$, then $p$ ramifies in $L$ iff $p \mid N$
```

## Theorem 5:
```ad-note
title:
$p$ is prime, $p \nmid N$ then $p$ is unramified in $\mathbb{Q}(\zeta_{N})$ and $$ s_{N} : \mathrm{Gal}(\mathbb{Q}(\zeta_{N}) /\mathbb{Q}) \to (\mathbb{Z} /N\mathbb{Z})^{\times} $$
$$\mathrm{Frob}_{p,L} \mapsto p \ (\text{mod } N)$$
is an isomorphism which coincides with the isomorphism that sends $\sigma$ to $r$ where $\sigma(\zeta_N) = \zeta_N^r$.
```
### Corollary:
```ad-note
title:
$p \equiv 1 \ (\text{mod }  N) \iff \mathrm{Frob}_{p,L} = 1 \iff p$ splits completely in $\mathbb{Q}(\zeta_N)$
```

Theorem 5 seems to be the heart of the CFT of $\mathbb{Q}$, since all the other theorems can be obtained using this.

---
# References:
[[Abelian Extensions]]
[[Kummer-Dedekind Theorem]]
