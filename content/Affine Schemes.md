03-25-27 19:53
Tags: 
#AlsoSee : [[Scheme Theory]], [[Spectrum of a Ring]]
#Note 

---
Affine Schemes are generalizations of affine varieties. They were introduced by Grothendieck in 1960 in his treatise Elementes de geometrie algebrique (EGA). The idea is to extend the realm of objects we can do geometry on. We know that the category of Affine Varieties is the opposite category of finitely generated reduced $k-$algebras, but this category is too restrictive. Grothendieck's idea allowed him to extend this category to that of all commutative rings which entails associating geometric spaces to any commutative ring $R$ with unity. (More information in [[Scheme Theory]].)

From now on, all our rings are commutative with 1. 
We take the [[Spectrum of a Ring]] $R$, this is a topological space. But to do geometry, we need a sheaf of functions on it as well. 

This is reminiscent of the fact that if I look at a topological space $M$, all functions I consider are continuous, and indeed, that is all the geometric information I have about the space since the topology is the only structure we have on the space. 

But I can put a smooth structure on it in the sense of real manifolds, and now the functions I consider are all smooth, and indeed encode all the data of the smooth structure on the manifold. So the data of the sheaf of functions, $C^{\infty}_{M}$, is the same as the geometric data on $M$.

Similary, putting a complex structure on $M$, the data of $C_{M}^{hol}$, the sheaf of holomorphic functions on $M$, encodes all geometric data on $M$.

In the same vein, the sheaf of regular functions $\mathcal{O}_{X}$ on an affine variety or an affine scheme, will serve as the geometric data.
# Construction

The idea for this is straightforward. Of course we want the ring of global functions on $X = \mathrm{Spec}(R)$ to be equal to $R$ itself. For the distinguished opens $X_{f}$, we want to associate $R_{f}$.

To motivate this, note that we know for an affine variety $X$ with ring of functions $R = k[x_{1},\dots,x_{n}]/I$,  the ring of regular functions on the distinguished open $X_{f}$ is given by the localisation $R_{f}$.  Another reason is that $X_{f}$ is homeomorphic to $\mathrm{Spec}(R_{f})$, as we saw in [[Spectrum of a Ring]], so it makes sense to associate $R_{f}$ to it.

Now we need to check that this indeed defines a sheaf on $X$.

First check that for $X_{g} \subset X_{f}$, we have $V(f) \subset V(g)$ which implies $g \in \sqrt{ (f) }$, which gives $g ^{n} = af$ for some $a \in R$, therefore we get the natural restriction map $R_{f} \to R_{g}$ sending $$\frac{r}{f^{k}} \mapsto r \cdot\left( \frac{a}{g^{n}} \right)^{k}$$
Note that this doesn't depend on the particular relation we took betwen $g,f$. In other words if I also have $g^{m}=bf$, then I get $$
\frac{r}{f^{k}} \mapsto r\cdot \left( \frac{b}{g^{m}} \right)^{k}
$$
But $\frac{b}{g^{m}} = \frac{a}{g^{n}} = \frac{1}{f}$ in $R_{g}$, so the maps are the same. 

Now if $X_{h} \subset X_{g} \subset X_{f}$, we have $V(f) \subset V(g)\subset V(h)$, giving relations $g ^{n} = af$ and $h^{m} = bg$, and giving maps $R_{f} \to R_{g} \to R_{h}$ sending $$
\frac{r}{f^{k}} \mapsto \frac{ra^{k}}{g^{nk}} \mapsto \frac{ra^{k}b^{nk}}{h^{mnk}}
$$
The resulting map is the same as we would get from the relation $h^{mn} = b^{n}af$.
So the restriction maps commute, this makes it a presheaf.

To make it a sheaf, we need 
>[!note] Lemma
> Suppose $X_{f} = \bigcup_{\alpha\in S}X_{f_{\alpha}}$. If $g \in R_{f}$ has image 0 in all rings $R_{f_{\alpha}}$, then $g = 0$.

>[!tldr] Proof
> We know $g$ goes to $0$ in all $R_{f_{\alpha}}$, so $g$ goes to 0 in all local rings $R_{\mathfrak{p}}$ for all primes $\mathfrak{p}$.
> But being 0 is a local property, so $g = 0$ in $R_{f}$.

>[!note] Lemma
> Suppose $X_{f} = \bigcup_{\alpha \in S} X_{f_{\alpha}}$. Suppose $g_{\alpha} \in R_{f_{\alpha}}$, such that $g_{\alpha}$ and $g_{\beta}$ coincide in $R_{f_{\alpha}f_{\beta}}$. Then there is a gluing $g \in R_{f}$, such that $g = g_{\alpha}$ in $R_{f_{\alpha}}$ for all $\alpha$.

>[!tldr] Proof
> Enough to do it when $f = 1$, because otherwise can replace $R_{f}$ with $R$.
> Since $X$ is quasi compact, there are finitely many $f_{i}'s$ such that $$X = \bigcup_{i=1}^{n}X_{f_{i}}$$
> The open cover condition is equivalent to saying that $R = (f_{1},\dots,f_{n})$. 
> We can restrict our attention then to just the $g_{i}'s$. Since $g_{i}$ and $g_{\alpha}$ agree on $X_{f_{i}f_{\alpha}}$, and so by the previous lemma, the $g$ we obtains from gluing the $g_{i}'s$ will also restrict to $g_{\alpha}$ for all $\alpha$.
> 
> $g_{i} \in R_{f_{i}}$ implies that $g_{i} = \frac{b_{i}}{f_{i}^{n_{i}}}$ for some $n_{i} \in \mathbb{N}$ and $b_{i} \in R$. Choose $N = \mathrm{max}(n_{i})$. We also replace $b_{i}$ with $b_{i}f_{i}^{N-n_{i}}$, so that $g = \frac{b_{i}}{f_{i}^{N}}$.
> Also note $g_{j} = g_{i}$ in $R_{f_{i}f_{j}}$, which means there exists an $m_{ij} \in \mathbb{N}$ such that $$(f_{i}f_{j})^{m_{ij}}(b_{i}f_{j}^{N}-b_{j}f_{i}^{N}) = 0$$
> Define $M = \mathrm{max}(m_{ij})$. Now define $P := M +N$ so that $g_{i} = \frac{b_{i}'}{f_{i}^{P}}$. Where we define $b_{i}' := b_{i}f_{i}^{M}$. Note that $b_{i}'f_{j}^{P} = b_{i}f_{i}^{M}f_{j}^{P} = (f_{i}f_{j})^{M}(b_{i}f_j^{N}) = (f_{i}f_{j})^{M}(b_{j}f_{i}^{N}) = b_{j}'f_{i}^{P}$.
> Then note that $(f_i^{P} : i = 1,\dots,n) = R$ as well since its radical is equal to $(f_{i} : i = 1,\dots,n) = R$, and any ideal whose radical is $R$, must be $R$.
> So there are $h_{i} \in R$ such that $\sum_{i} h_{i}f_{i}^{P} = 1$
> We define $g := \sum b_{i}'h_{i}$ and claim that this is the $g$ that works.
> $$f_{j}^{P}g = \sum_{i}f_{j}^{P}b_{i}'h_{i} = \sum_{i}b_{j}'f_{i}^{P}h_{i} = b_{j}'$$
> So $g$ maps to $g_{j}$ in $R_{f_{j}}$ as desired.
> 

# Examples
1. For a field $k$, $\mathrm{Spec}(k)$ is a single point as a topological space, but with $k$ as the ring of functions at that point.
2. $\mathrm{Spec}(\mathbb{Z})$ is a scheme with one point for each non zero prime, and a[[Generic Points | generic point]] corresponding to the prime ideal $(0)$. 
3. $\mathrm{Spec}(\mathbb{C}[x])$ is a scheme with one point corresponding to each maximal ideal, these are the [[Closed Points|closed points]]. In addition, it also has a generic point $(0)$. 
4. $\mathrm{Spec}(\mathbb{R}[x])$ is a scheme with one closed point corresponding to each real number, one closed point for each pair of complex conjugates, and one generic point $(0)$.
5. $\mathrm{Spec}(\mathbb{Z}[x])$. Prime ideals of $\mathbb{Z}[x]$ look like $(0), (p),(p,f(x)),(f(x))$ where $p$ is a prime in $\mathbb{Z}$ and $f(x)$ is an irreducible polynomial in $\mathbb{Z}[x]$. The points $(p,f(x))$ are closed since the ideals are maximal. All other points are generic. A picture is attached to explain this better. (Source : The Red Book of Varieties and Schemes, Mumford) ![[Pasted image 20250403191405.png]]
   The vertical lines correspond to the closed subsets $V((p))$, and hence also to the generic points $(p)$, indicated as squiggly messes near the tops of the lines. The horizontal curves correspond to the closed subsets $V((f(x)))$, hence also to the generic points $(f(x))$. It is worth noting that in the case of $(x^{2}+1)$, there is only a single point of intersection with $V((3))$ and $V((7))$. In general, this holds for any $V((p))$ with $p$ a prime of the form $4k+3$. This corresponds to the fact that in $\mathbb{Z}_{p}[X]$, $(X^{2}+1)$ splits into two polynomials iff $-1$ is a square modulo $p$ iff $p=1 \ (\text{mod } 4)$ of $p=2$. In the case $p=2$, we get $X^{2}+1 = (X+1)^{2}$ and so the point $(2,X+1)$ is shown as a point of double intersection. This also directly corresponds to the ramification behaviour of primes in $\mathbb{Z}[i]$. Primes of the form $3 \ (\text{mod } 4)$ are inert with inertial degree 2, so there is one point of intersection with residue field $\mathbb{F}_{p^{2}}$. Primes of the form $1 \ (\text{mod } 4)$ split completely, so they give two points with inertial degrees 1 each. $2$ ramifies, so gives a tangency point with residue field $\mathbb{F}_{2}$.

# Maps between Affine Schemes

See [[Schemes#Morphism of Schemes]].
# Equivalent Categories
>[!note] Proposition
> The category of Affine Schemes (denoted **Aff**) is the opposite category to the category of Commutative Rings with unit (denoted **CRing**).

>[!tldr] Proof
> Let $f : \mathrm{Spec}(R) \to \mathrm{Spec}(S)$ be a morphism of schemes. This comes with a map of sheaves $f^{\#}:\mathcal{O}_{\mathrm{Spec}(S)} \to \mathcal{O}_{\mathrm{Spec}(R)}$. First notice that the map $f^{\#}$ is completely determined by $\phi := f^{\#}(\mathrm{Spec}(S)) : S \to R$. This is because the map of sheaves is compatible with restriction, $f^{\#}(\mathrm{Spec}(S)_{f}) : S_{f} \to R_{\phi(f)}$ which is uniquely induced from $\phi$ just using the [[Universal Property of Localisation]].  But determining the map on basic open sets determines the map everywhere using the sheaf gluing property. 
> Now I also claim that the map $\phi$ completely determines the topological map $f$. Take $\mathfrak{p} \in \mathrm{Spec}(R)$. Define $\mathfrak{q} = f(\mathfrak{p})$. In the definition for a morphism of schemes, we required that the map $f^{\#}_{\mathfrak{p}} : \mathcal{O}_{\mathrm{Spec}(S),\mathfrak{q}} \to \mathcal{O}_{\mathrm{Spec}(R),\mathfrak{p}}$ on stalks pulls the maximal ideal back to a maximal ideal. In other words, the map $f^{\#}_{\mathfrak{p}} : S_{\mathfrak{q}} \to R_{\mathfrak{p}}$ pulls back $\mathfrak{p}$ to $\mathfrak{q}$.
> But the map is compatible with the map $\phi : S \to R$, therefore, $\phi^{-1}(\mathfrak{p}) = \mathfrak{q}$. Therefore we get that the map $f$ is the induced map on schemes obtained from $\phi$, i.e., $\mathrm{Spec}(\phi)$.
> 
> Therefore we have the obvious functor $\mathrm{Aff} \to \mathrm{CRing}$ given by $X \mapsto \mathcal{O}_{X}(X)$ with $f : X\to Y$ mapping to $f^{\#}(Y)$. This has inverse $\mathrm{Spec}() : \mathrm{Cring} \to \mathrm{Aff}$.

We can generalize this argument to get: 

>[!note] Theorem
> Let $X$ be a scheme and $R$ a ring. To a morphism $f : X \to \mathrm{Spec}(R)$, associate the homomorphism $f_{\mathrm{Spec}(R)}^{\#} : R \to \mathcal{O}_{X}(X)$. This induces a bijection between $\mathrm{Mor}(X,\mathrm{Spec}(R))$ and $\mathrm{Hom}(R,\mathcal{O}_{X}(X))$.

>[!tldr] Proof
> **TODO** (doesn't generalize too easily from the previous argument)

This theorem is what gives us [[Affinisation of Schemes]].

---
# References:
[[Spectrum of a Ring]]
[[Generic Points]]
[[Closed Points]]
[[Universal Property of Localisation]]