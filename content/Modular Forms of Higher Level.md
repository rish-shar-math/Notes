01-25-22 23:52
Tags: 
#Note 
#AlsoSee : [[Modular Forms]], [[Counting Cusps of Congruence subgroups]]

---
Let $k$ be an integer, and let $\Gamma$ be a [[Congruence Subgroup]] of $\mathrm{SL}_{2}(\mathbb{Z})$. A function $\mathcal{H} \to \mathbb{C}$ is a **modular form** of weight $k$ with respect to $\Gamma$ if it is weakly modular of weight $k$ wrt $\Gamma$ and satisfies a holomorphy condition. This is basically the same definition as for a modular form wrt $\mathrm{SL}_{2}(\mathbb{Z})$, the only difference is that now we possibly have less symmetry because we work with a subgroup and so have possibly more functions. 

Weakly modular just means that for any $\gamma\in \Gamma$, $f[\gamma]_{k} = f$. 

>[!important]
> Note that if $-I \notin \Gamma$, then modular forms of odd weight can exist.

---
## Fourier expansion
Also, since $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ may not be in $\Gamma$, we may not have the symmetry $f(\tau) = f(\tau+1)$, and so the definition of holomorphy will change.
We still have $\begin{bmatrix}1&h\\0&1\end{bmatrix} \in \Gamma$ for some minimal $h \in \mathbb{N}$ since $\Gamma \supset \Gamma(N)$ for some $N$, being a congruence subgroup and hence contains $\begin{bmatrix}1&N\\0&1\end{bmatrix}$.


This means every $f$ that is weakly modular wrt $\Gamma$ is $h-$periodic. Therefore there is a corresponding function $g : D' \to \mathbb{C}$ where $D' = D\setminus \{ 0 \}$ with $D$ the unit disc, such that $$
f(\tau) = g(q_{h}); \quad \text{where } q_{h} := e^{2\pi i\tau/h}
$$
If $f$ is holomorphic on $\mathcal{H}$ then $g$ is holomorphic on $D'$ and so it has a Laurent expansion around 0. We say $f$ is **holomorphic** at $\infty$ if $g$ extends holomorphically to $D$.
Thus $f$ has a fourier expansion $$
f(\tau) = \sum_{n=0}^{\infty}a_{n}q_{h}^{n}, \quad q_{h} = e^{2\pi i\tau/h}
$$
---
## Holomorphicity

We want holomorphicity at all cusps to keep the vector space of modular forms finite dimensional (WHY?).
We need a way to talk about holomorphicity at other cusps, where a cusp is defined as a $\Gamma$-equivalence class of points in $\mathbb{Q}\cup \{ \infty \}$. In case of $\Gamma = \mathrm{SL}_{2}(\mathbb{Z})$, the only cusp is $\infty$.

The number of cusps is at most the number of cosets of $\Gamma$ in $\mathrm{SL}_{2}(\mathbb{Z})$, since each $s \in \mathbb{Q}$ takes the form $s = \alpha(\infty)$ for some $\alpha \in \mathrm{SL}_{2}(\mathbb{Z})$ (Also see [[Counting Cusps of Congruence subgroups]]).

Writing any $s \in \mathbb{Q} \cup \{ \infty \}$ as $s = \alpha(\infty)$, holomorphy at $s$ is naturally defined in terms of the holomorphy at $\infty$ via the $[\alpha]_{k}$ operator. $f[\alpha]_{k}$ is holomorphic on $\mathcal{H}$ and weakly modular wrt $\alpha^{-1}\Gamma\alpha$ which is again a congruence subgroup, so talking about its holomorphy at $\infty$ makes sense.

---
## The Definition (finally)
>[!info] Modular Form of weight $k$ with respect to $\Gamma$
> Let $\Gamma$ be a congruence group of $\mathrm{SL}_{2}(\mathbb{Z})$ and let $k$ be an integer. A function $f : \mathcal{H} \to \mathbb{C}$ is a modular form of weight $k$ with respect to $\Gamma$ if 
> 1. $f$ is holomorphic
> 2. $f$ is weight $k$ invariant under $\Gamma$
> 3. $f[\alpha]_{k}$ is holomorphic at $\infty$ for all $\alpha\in \mathrm{SL}_{2}(\mathbb{Z})$
> If in addition, 
> 4. $a_{0}=0$ in the fourier expansion of $f[\alpha]_{k}$ for all $\alpha\in \mathrm{SL}_{2}(\mathbb{Z})$,
> then $f$ is a **cusp form**. Modular forms of wt $k$ wrt $\Gamma$ are denoted $\mathcal{M}_{k}(\Gamma)$ and the cusp forms are denoted $\mathcal{S}_{k}(\Gamma)$.

We can state condition (3) in terms of the coefficients of the fourier expansion of $f$ around $\infty$ as follows:
>[!note] Proposition
>Let $\Gamma$ be a cong subgroup of level $N$. Suppose that $f : \mathcal{H} \to \mathbb{C}$ satisfies $(1),(2)$ in the definition above, then the condition $(3)$ above is equivalent to 
>
>3'. For the fourier expansion $f(\tau) = \sum_{n=0}^{\infty}a_{n}q_{N}^{n}$, the coefficients for $n>0$ satisfy$|a_{n}| \le Cn^{r}$ for some positive constants $C,r$ not depending on $n$.
>

---
## Examples
1. Look at [[Eisenstein Series]], $G_{2,N} \in \mathcal{M}_{2}(\Gamma_{0}(N))$.
2. To make more examples, start with any modular form $f$ with respect to $\Gamma_{0}(N)$ and let $d$ be a positive integer and let $g(\tau) = f(d\tau)$. Then $g$ is a modular form with respect to $\Gamma_{0}(dN)$.
3. Similar construction takes modular forms with respect to $\Gamma_{1}(N)$ to $\Gamma_{1}(dN)$.

---
# References:
[[Modular Forms]]
[[Congruence Subgroup]]
[[Counting Cusps of Congruence subgroups]]
