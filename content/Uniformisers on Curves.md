03-25-30 21:18
Tags: 
#Note 
#AlsoSee : [[Algebraic Curves]], [[DVR]]

---
# Definition
Given an algebraic curve $C$ over a field $K$, and $P \in C$ a smooth point, we get a valuation $$
\mathrm{ord}_{P} : \bar{K}[C] \to \mathbb{Z} \cup \{ \infty \}
$$
given by $\mathrm{ord}_{P}(f) = \mathrm{sup}\{ d \in \mathbb{Z} : f \in \mathfrak{m}_{P}^{d} \}$. Using $$
\mathrm{ord}_{P}\left( \frac{f}{g} \right) := \mathrm{ord}_{P}(f) - \mathrm{ord}_{P}(g)
$$
we get a valuation $\mathrm{ord}_{P} : \bar{K}(C) \to \mathbb{Z} \cup \{ \infty \}$.

A **uniformiser** is any element $t \in \mathfrak{m}_{P} \setminus \mathfrak{m}^{2}_{P}$. 

In fact if $P \in C(K)$, which means $P$ is defined over $K$, we can find uniformisers $t \in K(C)$.

---
# Properties

Uniformisers allow us to study finite separable subextensions of $K(C)$ and vice-versa.
>[!note] Proposition
>Let $C$ be a curve defined over a perfect field $K$. Let $t \in K(C)$ be a uniformizer at a smooth point $P$, then $K(C)$ is a finite separable extension of $K(t)$.

>[!tldr] Proof
> $K(C)$ is already a finite algebraic extension of $K(t)$ since $K(C)$ is finitely generated over $K$, has transcendence degree 1 over $K$, and $t \notin K$. 
> Now take any $x \in K(C)$, we claim $x$ is separable over $K(t)$.
> If $\mathrm{char}(K) = 0$ then we are done since any polynomial over a field of characteristic $0$ field is separable (since $f' \neq 0$ if $f \neq 0$). 
> 
> For $\mathrm{char}(K) = p$ case, let $\Phi(X,T) \in K[X,T]$ be a polynomial such that $\Phi(X,t)$ be the minimal polynomial of $x$ over $K(t)$.
> If $\Phi$ contains a term $a_{ij}T^{i}X^{j}$ such that $j \neq 0 \ (\text{mod } p)$, then $\partial \Phi/\partial X$ will not be identically zero and we will have separability.
> 
> If not, then $\Phi(X,T) = \Psi(X^{p},T)$ for some polynomial $\Psi$ in $K[X,T]$. We can write each $a_{ij} = b_{ij}^{p}$ for some $b_{ij}\in K$ since $K$ is perfect. Then we get $$\Phi(X,T) = \sum_{k=0}^{p-1}\left( \sum_{i,j}b_{ij}^{p}X^{pj}T^{pi} \right)T^{k}=\sum_{k=0}^{p-1}\psi_{k}(X,T)^{p}T^{k}$$
> Now, $\Phi(x,t) = 0 = \sum_{k=0}^{p-1}\psi_{k}(x,t)^{p}t^{k}$. But then $$\mathrm{ord}_{P}(\psi_{k}(x,t)^{p}t^{k})= p \ \mathrm{ord}_{P}(\psi_{k}(x,t)) + k = k \ (\text{mod } p)$$
> So, each valuation $\mathrm{ord}_{P}(\psi_{k}(x,t))$ is distinct. Therefore, each one of these terms must vanish $$\psi_{k}(x,t) = 0$$. But at least one of the $\psi_{k}'s$ involve $X$, and so this contradicts the minimality of $\Phi$.

---
# References:
[[Algebraic Curves]]
[[DVR]]