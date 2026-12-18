01-25-10 20:21
Tags: 
#Note 
#AlsoSee : [[Cellular Maps]], [[CW Complexes]]

---

>[!note] Theorem
> Every $f : X \to Y$ between CW complexes is homotopic to a cellular map.
> If $f$ is cellular on a subcomplex $A \subset X$, then we can take homotopy relative to $A$.

 For the proof we need some lemmas:
 >[!note] Lemma 1 ("Avoiding 0")
> Let $U \subset \mathbb{R}^{n}$ open and a map $f : U \to \mathbb{R}^{n+k}$ with $k > 0$ such that $f^{-1}(0)$ is compact. Then $\exists \ g : U \to \mathbb{R}^{n+k}$ such that $g^{-1}(0) = \phi$ and a homotopy $$H : U \times I \to \mathbb{R}^{n+k}$$ from $f$ to $g$ such that $H(x,t) = f(x)$ for all $x$ outside a compact subset $K$.

>[!tldr] Proof
> TODO

>[!note] Lemma 2
>Let $X$ be a CW complex and let $f : D^{n} \to X$ s.t. $f(S^{n-1}) \subset X^{(n-1)}$. Then $f$ is homotopic relative $S^{n-1}$ to $h : D^{n}\to X$, such that $\mathrm{im}(h) \subset X^{(n)}$.
> 

>[!tldr] Proof
> $f(D^{n})$ is compact hence it is contained in a finite subcomplex $Z \subset X$. Choose $Z$ as small as possible. If $\mathrm{dim}(Z) = n+k$ with $k \le 0$, we are done. Otherwise let $k \ge 1$. Each $(n+k)$ cell in $Z$ intersects $f(D^{n})$.
> Choose such an open cell $E \cong \mathbb{R}^{n+k}$, denote $U = f^{-1}(E)\subset (D^{\circ})^{n}$. 
> By Lemma 1, find a $g$ defined on $U$ such that $g$ does not hit some point $p \in E$ and $g \simeq f|_{U}$ and the homotopy agrees with $f$ outside some compact $K$.
> We can extend $g$ outside $U$ as just being $f$, denote this by $f_{1} : D^{n} \to Z \setminus\{ p \}$. 
> Compose this with the homotopy $H : Z\setminus\{ p \} \times I \to Z \setminus\{ p \}$ with $$H(x,t) = x \ \forall \ x \in Z\setminus E; \quad H(Z\setminus \{ p \},1) \subset Z\setminus E$$
> So we get $f_{2}\simeq f$ with $f_{2}(D^{n})\subset Z\setminus E$. Do this with all problematic cells.

>[!tldr] Proof of Cellular Approximation Theorem (Sketch)
> Correct $f$ on each $X^{(n)}$ inductively. Let $f_{n-1} : X \to Y$ be the result at the $(n-1)$-th step. For the $n$-th step, we use lemma 2 to "fix" all the problematic $n$-cells and find an $f_{n}' : X^{(n)} \to Y^{(n)}$ homotopic to $f_{n-1}|_{X^{(n)}}$. Now by HEP of $(X,X^{(n)})$ we get that there is a homotopy $H_{n} : X \times I \to Y$ taking $f_{n-1}$ to our new $f_{n}$. 
> This works at each finite level, to deal with infinite CW complexes, make a master homotopy $H$ which glues together $H_{n}$'s by contracting the domain of definition of each $H_{n}$ to the interval $\left[ \frac{1}{2^{n-1}}, \frac{1}{2^{n}} \right]$. Then for each $x \in X$, since it lies in some finite subcomplex, it will have been allocated its right place by a finite time, and then it can just stay there and so we will be able to define $H$ all the way to $1$ in the interval.


>[!note] Corollary
> If $X$ is a CW complex, then $\pi_{n}(X)$ depends only on $X^{(n+1)}$. Also for all $x_{0} \in X^{(n)}$, the map $$\pi_{n}(X^{(n)}, x_{0}) \to \pi_{n}(X,x_{0})$$ is surjective.



---
# References:
[[Cellular Maps]]
[[CW Complexes]]