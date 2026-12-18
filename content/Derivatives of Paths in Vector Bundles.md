01-25-06 13:03
Tags: 
#Note 
#AlsoSee : [[Connections]], [[Pullbacks of Connections]], [[Local View of Connections]], [[Parallel Transport]]

---
Let $E$ be a rank $r$ vector bundle over $M$, and $\nabla$ be a connection on $E$. Let $\gamma: I \to M$ be a path where $I \subset \mathbb{R}$ is the unit interval.

>[!info] 
>A __path in $E$ above $\gamma$__ is any path $u : I \to E$ such that $u_{p} \in E_{\gamma(p)}$ for any $p \in I$.

Note that such a $u$ is actually a section of the pullback of $E$ along $\gamma$ : $u \in \Gamma(\gamma^{*}E)$.

We define the $\nabla$-derivative of $u$:
>[!info] 
>The $\nabla$-derivative of a path $u : I \to E$ above $\gamma$ is defined as $$\frac{\nabla u}{dt} := \nabla_{\frac{d}{dt}}^{\gamma}(u) : I \to E$$
where $\nabla^{ \gamma} = \gamma^{*}\nabla$ as in [[Pullbacks of Connections]].

These also pop up when trying to understand how much the connection around a point $x$ depends on $X,s$. We already saw in [[Local View of Connections]], that this depends only on $X_{x}$ and the behaviour of $s$ restricted to some open nbhd of $x$. But we can do better.
Let $s = \sum_{i}s_{i}e_{i}$ , then $$
\nabla_{X}(s)(x) = \sum_{i}(L_{X}(s_{i})(x)e_{i}(x) + s_{i}(x)\nabla_{X}(e_{i})(x))
$$$$
= \sum_{i}\left( L_{X}(s_{i})(x)e_{i}(x) + s_{i}(x)\sum_{j}\omega_{i}^{j}(X_{x})e_{j}(x) \right)
$$
$$
=\sum_{i}\left( L_{X}(s_{i})(x) + \sum_{j}s_{j}(x)\omega_{j}^{i}(X_{x})\right)e_{i}(x)
$$$$
= \sum_{i}\left( ds_{i}(X_{x}) + \sum_{j}s_{j}(x)\omega^{i}_{j}(X_{x}) \right)e_{i}(x) 
$$
This suggests that the expression really only depends on the behaviour of $s$ along a path which has tangent $X_{x}$ at the point $x$. Indeed, if we take $\gamma(t)$ a path passing through $x$ at time $t$ with derivative $X_{x}$, we get:
$$
\nabla_{X}(s)(\gamma(t)) = \sum_{i}\left( \frac{d(s_{i}\circ  \gamma)}{dt}(t) + \sum_{j}(s_{j}\circ \gamma)(t) \omega^{i}_{j}\left( \frac{d\gamma}{dt}(t) \right) \right)e_{i}(\gamma(t) )
$$
In other words, this only depends on the pull back $u(t) := s(\gamma(t)) = \sum s_{i}(\gamma(t))e_{i}(\gamma(t))$. In fact, we can do the same thing for any path above $\gamma$, not just a pull back. 
Just note that $$
\nabla_{X}(s)(\gamma(t)) = d_{\nabla}(s)(X)(\gamma(t)) = \gamma^{*}d_{\nabla}(s)(X) = d_{\gamma^{*}\nabla}(\gamma^{*}s)\left( \frac{d}{dt} \right)
$$
So in general, $u(t) := \sum u_{i}(t)e_{i}(\gamma(t))$ and we get $$
\frac{\nabla u}{dt}(t) = \nabla^{\gamma}_{\frac{d}{dt}}(u)(t) = \gamma^{*}\nabla_{\frac{d}{dt}}\left( \sum_{i}u_{i}e_{i}(\gamma(t)) \right)(t) = d_{\gamma^{*}\nabla}\left( \sum u_{i}e_{i}(\gamma(t)) \right)\left( \frac{d}{dt} \right)
$$$$
= \sum_{i}\left( \frac{du_{i}}{dt}(t) + \sum_{j}(u_{j})(t) \omega^{i}_{j}\left( \frac{d \gamma}{dt}(t) \right) \right)e_{i}(\gamma(t))
$$
This implies $$
\frac{\nabla u}{dt} = \sum_{i}\left( \frac{du_{i}}{dt} + \sum_{j}u_{j}\omega^{i}_{j}\left( \frac{d \gamma}{dt} \right) \right)\gamma^{*}(e_{i})
$$
---
# References:
[[Connections]]
[[Pullbacks of Connections]]
[[Local View of Connections]]