04-25-24 10:54
Tags: 
#Note 
#AlsoSee : [[Properties of Morphisms preserved under Base Change]], [[Properties of Morphisms preserved under Composition]]

---
>[!tip] Idea
> For schemes and varities, the idea of Hausdorffness doesn't work since the [[Zariski Topology]] is extremely coarse. In particular, in an irreducible scheme, every two open sets intersect non trivially. So we are as far from Hausdorffness as we can be. The correct notion of Hausdorffness for Algebraic Geometry is Separatedness. It is motivated by the following proposition from Topology:

>[!note] Proposition
> $X$ is a Hausdorff topological space iff the diagonal map $\Delta : X \to X \times X$ is closed.

--- 
>[!info] Separated Schemes
> Let $X$ be a scheme. Then we have a diagonal map $\Delta : X \to X \times X$ defined by applying the universal property of the product on two copies of the map $id : X \to X$. We say that $X$ is **separated** iff $\Delta$ is a closed immersion. (cf. [[Closed Immersions]])

**INSERT DIAGRAM**
```tikz 
\usepackage{quiver}
\begin{document} 
\begin{tikzcd} 
X \\ & {X\times X} & X \\ & X \arrow["\Delta", dashed, from=1-1, to=2-2] \arrow["id"{description}, curve={height=-12pt}, from=1-1, to=2-3] \arrow["id"{description}, curve={height=12pt}, from=1-1, to=3-2] \arrow["{p_2}", from=2-2, to=2-3] \arrow["{p_1}"', from=2-2, to=3-2]
\end{tikzcd}
\end{document} 
```

---

But Grothendieck's Ideology was to study _relative_ properties of schemes, and not properties of schemes themselves. To this end, we define 

>[!info] Separated Morphisms
> Let $f : X\to S$ be a morphism of schemes. Then we have the relative diagonal map $\Delta_{X/S} : X \to X \times_{S} X$ defined now by the universal property of the fiber product, applied to two copies of the map $id : X \to X$. We say that $f$ is separated iff $\Delta_{X /S}$ is a closed immersion.

**INSERT DIAGRAM**


---
# References:
[[Closed Immersions]]