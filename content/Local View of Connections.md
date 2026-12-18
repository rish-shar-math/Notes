01-25-05 17:26
Tags: 
#Note 
#AlsoSee : [[Connections]], [[Pullbacks of Connections]], [[Connection Matrices]], [[Derivatives of Paths in Vector Bundles]]

---

# Local view of Connections

The dual point of view tells us that the expressions $$
\nabla_{X}(s)(x) \in E_{x}
$$
depends only on $X_{x} \in T_{x}M$ and $s \in \Gamma(E)$.

Indeed, let $v \in T_{x}M$ arbitrary, then we can find a vector field $\vec{v} \in \mathfrak{X}(M)$ with $\vec{v}_{x} = v$.
Then $d_{\nabla}(s)(\vec{v})_{x} \in E_{x}$. This defines a map $$
d_{\nabla}(s)_{x} : T_{x}M \to E_{x}
$$
_Why is this well defined?_
Let $v = 0$ and then $\vec{v} = \sum f_{i}\vec{v_{i}}$ for some $f_{i}\in C ^{\infty}(M)$ and $\vec{v_{i}} \in \mathfrak{X}(M)$ with $f_{i}(x) = 0$ for all $i$. (See [[Section of Vector Bundle with a zero has a special form | Zero Section Lemma]]).
Then $$
d_{\nabla }(s)(\vec{v}) = \sum d_{\nabla}(s)(f_{i}\vec{v_{i}}) = \sum f_{i}d_{\nabla}(s)(\vec{v_{i}})
$$
Therefore we get that $d_{\nabla}(s)(\vec{v})_{x} = 0$ as desired.

# Restricting Connections to open subsets

Given a connection $\nabla$, we know from above that $\nabla_{X}(s)(x) \in E_{x}$ depends only on $X_{x}\in T_{x}M$ and $s \in \Gamma(E)$.
We can do slightly better. It seems pertinent that the behaviour of $s$ should not matter away from $x$ to determine the value of the "differential" at $x$.
So we make a guess that:
>[!note] Proposition
> If $s_{1}|_{U} = s_{2}|_{U}$ for some $U \subset M$, then $\nabla_{X}(s_{1}) = \nabla_{X}(s_{2})$ on $U$.

>[!tldr] Proof
>This is equivalent to demanding that $s|_{U} = 0 \implies \nabla _X(s)= 0$ on $U$.
>Choose an $f \in C^{\infty}(M)$ such that $f$ is 1 outside $U$. Then $s = fs$.
>Therefore, $$\nabla _{X}(s) = \nabla_{X}(fs) = \nabla_{X}(s)f + L_{X}(f)s$$
Now $\nabla_{X}(s)|_{U} = \nabla_{X}(s)|_{U}f$ since $s|_{U} = 0$.
We can choose $f = 0$ on an open set $U' \subset U$. Then we get that $\nabla_{X}(s)|_{U'} = 0$. But we can do so for an open nbhd of every point $x$ in $U$. Therefore we get that $\nabla_{X}(s)|_{U} = 0$.

Therefore we can talk about $\nabla^{U}$ as the restriction of $\nabla$ to $U$.
$$
\nabla^{U} : \mathfrak{X}(U) \times \Gamma(E|_{U})\to \Gamma(E|_{U})
$$
$$
\nabla^{U}(s|_{U}) := \nabla(s)|_{U}
$$
There is a huge abuse of notation here since we can't always extend a local section to a global one. The same problem persists with vector fields since they are sections of the tangent bundle.
But we can save this, recall the value of a connection depends only on $X_{x}$ and the restriction of $s$ to _some_ small nbhd of $x$.
Then we can actually define $$
\nabla_{X}^{U}(s|_{U})(x) = \nabla_{X_{x}}(\widetilde {s|_{U'}})(x)
$$
where we first restrict the section $s$ to an open set $U'$ around $x$ such that we are able to extend that section to the whole of $M$ (this is $\widetilde{s|_{U'}}$). We can do this by simply choosing a partition of unity for the open cover $U \cup (M\setminus  \overline{U'})$, let this be $\eta_{U} + \eta_{U'} = 1$. Then $\eta_{U'}$ is supported outside $U'$, therefore $\eta_{U} = 1$ on $U'$ thus $\widetilde{s|_{U'}} = \eta_{U}s$. Then we can use the previous section's discussion to define the required quantity.

#### Remark: 
Look at [[Derivatives of Paths in Vector Bundles]] to know more about the local behaviour of connections.

---
# References:
[[Connections]]