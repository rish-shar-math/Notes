02-25-03 22:39
Tags: 
#Note 
#AlsoSee : [[Eisenstein Series]]

---

>[!info] Dedekind Eta
> The Dedekind Eta function is defined as the infinite product $$\eta(\tau) = q_{24}\prod_{n=1}^{\infty}(1-q^{n})$$  where $q = e^{2\pi i\tau}$ and $q_{24} = e^{2\pi i\tau/24}$.

Since the series $\sum_{n=1}^{\infty} \log(1-q^{n})$ converges absolutely and uniformly on compact subsets of $\mathcal{H}$, we know from complex analysis, that $\eta$ is holomorphic on $\mathcal{H}$ and satisfies $$
\left( \log \prod_{n}(1-q^{n}) \right)' = \sum_{n} \frac{f_{n}'}{f_{n}}
$$
>[!note] Proposition
> $$
\eta\left( -\frac{1}{\tau} \right) = \sqrt{ -i\tau }\ \eta(\tau), \quad \tau \in \mathcal{H}
$$

---
### Connections with the Discriminant function
The function $$
\eta^{24}(\tau) = q \prod_{n=1}^{\infty}(1-q^{n})^{24}
$$
is invariant under $\tau \mapsto \tau+1$ and satisfies $\eta^{24}\left( -\frac{1}{\tau} \right) = \tau^{12}\eta^{24}(\tau)$. Also, $\lim_{ \mathrm{Im}(\tau) \to \infty } \eta^{24}(\tau)=0$, so $\eta^{24}\in \mathcal{S}_{12}(\mathrm{SL}_{2}(\mathbb{Z}))$ which is a dimension one vector space ([[Dimension Formula for the Space of Modular Forms]]).
This space also contains the $\Delta$ function ([[Discriminant function]]). Comparing the leading terms of the fourier series, we find that $$
\Delta = (2\pi)^{12}\eta^{24}
$$
---
# References:
[[Eisenstein Series]]
[[Discriminant function]]
[[Dimension Formula for the Space of Modular Forms]]