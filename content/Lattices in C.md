02-25-06 22:14
Tags: 
#Note 
#AlsoSee : [[Modular Group]], [[Modular Forms]], [[Elliptic Curves]]

---
>[!info] Lattice in $\mathbb{C}$
> A lattice in $\mathbb{C}$ is a set $\Lambda = \omega_{1}\mathbb{Z} \oplus w_{2}\mathbb{Z}$ with $\{ \omega_{1},\omega_{2} \}$ a basis for $\mathbb{C}$ over $\mathbb{R}$.

Two lattices are the same if ones basis can be written as an integral linear combination of the other, and vice versa. So we get the lemma:

>[!note] Lemma
> Consider two lattices $\Lambda = \omega_{1}\mathbb{Z}\oplus \omega_{2}\mathbb{Z}$ and $\Lambda' = \omega_{1}'\mathbb{Z}\oplus \omega_{2}'\mathbb{Z}$ with $\frac{\omega_{1}}{\omega_{2}}\in \mathcal{H}$ and $\frac{\omega_{1}'}{\omega_{2}'}\in \mathcal{H}$. Then $\Lambda=\Lambda'$ iff $$\begin{bmatrix}\omega_{1}'\\\omega_{2}'\end{bmatrix} = \begin{bmatrix}a & b \\c & d\end{bmatrix}\begin{bmatrix}\omega_{1} \\\omega_{2}\end{bmatrix}$$
> for some $\begin{bmatrix}a&b\\c&d\end{bmatrix}\in \mathrm{SL}_{2}(\mathbb{Z})$.

Two points of $\mathbb{C}$, say $x,y$ are said to be **equivalent** if their difference lies in $\Lambda$. We write $x \sim y$ to denote this.

>[!info] Fundamental Domain
> A **fundamental domain** of a lattice with basis $\omega_{1}, \omega_{2}$ is 
> $$D := \{ a_{1}\omega_{1}+a_{2}\omega_{2} : a_{1},a_{2} \in [0,1) \}$$

So the fundamental domain contains exactly one representative of each equivalence class of $\sim$.


---
# References:
