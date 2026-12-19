---
layout: post
title: "Cross Ratios and Symmetries"
author: "Muhammad Taaha Tariq"
date: 2026-12-19
categories: [Mathematics, Geometry, Complex Analysis]
tags: [cross ratios, symmetries, möbius transformations, complex analysis, geometry]
excerpt: "An exploration of cross ratios and symmetries in the context of Möbius transformations and complex analysis."
math: true
---

# Introduction

To elaborate on cross ratios and symmetries with respect to generalized circles (to be introduced), we need a brief elucidation of linear fractional transformations or the Möbius transformations, as they will be referred to in this article. We define Möbius transformations as;

$$S(z) = \frac{az+b}{cz+d}$$

with the condition that $ad-bc \ne 0$.

We see from the definition that the transformation depends purely on $z$, and by Wirtinger's condition, $\frac{\partial f}{\partial \bar{z}} = 0$ (one can verify that the transformation is real differentiable if we consider $z=x+iy$ on $\mathbb{C} \backslash \{\frac{-d}{c}\}$ for $c \ne0$ and it is relatively simple for $c=0$), which tells us that the transformation is holomorphic on the punctured complex plane, but can be extended to extended complex plane using the convention or the limit definition using $S(\frac{-d}{c}) = \infty$ and $S(\infty) = \frac{a}{c}$.

Now, for the additional condition $ad-bc\ne0$, this is needed to ensure that the transformation doesn't degenerate into a constant transformation, as can be seen from the derivative;

$$S'(z) = \frac{ad-bc}{(cz+d)^2}$$

So, as long as this condition is fulfilled, we have a non-constant holomorphic transformation with an inverse, which is itself holomorphic, given by;

$$S^{-1}(w) = \frac{dw - b}{-cw + a}$$

. It can further be shown that these are the only holomorphic homeomorphisms of the extended complex plane.

The last remark, not pertinent to our discussion, would be that we observe that if we consider the tuple $(a,b,c,d)$ and multiply it by any non-zero constant $k$ to get $(ka, kb, kc,kd)$, the new set of constants defines the same transformation, which allows us to introduce the notion of homogeneous coordinates and represent these transformations as projective general linear groups (in essence, to use the familiar $2$ by $2$ matrices).

# Cross Ratio

Consider a transformation that takes three distinct points $z_2$, $z_3$, and $z_4$ to $1$, $0$, and $\infty$ respectively. Then, we can split this into two cases: one where none of the $z_i$ is $\infty$ and the case where exactly one is $\infty$. For the first, we observe that we can write the transformation as;

$$S(z) = \frac{z-z_3}{z-z_4} \cdot \frac{z_2-z_4}{z_2-z_3}$$

and the other as (for $z_2$, $z_3$, or $z_4 = \infty$);

$$\frac{z-z_3}{z-z_4}, \ \ \frac{z_2-z_4}{z-z_4}, \ \ \frac{z-z_3}{z_2-z_3}$$

respectively. Furthermore, we can see that this transformation is a Möbius transformation which is uniquely determined by the fact that if $T$ is any other such transformation, then $ST^{-1}$ leaves $1$, $0$, and $\infty$ fixed, which is only possible if $ST^{-1}$ is the identity. To see why, observe that our transformation takes $1$, $0$, and $\infty$ to itself so it must have the form;

$$ST^{-1}= \frac{z-0}{1-0} = z$$

which gives us that $S=T$, as both are Möbius transformations.

<div class="definition" markdown="1">

Definition 2.1 (Cross Ratio). The cross ratio $(z_1, z_2, z_3, z_4)$ is the image of $z_1$ under the Möbius transformation which carries $z_2$, $z_3$, $z_4$ to $1$, $0$, $\infty$.

</div>

The definition is only meaningful if $z_2$, $z_3$, and $z_4$ are distinct. Furthermore, the cross ratios are invariant under Möbius transformations.

<div class="theorem" markdown="1">

Theorem 2.1. If $z_1$, $z_2$, $z_3$, and $z_4$ are distinct points in the extended plane and $T$ any Möbius transformation, then $(Tz_1, Tz_2, Tz_3, Tz_4) = (z_1, z_2, z_3, z_4)$.

</div> <div class="proof" markdown="1">

Proof. Let $S(z) = (z, z_2, z_3, z_4)$, then we observe that $ST^{-1}$ takes $Tz_2$, $Tz_3$, and $Tz_4$ to $1$, $0$, and $\infty$ respectively. So by the definition of cross ratios, we get;

$$(Tz_1, Tz_2, Tz_3, Tz_4) = ST^{-1}(Tz_1) = S(z_1) = (z_1, z_2, z_3, z_4)$$

<span class="qed">∎</span>

</div>

With this property, we can immediately write down the Möbius transformation that takes three distinct points $z_2$, $z_3$, and $z_4$ to $w_2$, $w_3$, and $w_4$, as the correspondence must be given by;

$$(w, w_2, w_3, w_4) = (z, z_2, z_3, z_4)$$

Moreover, we remark that this is a necessary condition for a Möbius transformation; that is, knowing the image of three distinct points locks the whole transformation, something that is referred to as the sharp 3-transitivity property. Consequently, every Möbius transformation can be expressed as a cross ratio transformation, and conversely, every cross ratio transformation defines a unique Möbius transformation.

<div class="theorem" markdown="1">

Theorem 2.2. The cross ratio $(z_1, z_2, z_3, z_4)$ is real if and only if the four points lie on a circle or on a straight line.

</div> <div class="proof" markdown="1">

Proof. This follows from elementary geometry, for we obtain

$$\text{arg}(z_1,z_2,z_3,z_4) = \text{arg}\frac{z_1-z_3}{z_1-z_4} - \text{arg}\frac{z_2-z_3}{z_2-z_4}$$

and if the points lie on the circle, this difference of angles is $0 \text{ mod } \pi$ (inscribed-angle theorem). Similarly, for points on a line. And since the argument of the cross ratio is $0 \text{ mod } \pi$, it must be real.

![Inscribed angles](/assets/images/fig1-inscribed-angles.png)

Now, for an analytical proof, we need only show that the image of the real axis under any Möbius transformation is a circle or a straight line. Indeed, if we take any Möbius transformation $T(z) = (z, z_2, z_3, z_4)$ (established above), then this is real for precisely the image of the real axis under the transformation $T^{-1}$, as $T(T^{-1}) = I$.

The values of $w=T^{-1}(z)$ for real $z$ satisfy the equation $T(w) = \overline{T(w)}$, and using the general representation of the Möbius transformation, we write it as;

$$\frac{aw+b}{cw+d} = \frac{\overline{a}\overline{w} + \overline{b}}{\overline{c}\overline{w} + \overline{d}}$$

After cross multiplication, we get;

$$(a\overline{c} - c\overline{a})\lvert w\rvert^2 + (a\overline{d}-c\overline{b})w+(b\overline{c} - d\overline{a})\overline{w} + b\overline{d} - d\overline{b} = 0$$

If $a\overline{c} - c\overline{a} = 0$, then $a\overline{d} - c\overline{b}$ can't also be zero, for then $ad-bc = 0$ which isn't possible. (Assume without loss of generality $a\ne0$, for both $c$ and $a$ can't simulaneously be zero, then we get;

$$\overline{a}(ad-bc) = a(\overline{a}d) - (\overline{a}c)b = a(\overline{c}b) - (a\overline{c})b = 0$$

). And so the equation takes the form of a straight line.

Now, for the case when $a\overline{c} - c\overline{a} \ne 0$, then we divide both sides by it to get;

$$\lvert w\rvert^2 + \frac{a\overline{d} - c\overline{b}}{a\overline{c} - c\overline{a}}w + \frac{b\overline{c} - d\overline{a}}{a\overline{c} - c\overline{a}}\overline{w} + \frac{b\overline{d} - d\overline{b}}{a\overline{c} - c\overline{a}} = 0$$

Let $\alpha = \frac{b\overline{c} - d\overline{a}}{a\overline{c} - c\overline{a}}$. Since $\overline{a\overline{c} - c\overline{a}} = -(a\overline{c} - c\overline{a})$, the complex conjugate of $\alpha$ is;

$$\overline{\alpha} = \frac{\overline{b}c - \overline{d}a}{\overline{a}c - \overline{c}a} = \frac{a\overline{d} - c\overline{b}}{a\overline{c} - c\overline{a}}$$

Rewriting $\lvert w\rvert^2 = w\overline{w}$ and completing the square by adding $\lvert\alpha\rvert^2 = \alpha\overline{\alpha}$ to both sides, we obtain;

$$(w + \alpha)(\overline{w} + \overline{\alpha}) = \lvert\alpha\rvert^2 - \frac{b\overline{d} - d\overline{b}}{a\overline{c} - c\overline{a}}$$

$$\lvert w + \alpha\rvert^2 = \frac{(b\overline{c} - d\overline{a})(a\overline{d} - c\overline{b})}{(a\overline{c} - c\overline{a})^2} - \frac{b\overline{d} - d\overline{b}}{a\overline{c} - c\overline{a}}$$

$$= \frac{(b\overline{c} - d\overline{a})(a\overline{d} - c\overline{b}) - (b\overline{d} - d\overline{b})(a\overline{c} - c\overline{a})}{(a\overline{c} - c\overline{a})^2}$$

Expanding the numerator;

$$= (ab\overline{c}\overline{d} - b\overline{b}c\overline{c} - a\overline{a}d\overline{d} + c\overline{a}d\overline{b}) - (ab\overline{c}\overline{d} - \overline{a}bc\overline{d} - a\overline{b}\overline{c}d + c\overline{a}d\overline{b})$$

$$= -(a\overline{a}d\overline{d} - a\overline{b}\overline{c}d - \overline{a}bc\overline{d} + b\overline{b}c\overline{c})$$

$$= -(ad - bc)(\overline{a}\overline{d} - \overline{b}\overline{c})$$

$$= -\lvert ad - bc\rvert^2$$

Since $a\overline{c} - c\overline{a}$ is purely imaginary, $(a\overline{c} - c\overline{a})^2 = -\lvert a\overline{c} - c\overline{a}\rvert^2$. Substituting this back gives;

$$\lvert w + \alpha\rvert^2 = \frac{-\lvert ad - bc\rvert^2}{-\lvert a\overline{c} - c\overline{a}\rvert^2} = \frac{\lvert ad - bc\rvert^2}{\lvert a\overline{c} - c\overline{a}\rvert^2}$$

Taking the square root of both sides and substituting $\alpha$, we obtain the circle equation;

$$\left\lvert w + \frac{b\overline{c} - d\overline{a}}{a\overline{c} - c\overline{a}} \right\rvert = \left \lvert \frac{ad - bc}{a\overline{c} - c\overline{a}} \right \rvert$$

which resembles the general form of a circle $\lvert z-a\rvert = r$, so it is a circle.

<span class="qed">∎</span>

</div>

So, this makes it clear that the theory of Möbius transformations doesn't distinguish between circles and straight lines, so we can use the term 'circle' in the general sense, that is, to represent both circles and straight lines.

From the preceding two theorems, we get the following theorem;

<div class="theorem" markdown="1">

Theorem 2.3. A Möbius transformation carries circles to circles.

</div>

A consequence of this is Ptolemy's theorem, for if we consider $z_1$, $z_2$, $z_3$, and $z_4$ to be four consecutive points on a circle, then

$$\lvert z_1-z_3\rvert\cdot\lvert z_2-z_4\rvert = \lvert z_1-z_2\rvert\cdot\lvert z_3-z_4\rvert + \lvert z_2-z_3\rvert\cdot\lvert z_1-z_4\rvert$$

Indeed, if we consider $\lambda = (z_1,z_2, z_3, z_4)$, then $\lambda \in (1, \infty)$ for $z_2$ maps to $1$, and $z_4$ maps to $\infty$, and by continuity of the transformation and the fact that $z_1$ lies on the arc opposite to the one on which $z_3$ lies, which maps to $0$, we see that it must be in this interval. And so we get;

$$\lvert\lambda\rvert = \lvert-(1-\lambda)\rvert + 1$$

which is the exact relation. (Note that $\lambda \in (1,\infty)$ ensures that we get equality in the triangle inequality).

![Illustration of Ptolemy's theorem](/assets/images/fig2-ptolemy.png)

# Symmetry

The points $z$ and $\overline{z}$ are symmetric with respect to the real axis. Furthermore, we see that any Möbius transformation that carries $\mathbb{R}$ to itself carries $z$ and $\overline{z}$ to points which are again symmetric with respect to the real axis (this follows from the fact that any Möbius transformation that carries $\mathbb{R}$ to itself can be written in the general form with real coefficients, and thus the above claim becomes obvious).

![Illustration of symmetry about the real axis](/assets/images/fig3-real-axis-symmetry.png)

This also allows us to see that the transformation given by $z \to \overline{z}$ is not a Möbius transformation, as by the same argument as in the introduction we can see that it is anti-holomorphic (it depends solely on $\overline{z}$ and thus reverses the orientation). And more generally, if $T$ is any Möbius transformation that carries the real axis $\mathbb{R}$ into a circle $C$, then we shall refer to the points $w=Tz$ and $w^{\ast} = T\overline{z}$ as symmetric with respect to the circle $C$. Moreover, this is a relation between $w$, $w^{\ast}$, and $C$ which doesn't depend on $T$. For if $S$ is any other transformation that carries $\mathbb{R}$ to $C$, then $S^{-1}T$ is a transformation from $\mathbb{R}$ to itself and thus carries the symmetric pair $z$, $\overline{z}$ to a symmetric pair with respect to the real axis, which shows that $w$ and $w^{\ast}$ are both symmetric with respect to $C$ under $S$, as $w=Sz'$ and $w^{\ast}=S\overline{z'}$ (Note that the symmetric pair with respect to the real axis may depend on the transformation $T$).

<div class="definition" markdown="1">

Definition 3.1. The points $z$ and $z^{\ast}$ are said to be symmetric with respect to the circle $C$ through $z_2$, $z_3$, and $z_4$ if and only if $(z^{{\ast}}, z_2, z_3, z_4) = \overline{(z,z_2,z_3,z_4)}$.

</div>

From this, it is clear that the points on $C$ and only those are symmetric with respect to themselves. Also, a mapping (to distinguish it from the transformations that we have referred to till now) from $w$ to $w^{\ast}$ is a one-to-one correspondence and is called a reflection with respect to $C$, and we can see that this mapping is anti-holomorphic, for if $S$ maps $w$ to $w^{\ast}$, then;

$$S(w) = w^{\ast} = T(\overline{z}) = T(\overline{T^{-1}(w)})$$

where $T$ is any Möbius transformation that maps the real axis to $C$, and since both $T$ and its inverse are holomorphic, the conjugation reverses the orientation. Moreover, reflection is self-inverting (an involution) as $S(S(w)) = w$.

Now, we will proceed with some of the geometrical consequences of the definition of symmetry. First, let's consider $C$ to be a straight line, then we can take $z_4$ to be $\infty$, and the condition of symmetry becomes;

$$\frac{z^{\ast}-z_3}{z_2-z_3} = \frac{\overline{z} - \overline{z_3}}{\overline{z_2}-\overline{z_3}}$$

Taking the absolute value, we get $\lvert z^{\ast} - z_3\rvert=\lvert z-z_3\rvert$, which means that all points on the line $C$ are equidistant from both $z$ and $z^{\ast}$. We further have, from the same relation;

$$\text{Im}\frac{z^{\ast}-z_3}{z_2-z_3} = -\text{Im}\frac{z-z_3}{z_2-z_3}$$

So, the two points are in the opposite half-planes determined by the line $C$. Moreover, if we consider the closest point on the line $C$ to $z^{\ast}$, and take it as $z_3$ (we know from geometry that it's gonna be the perpendicular projection of the point on the line), then we see that;

$$\frac{z^{\ast}-z_3}{z_2-z_3} = ik$$

where $k \in \mathbb{R}$. And combining the two equations gives us;

$$z-z_3 = -(z^{\ast}-z_3)$$

$$z_3 = \frac{z+z^{\ast}}{2}$$

From this, along with the fact that $z_3$ is also the closest point to $z$ (from the first observation), we conclude that $C$ is the perpendicular bisector of the line segment joining $z$ and $z^{\ast}$.

![Illustration of symmetry about an arbitrary line](/assets/images/fig4-symmetry-line.png)

Consider now a finite circle $C$ with center $a$ and radius $R$. Systematic use of the invariance of the cross ratio allows us to conclude that;

$$\overline{(z, z_2, z_3, z_4)} = \overline{(z-a, z_2 - a, z_3 - a, z_4-a)}$$

$$=(\overline{z} - \overline{a}, \frac{R^2}{z_2-a},\frac{R^2}{z_3-a},\frac{R^2}{z_4-a})$$

$$=(\frac{R^2}{\overline{z} - \overline{a}}, z_2-a,z_3-a,z_4-a)$$

$$=(\frac{R^2}{\overline{z} - \overline{a}} + a, z_2,z_3,z_4)$$

This sequence of transformations gives us a way to construct $z^{\ast}$ from $z$, and we see that $z^{\ast} = \frac{R^2}{\overline{z} - \overline{a}} + a$ or that;

$$(z^{\ast}-a)\cdot(\overline{z}-\overline{a}) = R^2$$

So the product $\lvert z^{\ast}-a\rvert\cdot\lvert z-a\rvert$ of the distances to the center is $R^2$, and the ratio $\lvert z^{\ast}-a\rvert / \lvert z-a\rvert$ is positive, meaning that the points lie on the same half-line from the center $a$. Finally, we note that the symmetric point of $a$ is $\infty$.

![Illustration of symmetry about a circle](/assets/images/fig5-circle-reflection.png)

<div class="theorem" markdown="1">

Theorem 3.1 (The symmetry principle). If a Möbius transformation carries a circle $C_1$ to a circle $C_2$, then it transforms any pair of symmetric points with respect to $C_1$ into a pair of symmetric points with respect to $C_2$ (symmetry is preserved by Möbius transformations).

</div> <div class="proof" markdown="1">

Proof. If either of the two ($C_1$ or $C_2$) is the real axis, then it follows from the definition of symmetry. Otherwise, (in the general case) we can introduce an intermediate transformation that takes us to the real axis, and it becomes obvious.

<span class="qed">∎</span>

</div>

This gives us an alternative way to express a Möbius transformation, for if we want to transform a circle $C_1$ into a circle $C_2$, we can take a point $z_2$ on the circle and a point $z_3$ not on it; then the transformation is given by the relation;

$$(w, w_2, w_3,w_3^{\ast}) = (z,z_2,z_3,z_3^{\ast})$$

# References
Lars Ahlfors, Complex Analysis.