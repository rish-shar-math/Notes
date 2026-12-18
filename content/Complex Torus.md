02-25-06 22:20
Tags: 
#Note 
#AlsoSee : [[Elliptic Curves]]

---
>[!info] Complex Torus
> A **Complex Torus** is a quotient of the complex plane by a lattice. (Ref 1)
> $$\mathbb{C}/\Lambda = \{ z + \Lambda : z\in \mathbb{C} \}$$

Algebraically speaking, this is an [[Abelian Group]] inheriting its group structure from the addition on $\mathbb{C}$. 
Geometrically, we can imagine this as gluing together the opposite pairs of sides of the fundamental domain of the lattice $\Lambda$.
(**INSERT PICTURE**)

The realization of the torus as this quotient directly shows that it is a [[Riemann Surface]]. 

---
### Maps between Complex Tori

>[!note] Proposition
>Any holomorphic map between two complex tori is either constant or surjective.

>[!tldr] Proof
> Any map between compact Riemann surfaces is either constant or surjective. This is because if the map is non constant, then applying the [[Open Mapping Theorem]] tells us that the image of this map is open in the codomain but is also compact, hence closed. Now since the codomain is connected, the image has to be the whole set since it is clopen.

>[!note] Proposition 
>Suppose $\varphi : \mathbb{C} /\Lambda \to \mathbb{C} /\Lambda'$ is a holomorphic map between complex tori. Then there exists complex numbers $m,b$ with $m\Lambda \subset \Lambda'$ such that $\varphi(z+\Lambda) = mz+b+\Lambda'$. The map is invertible iff $m\Lambda = \Lambda'$.

>[!tldr] Proof
> **TODO**

>[!note] Proposition
> Suppose $\varphi$ as above, then the following are equivalent:
> 1. $\varphi$ is a group homomorphism.
> 2. $b \in \Lambda'$, so $\varphi(z+\Lambda) = mz+\Lambda'$
> 3. $\varphi(0) = 0$

So, there exists a nonzero holomorphic group homomorphism between $\mathbb{C} /\Lambda$ and $\mathbb{C} /\Lambda'$ iff there exists a complex number $m$ such that $m\Lambda \subset \Lambda'$. In addition, there exists a holomorphic group isomorphism iff there exists an $m \in \mathbb{C}$ such that $m\Lambda=\Lambda'$.


---
# References:
1. [[Lattices in C]]
2. [[Riemann Surface]]
3. 