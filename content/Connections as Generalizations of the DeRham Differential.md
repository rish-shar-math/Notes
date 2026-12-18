01-25-06 11:24
Tags: 
#Note 
#AlsoSee : [[Connections]]

---
We saw in [[Connections]], the dual view of looking at connections via 1-forms instead of vector fields. We can use that to generalise the DeRham differential to get maps between $\Omega^{k}(M,E) \to \Omega^{k+1}(M,E)$ for a vector bundle $E$.

For the dual point of view, we had $$
d_{\nabla} : \Gamma(E) \to \Omega^{1}(M,E)
$$
which sends $s \in \Gamma(E)$ to a one form with coefficients in $E$ such that $$
d_{\nabla}(fs) = fd_{\nabla}(s) + df \otimes s
$$
for any $f \in C^{\infty}(M)$ and $s \in \Gamma(E)$.

Note that $\Gamma(E) = \Omega^{0}(M,E)$, which suggests that $d_{\nabla}$ is infact the first deRham differential for forms with coefficients in $E$.

So we can define $$
d_{\nabla} : \Omega^{k}(M,E) \to \Omega^{k+1}(M,E)
$$
as $d_{\nabla}(\omega_{0}\otimes s) = d\omega_{0} \otimes s + (-1)^{k}\omega_{0}\wedge d_{\nabla}(s)$ for all $s \in \Gamma(E)$ and $\omega_{0} \in \Omega^{k}(M)$. We are using that fact that $\Omega^{k}(M,E) = \Omega^{k}(M) \otimes \Gamma(E)$ (Ref 2).

Keep in mind that this new deRham differential is not unique, but depends on the choice of connection $\nabla$. 

---
# References:
1. [[Connections]]
2. [[Differential Forms with Coefficients in a Vector Bundle]]