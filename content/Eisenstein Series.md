01-25-22 21:17
Tags: 
#Note 
#AlsoSee : [[Modular Forms]], [[Four Square Problem]]

---
The Eisenstein series present the simplest non trivial examples of even weight modular forms for weight $k > 2$.

>[!info] Eisenstein Series
> $$G_{k}(\tau) = \sum_{(c,d)}'\frac{1}{(c\tau+d)^{k}}$$
> where the primed sum means to sum over the nonzero integer pairs $(c,d)\in \mathbb{Z}^{2}-\{(0,0) \}$.

This sum is absolutely and uniformly convergent on compact subsets of $\mathcal{H}$, so $G_{k}$ is holomorphic on $\mathcal{H}$ and its terms may be rearranged.

Check that $$
G_{k}(\gamma \tau) = (c\tau+d)^{k}G_{k}(\tau)
$$
So that it is weakly modular.
Also, $G_{k}(\tau)$ is bounded as $\mathrm{Im}(\tau)$ goes to $\infty$. (Refer Diamond Shurman Ex 1.1.4 for a proof)

## Fourier series for $G_{k}$
We have the identities $$
\frac{1}{\tau} + \sum_{d=1}^{\infty}\left( \frac{1}{\tau-d} + \frac{1}{\tau+d}\right) = \pi \cot \pi \tau = \pi i-2\pi i\sum_{m=0}^{\infty}q^{m}
$$
with $q = e^{2\pi i\tau}$.
The first equality follows from the famous taking the derivative of the logarithm of the [[Weierstrass Sine Formula]]. The second equality follows from writing $$\cot = \frac{\cos}{\sin} = i\frac{e^{i\pi \tau} + e^{-i\pi \tau}}{e^{i\pi \tau}-e^{-i\pi \tau}} = -i\frac{e^{2\pi i\tau}+1}{-e^{2\pi i\tau}+1} =i - \frac{2i}{-e^{2\pi i\tau}+1}$$
and then expanding the last term as a geometric progression.

Now differentiating this expression $k-1$ times with respect to $\tau$ gives, $$
\sum_{d\in \mathbb{Z}} \frac{1}{(\tau+d)^{k}} = \frac{(-2\pi i)^{k}}{(k-1)!}\sum_{m=1}^{\infty}m^{k-1}q^{m}, \quad k\ge 2
$$
For even $k > 2$,
$$
\sum_{(c,d)}' \frac{1}{(c\tau+d)^{k}} = \sum_{d\neq 0} \frac{1}{d^{k}} + 2 \sum_{c=1}^{\infty}\left( \sum _{d\in \mathbb{Z}} \frac{1}{(c\tau+d)^{k}}\right)
$$
$$
= 2\zeta(k) + 2 \frac{(2\pi i)^{k}}{(k-1)!}\sum_{c=1}^{\infty}\sum_{m=1}^{\infty}m^{k-1}q^{m}
$$
$$
= 2 \zeta(k) + 2 \frac{(2\pi i)^{k}}{(k-1)!}\sum_{n=1}^{\infty}\sigma_{k-1}(n)q^{n}
$$
where $\sigma_{k-1}(n) := \sum_{m \mid n, m>0} m ^{k-1}$.

We also define $$
E_{k}(\tau) = \frac{G_{k}(\tau)}{2\zeta(k)}
$$
called the **normalised** Eisenstein series.

---
## The case $k=2$

When $k=2$, we have the Eisenstein series $$
G_{2}(\tau) = \sum_{c\in \mathbb{Z}}\sum_{d\in \mathbb{Z}_{c}'} \frac{1}{(c\tau+d)^{2}}
$$
where $\mathbb{Z}_{c}' = \mathbb{Z}\setminus\{ 0 \}$ if $c=0$ or $\mathbb{Z}$ otherwise.

This series converges only conditionally, and so the terms cannot be rearranged as we did for the case $k>2$.
But the way we have written the sum, we can still deduce using almost the same argument as before that $$
G_{2}(\tau) = 2\zeta(2)-8\pi^{2}\sum_{n=1}^{\infty}\sigma(n)q^{n}
$$
with $\sigma(n):= \sum_{d|n,\ d>0}d$

Because $G_{2}$ is only conditionally convergent, it is not weakly modular.

>[!note] Proposition
> $(G_{2}[\gamma]_2)(\tau) = G_{2}(\tau)-\frac{2\pi ic}{c\tau+d}$ for $\gamma \in \mathrm{SL_{2}}(\mathbb{Z})$.

>[!tldr] Proof
> First show this for the generators of $\mathrm{SL}_2(\mathbb{Z})$ and then show that if it holds for $\gamma,\gamma'$ then it holds for $\gamma \gamma'$ as well.


>[!note] Proposition
> For any positive integer $N$, if $$G_{2,N}(\tau) = G_{2}(\tau)-NG_{2}(N\tau)$$ then $G_{2,N}(\tau)\in \mathcal{M}_{2}(\Gamma_{0}(N))$.



---
# References:
[[Modular Forms]]
[[Weierstrass Sine Formula]]