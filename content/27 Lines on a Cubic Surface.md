12-24-21 22:50
Tags: 
#Note 
#AlsoSee : [[Existence of a Line on a Cubic Surface]], [[Cross Section of a Cubic Surface along a Plane]]

---
>[!info] Cubic Surface
>A cubic surface is a smooth 2-dimensional projective variety of the form $$X = Z_{\mathrm{proj}}(f) \subset \mathbb{P}^{3}$$ where $f \in k[x_{0},\dots,x_{3}]$ is a cubic homogeneous polynomial.

>[!note] Theorem
> There are exactly 27 lines on a cubic surface $X$. 

>[!tldr] Proof
>The proof is divided into ?? parts:
>1. [[Existence of a Line on a Cubic Surface]]
>2. Looking at the [[Cross Section of a Cubic Surface along a Plane]]
>3. Constructing a morphism from $\varphi : X \to \mathbb{P}^{1}$ using the line we found on $X$ in step 1. 
>4. For this morphism, there are exactly 5 distinct points $P \in \mathbb{P}^{1}$ such that the fibers above them are singular conics. 
>5. Use Step 4 to find 11 lines on $X$
>6. Repeat step 4 with the new lines to find 6 more lines. 
>7. Finish with the last 10 lines (somehow)

### Step 3:
Let $L\subset X$ be a line on $X$ by step 1. Choose a line $\mathbb{P}^{1}\subset \mathbb{P}^{3}$ such that it is not contained in $X$ and so that $L$ and $\mathbb{P}^{1}$ do not lie in the same plane. Then we can define a map $$
\varphi : X \setminus L \to \mathbb{P}^{1}
	$$ which sends a point $P \in X \setminus L$ to the point on $\mathbb{P}^{1}$ obtained by intersecting $\mathbb{P}^{1}$ with the plane spanned by $L$ and $P$. This is a morphism.  Make a projective transform to send $L$ to $Z(x_{2},x_{3})$ and $\mathbb{P}^{1} = Z(x_{0},x_{1})$. Then $f = x_{2}g(x) + x_{3}h(x)$ where $g,h \in k[x_{0},x_{1},x_{2},x_{3}]$ both homogeneous of degree 2. Now note that $$
\varphi : X \setminus L \to \mathbb{P}^{1}, \quad (a_{0}:a_{1}:a_{2}:a_{3}) \mapsto (a_{2}:a_{3}) = (-h(a):g(a))
$$
This extends to a morphism on $X$, since $g,h$ cannot both vanish for any $a \in X$ which is of the form $(a_{1}:a_{2}:0:0)$. Suppose they did, then $g(x) = x_{2}g_{2}(x) + x_{3}g_{3}(x)$ and same for $h$. Then $$
f(x) = x_{2}^{2}g_{2} + x_{2}x_{3}g_{3} + \dots
$$
This gives $\frac{ \partial f }{ \partial x_{i} } = 0$ for all $i$. Contradicting smoothness of $X$.

### Step 4:
Look at the fibers of $\varphi$. These are exactly $L$ removed from the intersection of $X$ with planes $H$ containing $L$. This intersection is either a smooth conic or a union of two distinct lines (see [[Cross Section of a Cubic Surface along a Plane]]). So it is either a smooth or singular conic.

>[!note] Proposition 1
>There are exactly 5 distinct points $P \in \mathbb{P}^{1}$ such that $\varphi^{-1}(P)$ is a singular conic.

>[!tldr] Proof
>A conic is a projective curve of the form $X = Z_{\mathrm{proj}}(f)$ with $f \in k[x_{0},x_{1},x_{2}]$ a homogeneous polynomial of degree 2 and not the square of a linear polynomial. We can write $f = \sum_{i,j}a_{i,j}x_{i}x_{j}$ with $a_{i,j} = a_{j,i}$. Then $X$ is singular iff the matrix $$\begin{pmatrix}\sum_{j} x_{j}a_{0j}  & \sum_{j}x_{j}a_{1j}  & \sum_{j}x_{j}a_{2j}\end{pmatrix}$$
>is zero for some $x_{0},x_{1},x_{2}$ (since all partial derivatives vanishing implies polynomial vanishes for homogeneous polys). 
>This is the same as $\det A = 0$ where $A = (a_{i,j})_{i,j}$. 
>
>Now let $L \subset X$ be a line on a cubic. Use coordinates such that $L = Z(x_{2},x_{3})$. Then $f$, that is the defining poly of $X$, does not contain any degree 3 monomials consisting of only $x_{0},x_{1}$.
>Then $$f(x) = a_{00}x_{0}^{2} + 2a_{01}x_{0}x_{1} + a_{11}x_{1}^{2} + 2a_{02}x_{0} + 2a_{12}x_{1} + a_{22}$$
>where $a_{ij} \in k[x_{2},x_{3}]$ are homogenous of suitable degrees. 
>The planes containing $L$ are of the form $H_{(\lambda: \mu)} = Z( \lambda x_{2}+ \mu x_{3})$. for $(\lambda : \mu) \in \mathbb{P}^{1}$
>
>Let $\mu = 1$ for now. Then $X \cap H_{( \lambda : 1)}$ is defined by $$f(x_{0},x_{1},x_{2},-\lambda x_{2}) = x_{2} \{ a_{00}(1,-\lambda)x_{0}^{2} + 2a_{01}(1,-\lambda)x_{0}x_{1} + \dots \}$$
>Therefore $q_{\lambda}(x_{0},x_{1},x_{2}) = f(x_{0},x_{1},x_{2},-\lambda x_{2})/x_{2}$ defines a conic in $H_{(\lambda:1)}$. This is singular iff $\det \{a_{ij}(1,-\lambda)\}_{i,j} = 0$. This is a degree 5 equation so has at most 5 distinct roots. Therefore there is a plane $H$ such that its intersection with $X$ is a smooth conic union $L$. Do a projective transform to send this $H$ to $H_{(1:0)}$ while fixing $L$. Then it is indeed enough to look at $\mu=1$. Now we just need to show that $\det \{ a_{ij} \}$ has distinct roots. 
> Suppose $\lambda_{1}$ is one of these roots. Then $H_{(\lambda_{1}:1)} \cap X = L \cup L_{1} \cup L_{1}'$ which either pass through a common point or not. 
> If they do not, there is a change of coordinates with $\lambda_{1} = 0$ and $L = Z(x_{2},x_{3}), L_{1} = Z(x_{1},x_{3}), L_{2}=Z(x_{0},x_{3})$. This implies $f = x_{3}F + x_{0}x_{1}x_{2}$ with $F$ homogeneous of degree 2.
> Comparing this with the expression for $f$ we had originally, we get $a_{01} = \frac{1}{2}x_{2} + cx_{3}$ for some $c \in k$ and all other $a_{ij}'s$ are divisible by $x_{3}$. This means $$ \det \{ a_{ij} \}_{i,j} = \frac{1}{4}x_{2}^{2}a_{22} + O(x_{3}^{2})$$
> where $a_{22}$ is divisible by $x_{3}$.  $x_{3}^{2}$ does not divide $a_{22}$ because otherwise $(0:0:1:0)$ is a singular point of $X$. Therefore $\lambda^{2}$ does not divide $\det \{ a_{ij}(1,-\lambda) \}_{i,j}$. 
> 
> If the lines meet in a common point, then we can do a change of coordinates with $\lambda_{1} = 0$, $L = Z(x_{2},x_{3}), L_{1} = Z(x_{1},x_{3}), L_{1}' = Z(x_{2}+x_{1},x_{3})$. 
> This implies $$f = x_{3}F + x_{1}x_{2}(x_{1}+x_{2})$$
> This gives $a_{11} = x_{2} + cx_{3}$ for some $c \in k$ and $a_{12} = \frac{1}{2}x_{2}^{2} + x_{3}G$ with $G$ a linear form. Other $a_{ij}$'s are divisible by $x_{3}$. Now the determinant is $$\det \{ a_{ij} \}_{i,j} = a_{12} ^{2}a_{00} + O(x_{3}^{2}) = \frac{1}{4}x_{2}^{4}a_{00} + O(x_{3}^{2})$$
> This is not divisible by $x_{3}^{2}$ because otherwise $(1:0:0:0)$ is a singular point of $X$. Therefore $\lambda^{2}$ does not divide $\det \{ a_{ij}(1,-\lambda) \}_{i,j}$.

### Step 5
The last proposition tells us that in addition to a chosen $L$, there are 10 more lines that can be found on $X$. Label these $\{ (L_{i},L_{i}') \}_{i=1,\dots,5}$. Note that $(L_{i} \cup L_{i}') \cap (L_{j}\cup L'_{j}) = \phi$ since if they intersect, they have to intersect on $L$. Then we have three lines on $X$ that intersect at a point. They have to be coplanar otherwise $X$ will not be smooth at that point since the tangent spaces of the lines add up to a 3 dimensional space but the tangent space of $X$ is 2 dimensional if it is smooth. But then $L_{i},L_{i}',L_{j},L_{j}',L$ span a common plane. But that is a contradiction to the fact that $L_{i},L_{i}'$ and $L_{j},L_{j}'$ were cut out by the intersection of different planes with $X$.

This tells us that there are at least two disjoint lines on $X$.

### Step 6
Take disjoint lines $L,M\subset X$, so in particular $M,L$ are not coplanar. Apply the proposition to $L$ we get lines $L_{i},L_{i}'$ such that $(L_{i} \cup L_{i}') \cap (L_{j}\cup L'_{j}) = \phi$ for all $i \neq j \in \{ 1,2,\dots,5 \}$. If $H$ is the plane spanned by $L_{i},L_{i}',L$ then $H$ intersects $M$ at exactly one point. Since $H$ intersects $X$ in exactly the union of the three lines, $M$ must intersect $L_{i}$ or $L_{i}'$. It can't intersect both because $X$ is smooth. Let $M$ intersect $L_{i}$ for all $i = 1,2,\dots,5$. Then apply the proposition again to $M$ to get new lines $L_{i}''$. The intersections now look like: 
![[Pasted image 20241223125311.png]]

Note that $L_{i}'$ and $L_{j}''$ intersect non trivially for $i \neq j$. This is because $L_{j}''$ intersects the plane spanned by $L_{i},L_{i}',L$ but it cannot intersect $L_{i}$ or $L$ (if it intersects $L$, then $L_{j}'',L_{j},L$ are coplanar but then $M$ also lies in that plane which is a contradiction) so it must intersect $L_{i}'$.

### Step 7:
Constructing the remaining 10 lines.
We use the fact that $X$ being a cubic, cannot intersect with a quadric in 4 disjoint lines (see Ref 3). This means that for any 4 disjoint lines on $X$, there are always exactly 1 or 2 lines intersecting all 4 (see Ref 4). 
Suppose $N$ is a line on $X$ other than the ones we have found already. Then it is not possible for $N$ to intersect 4 or 5 lines out of the lines $L_{i}$, since $L,M$ already intersect all of them. Suppose $N$ intersects atmost 2 of them.

Note that $N$ does not intersect $L$ since it is not one of the lines we already found. But $N$ intersects each of the planes $H_{(\lambda:\mu)}$. It has to do so in the lines $L_{i}$ or $L_{i}'$. Therefore $N$ meets $L_{1}',L_{2}',\dots,L_{5}'$ or $L_{1},L_{2}',L_{3}',L_{4}',L_{5}'$ or $L_{1},L_{2},L_{3}',L_{4}',L_{5}'$. In each case, $L$ and $L_{1}''$ meet 4 of the listed lines and so $N$ cannot meet them leading to a contradiction. 

So $N$ intersects exactly 3 of the lines $L_{i}$. Now if $N'$ is another line meeting the same 3 lines as $N$, then $L,N,N'$ will be three lines meeting those $L_{i}$'s and the remaining $L_{i}'$ which is a contradiction.
Therefore there are at most $\binom{5}{3}=10$ more lines. 

By Step 4, there are 10 lines intersecting $L_{1}$. So besides $L,M,L_{1}',L_{1}''$ there are 6 more lines intersecting $L_{1}$. Each such line intersects 2 out of $\{L_{i}\}_{i=2,3,4,5}$. Since $\binom{4}{2}=6$, we get that there is a line for each triple $(1,j,k)$ with $2 \le j < k \le 5$. Continuing for $L_{2},\dots ,L_{5}$, we easily see that each $L_{ijk}$ with $1 \le i < j < k \le 5$ is a new line intersecting $L_{i},L_{j},L_{k}$. This gives us the remaining 10 lines.




---
# References:
1. [[Cross Section of a Cubic Surface along a Plane]]
2. [[Existence of a Line on a Cubic Surface]]
3. [[Intersection of a Cubic and Quadric]]
4. [[Lines on a Quadric Surface]]