03-25-25 20:32
Tags: 
#Note 
#AlsoSee 

---
#### The Idea

The motivation for scheme theory comes from classical algebraic geometry, which consists of studying polynomial equations over a (usually algebraically closed) field $k$. In the classical theory, we can look at affine varieties, which are spaces cut out by sets of polynomials in the affine space $\mathbb{A}^{n}$ (for a definition, look at [[Affine Varieties]]), and study their properties. General varieties can be defined by glueing such affine varieties together, so locally a variety looks like an affine variety. 
This is reminiscent of the idea used to define manifolds, which locally are diffeomorphic to an open ball in some euclidean space $\mathbb{R}^{n}$. 

One crucial thing to note is that, affine varieties are completely determined by their ring of global regular functions, also called the **coordinate ring**. This is because if the variety is given by $V(I) \subset \mathbb{A}^{n}$ where $I$ is an ideal of $k[x_{1},x_{2},\dots,x_{n}]$, then the coordinate ring is $k[x_{1},x_{2},\dots,x_{n}]/I$. Also, given a finitely generated $k-$algebra that is reduced, we can recover the affine variety whose coordinate ring is that algebra. 
In category theory terms, we say that the category of __affine varieties__ is the opposite category of the category of __finitely generated reduced $k-$algebras__.

But of course focussing only on algebraically closed fields is very restrictive. Being a number theorist, I am naturally interested in polynomials over $\mathbb{Q}$ (or $\mathbb{Z}$). These are not algebraically closed (or even fields in case of $\mathbb{Z}$!).

So a more general theory is needed to include these cases, and that is the theory of schemes: a way to define geometric spaces whose "coordinate ring" is not a polynomial ring over a field, it might not even be a polynomial ring at all! 
So the idea of considering general rings, and constructing geometric spaces (**Spec**) out of them was introduced by Grothendieck.

I do not know the entire history of how this subject developed, but I definitely want to know more about it. It will surely help understand the motivation behind the theory and help us appreciate it more. 

What I *can* motivate is why the Spec construction was chosen, as follows.

Suppose perhaps I want to extend the idea of the affine line $\mathbb{A}^{1}$ to the field of reals, how would I go about it? Over the complex numbers, we had the Hilbert Nullstellensatz which said that the maximal ideals of $\mathbb{C}[x]$ are in one to one correspondence with points in $\mathbb{C}$. So I could identify $\mathbb{A}^{1}_{\mathbb{C}}$ with $\mathrm{MaxSpec}(\mathbb{C}[x])$. If I want a similar result to hold in the case of reals, I would need to identify $\mathbb{A}^{1}_{\mathbb{R}}$ with $\mathrm{MaxSpec}(\mathbb{R}[x])$. 
The maximal ideals of $\mathbb{R}[x]$ are of the form $(x-\alpha)$ and $(x ^{2} + \beta)$ where $\beta > 0$. Therefore, the picture of $\mathrm{MaxSpec}(\mathbb{R}[x])$ that we can draw will look like the complex plane folded onto itself along the real axis. 

Similarly, $\mathrm{MaxSpec}(\mathbb{Q}[x])$ will look like $\bar{\mathbb{Q}}$ quotiented out by the action of the Galois group $\mathrm{Gal}(\bar{\mathbb{Q}}/\mathbb{Q})$.

But the problem with such constructions is that, once we start defining morphisms between spaces, we will see that on the level of coordinate rings, the morphisms must correspond to pullbacks of maximal ideals. 
For example, $\mathrm{MaxSpec}(\mathbb{C}[x]) \rightarrow \mathrm{MaxSpec}(\mathbb{R}[x])$ which sends a point $(x-\alpha)$ to $(x-\alpha)$ if $\alpha \in \mathbb{R}$, and to $(x^{2} +|\alpha|^{2})$ if not, is the map induced from the map of rings $\mathbb{R}[x] \hookrightarrow \mathbb{C}[x]$, by taking preimages of ideals. 
But in general, a maximal ideal may not pull back to a maximal ideal. For example $\mathbb{Z} \hookrightarrow \mathbb{Q}$. 
So to fix this, we take the $\mathrm{Spec}$ rather than $\mathrm{MaxSpec}$.

Again, this is a very basic level of explanation of the subject coming from a very basic level of understanding of it. I will improve this expositum later as I learn more.

---
# References:
[[Affine Varieties]]