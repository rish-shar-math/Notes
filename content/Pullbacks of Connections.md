01-25-05 17:19
Tags: 
#Note 
#AlsoSee : [[Connections]], [[Local View of Connections]], [[Connection Matrices]]

---
Let $f : M \to N$ be a smooth map. Then we can pull back a vector bundle $E$ over $N$ to get a vector bundle $f^{*}E$ over $M$.
Suppose we have a connection $\nabla$ on $E$. We can define a connection $f^{*}\nabla$ on $f^{*}E$ as follows.

Let $X\in \mathfrak{X}(M)$ be a vector field and $s \in \Gamma(E)$. Then $$
f^{*}\nabla_{X}(f^{*}(s)) := f^{*}(\nabla_{df(X)}(s))
$$ This actually translates to $$
f^{*}\nabla_{X}(f^{*}(s))(x) := \nabla_{df(X_{x})}(s)
$$
Note that $df(X)$ is the pushforward of the vector field $X$ onto $N$. But in general this might not give a vector field on $N$ since it can put two distinct vectors at the same point. But luckily from our discussion about the [[Local View of Connections]], we can make sense of the term $\nabla_{df(X_{x})}(s)$ and define that as the value of the pull back connection at the pull back of $s$ at point $x$.

We can extend this definition to all sections of $f^{*}E$ such that it satisfies the Leibniz rule by simply defining it that way. In particular, $$
f^{*}\nabla_{X}(g\cdot f^{*}(s)) := (f^{*}\nabla)_{X}(f^{*}(s))\cdot g + L_{X}(g)\cdot f^{*}(s)
$$
Then note that since any section of $f^{*}E$ can be written as a $C^{\infty}(M)$ linear combination of pullbacks of sections of $E$, we can define $f^{*}\nabla$ for all sections on $f^{*}E$.

This defines a connection since $f^{*}\nabla$ is a bilinear map since $\nabla$ is and it satisfies the Leibniz rule(Exercise).  

Therefore we have
>[!note] Proposition 1
>There exists a unique pullback connection $f^{*}\nabla$ on $f^{*}E$ such that $$
f^{*}\nabla_{X}(f^{*}(s)) = f^{*}(\nabla_{df(X)})(s)
$$

From the dual point of view, we can rewrite this as
>[!note] Proposition 2
>There exists a unique pullback connection $d_{f^{*}\nabla}$ on $f^{*}E$ such that $$
d_{f^{*}\nabla}(f^{*}(s)) = f^{*}(d_{\nabla}(s)) \quad \forall s \in \Gamma(E)
$$

---

We can describe the pull back very easily using the local [[Connection Matrices]].
First fix a frame $e$ for $E$ over an open subset $U$ of $N$. Then there is a connection matrix $\omega$ that describes $\nabla$ over $U$. Now $f^{*}e$ is a frame of $f^{*}E$ over $f^{-1}(U) \subset M$.
Then we claim that the connection described on $f^{*}E|_{f ^{-1}(U)}$ is the one described by the matrix $f^{*}\omega$.

Note that this connection satisfies the property stated in proposition 2 above (_Exercise_).
Therefore it is the unique connection satisfying that property. Therefore the definition of this connection does not depend on our choice of frame $e$ in the beginning. Also if we have two opens $U,U'$ of $N$, then the two pullbacks agree on the intersection $f^{-1}(U \cap U')$ because of uniqueness. Therefore we get a well defined pullback connection which we can describe using the local connection matrices. :)


---
# References:
1. [[Connections]]
2. [[Connection Matrices]]