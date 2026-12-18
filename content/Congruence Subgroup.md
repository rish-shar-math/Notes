01-25-22 23:33
Tags: 
#Note 
#AlsoSee : [[Modular Group]], [[Modular Forms]]

---
>[!info] Principal Congruence Subgroup
> Let $N$ be a positive integer. The PCS of level $N$ is $$\Gamma(N) := \left\{ \begin{bmatrix}
a & b \\
c & d
\end{bmatrix} \in \mathrm{SL}_{2}(\mathbb{Z}) \mid \begin{bmatrix}
a & b \\
c & d
\end{bmatrix} \equiv \begin{bmatrix}
1 & 0 \\
0 & 1
\end{bmatrix} \ ( \text{mod}\ N) \right\}$$
>

This is the kernel of the homomorphism $\mathrm{SL}_{2}(\mathbb{Z})\to \mathrm{SL}_{2}(\mathbb{Z}/N\mathbb{Z})$ and hence is normal subgroup of the modular group.

The map is a surjection and so we have $$
[\mathrm{SL}_{2}(\mathbb{Z}) : \Gamma(N)] = \lvert \mathrm{SL}_{2}(\mathbb{Z} /N\mathbb{Z}) \rvert =  N^{3}\prod_{p \mid N} \left( 1- \frac{1}{p^{2}} \right) 
$$
>[!info] Congruence Subgroup
> A subgroup $\Gamma$ of $\mathrm{SL_{2}}(\mathbb{Z})$ is called a **congruence subgroup** if $\Gamma(N)\subset \Gamma$ for some $N \in \mathbb{N}$, in which case we call $\Gamma$ a congruence subgroup of level $N$.

### Examples:
1. Principal congruence subgroups.
2. $\Gamma_{0}(N) : = \left\{ \begin{bmatrix}a&b \\ c&d\end{bmatrix} \in \mathrm{SL_{2}(\mathbb{Z}) : c = 0 \ (\text{mod } N)}\right\}$
3. $\Gamma_{1}(N) := \left\{ \begin{bmatrix}a&b \\ c&d\end{bmatrix} \in \mathrm{SL_{2}(\mathbb{Z}) : \begin{bmatrix}a&b\\c&d\end{bmatrix} = \begin{bmatrix}1&*\\0&1\end{bmatrix}\ (\text{mod } N)}\right\}$

These satisfy $$
\Gamma(N) \subset \Gamma_{1}(N) \subset \Gamma_{0}(N) \subset \mathrm{SL}_{2}(\mathbb{Z})
$$
The map $\Gamma_{1}(N)\to \mathbb{Z} /N\mathbb{Z}$ defined by $\begin{bmatrix}a&b\\c&d\end{bmatrix}\mapsto b \ (\text{mod } N)$ is a surjection with kernel $\Gamma(N)$.
Therefore $\Gamma(N) \triangleleft \Gamma_{1}(N)$ and $[\Gamma_{1}(N): \Gamma(N)] = N$.

Similarly, $\Gamma_{0}(N) \to (\mathbb{Z} /N\mathbb{Z})^{*}$ given by sending the matrix to $d$, is a surjection with kernel $\Gamma_{1}(N)$. So that $\Gamma_{1}(N) \triangleleft \Gamma_{0}(N)$ with $[\Gamma_{0}(N):\Gamma_{1}(N)] = \phi(N)$.

---
# References:
[[Modular Group]]
