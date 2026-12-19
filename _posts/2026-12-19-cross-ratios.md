---
layout: post
title: "Cross Ratios and Symmetries"
author: "Muhammad Taaha Tariq"
date: 2026-12-19
categories: [Mathematics, Geometry, Complex Analysis]
tags: [cross ratios, symmetries, Möbius transformations, complex analysis, geometry]
excerpt: "An exploration of cross ratios and symmetries in the context of Möbius transformations and complex analysis."
math: true
---

<!-- MathJax 3 (remove this line if your layout already loads MathJax) -->
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

<!-- TikZJax (renders the figures in the browser) -->
<link rel="stylesheet" type="text/css" href="https://tikzjax.com/v1/fonts.css">
<script src="https://tikzjax.com/v1/tikzjax.js"></script>

<style>
  .theorem, .definition { margin: 1.2em 0; }
  .theorem { font-style: italic; }
  .theorem mjx-container, .definition mjx-container { font-style: normal; }
  .proof { margin: 1.2em 0; }
  .qed { float: right; }
  .tikz-figure { text-align: center; margin: 1.5em 0 0.3em 0; }
  .tikz-figure svg { max-width: 100%; height: auto; }
  .figcaption { text-align: center; font-size: 0.9em; margin-bottom: 1.5em; }
</style>

# Cross Ratios and Symmetries

## 1. Introduction

To elaborate on cross ratios and symmetries with respect to generalized circles (to be introduced), we need a brief elucidation of linear fractional transformations or the Möbius transformations, as they will be referred to in this article.
We define Möbius transformations as;

$$
S(z) = \frac{az+b}{cz+d}
$$

with the condition that $$ad-bc \ne 0$$.

We see from the definition that the transformation depends purely on $z$, and by Wirtinger's condition, $$\frac{\partial f}{\partial \bar{z}} = 0$$ (one can verify that the transformation is real differentiable if we consider $$z=x+iy$$ on $$\mathbb{C} \backslash \{\frac{-d}{c}\}$$ for $$c \ne0$$ and it is relatively simple for $$c=0$$), which tells us that the transformation is holomorphic on the punctured complex plane, but can be extended to extended complex plane using the convention or the limit definition using $$S(\frac{-d}{c}) = \infty$$ and $$S(\infty) = \frac{a}{c}$$.

Now, for the additional condition $$ad-bc\ne0$$, this is needed to ensure that the transformation doesn't degenerate into a constant transformation, as can be seen from the derivative;

$$
S'(z) = \frac{ad-bc}{(cz+d)^2}
$$

So, as long as this condition is fulfilled, we have a non-constant holomorphic transformation with an inverse, which is itself holomorphic, given by;

$$
S^{-1}(w) = \frac{dw - b}{-cw + a}
$$

.
It can further be shown that these are the only holomorphic homeomorphisms of the extended complex plane.

The last remark, not pertinent to our discussion, would be that we observe that if we consider the tuple $$(a,b,c,d)$$ and multiply it by any non-zero constant $$k$$ to get $$(ka, kb, kc,kd)$$, the new set of constants defines the same transformation, which allows us to introduce the notion of homogeneous coordinates and represent these transformations as projective general linear groups (in essence, to use the familiar $$2$$ by $$2$$ matrices).

## 2. Cross Ratio

Consider a transformation that takes three distinct points $$z_2$$, $$z_3$$, and $$z_4$$ to $$1$$, $$0$$, and $$\infty$$ respectively. Then, we can split this into two cases: one where none of the $$z_i$$ is $$\infty$$ and the case where exactly one is $$\infty$$. For the first, we observe that we can write the transformation as;

$$
S(z) = \frac{z-z_3}{z-z_4} \cdot \frac{z_2-z_4}{z_2-z_3}
$$

and the other as (for $$z_2$$, $$z_3$$, or $$z_4 = \infty$$);

$$
\frac{z-z_3}{z-z_4}, \ \ \frac{z_2-z_4}{z-z_4}, \ \ \frac{z-z_3}{z_2-z_3}
$$

respectively. Furthermore, we can see that this transformation is a Möbius transformation which is uniquely determined by the fact that if $$T$$ is any other such transformation, then $$ST^{-1}$$ leaves $$1$$, $$0$$, and $$\infty$$ fixed, which is only possible if $$ST^{-1}$$ is the identity. To see why, observe that our transformation takes $$1$$, $$0$$, and $$\infty$$ to itself so it must have the form;

$$
ST^{-1}= \frac{z-0}{1-0} = z
$$

which gives us that $$S=T$$, as both are Möbius transformations.

<div class="definition" markdown="1">

**Definition 2.1 (Cross Ratio).** The cross ratio $$(z_1, z_2, z_3, z_4)$$ is the image of $$z_1$$ under the Möbius transformation which carries $$z_2$$, $$z_3$$, $$z_4$$ to $$1$$, $$0$$, $$\infty$$.

</div>

The definition is only meaningful if $$z_2$$, $$z_3$$, and $$z_4$$ are distinct. Furthermore, the cross ratios are invariant under Möbius transformations.

<div class="theorem" markdown="1">

**Theorem 2.1.** If $$z_1$$, $$z_2$$, $$z_3$$, and $$z_4$$ are distinct points in the extended plane and $$T$$ any Möbius transformation, then $$(Tz_1, Tz_2, Tz_3, Tz_4) = (z_1, z_2, z_3, z_4)$$.

</div>

<div class="proof" markdown="1">

*Proof.* Let $$S(z) = (z, z_2, z_3, z_4)$$, then we observe that $$ST^{-1}$$ takes $$Tz_2$$, $$Tz_3$$, and $$Tz_4$$ to $$1$$, $$0$$, and $$\infty$$ respectively. So by the definition of cross ratios, we get;

$$
(Tz_1, Tz_2, Tz_3, Tz_4) = ST^{-1}(Tz_1) = S(z_1) = (z_1, z_2, z_3, z_4)
$$

<span class="qed">∎</span>

</div>

With this property, we can immediately write down the Möbius transformation that takes three distinct points $$z_2$$, $$z_3$$, and $$z_4$$ to $$w_2$$, $$w_3$$, and $$w_4$$, as the correspondence must be given by;

$$
(w, w_2, w_3, w_4) = (z, z_2, z_3, z_4)
$$

Moreover, we remark that this is a necessary condition for a Möbius transformation; that is, knowing the image of three distinct points locks the whole transformation, something that is referred to as the *sharp 3-transitivity* property. Consequently, every Möbius transformation can be expressed as a cross ratio transformation, and conversely, every cross ratio transformation defines a unique Möbius transformation.

<div class="theorem" markdown="1">

**Theorem 2.2.** The cross ratio $$(z_1, z_2, z_3, z_4)$$ is real if and only if the four points lie on a circle or on a straight line.

</div>

<div class="proof" markdown="1">

*Proof.* This follows from elementary geometry, for we obtain

$$
\text{arg}(z_1,z_2,z_3,z_4) = \text{arg}\frac{z_1-z_3}{z_1-z_4} - \text{arg}\frac{z_2-z_3}{z_2-z_4}
$$

and if the points lie on the circle, this difference of angles is $$0 \text{ mod } \pi$$ (inscribed-angle theorem). Similarly, for points on a line. And since the argument of the cross ratio is $$0 \text{ mod } \pi$$, it must be real.

<div class="tikz-figure">
<script type="text/tikz" data-tex-packages='{"amsmath":""}' data-tikz-libraries="angles,quotes,calc,arrows.meta,intersections,positioning,decorations.markings">
\begin{tikzpicture}[scale=1.15,
    every node/.style={font=\small}]
\begin{scope}

    \coordinate (A) at (155:2);
    \coordinate (B) at (45:2);
    \coordinate (C) at (-20:2);
    \coordinate (D) at (-150:2);

    \draw[thick] (0,0) circle (2);

    \draw[thick] (A)--(B)--(C)--(D)--cycle;

    \draw[densely dotted, thick] (A)--(C);
    \draw[densely dotted, thick] (B)--(D);

    \foreach \P in {A,B,C,D}
        \fill (\P) circle (2pt);

    \node[above left] at (A) {$z_1$};
    \node[above right] at (B) {$z_2$};
    \node[right] at (C) {$z_3$};
    \node[below left] at (D) {$z_4$};

    \draw[->, thick]
        (A) ++(-87.5:0.42)
        arc[start angle=-87.5,end angle=-22.5,radius=0.42];

    \node at ($(A)+( -53:0.72)$) {$\alpha$};

    \draw[->, thick]
        (B) ++(-142.5:0.42)
        arc[start angle=-142.5,end angle=-77.5,radius=0.42];

    \node at ($(B)+(-110:0.72)$) {$\beta$};

\end{scope}
\begin{scope}[xshift=5.5cm]
    \coordinate (A) at (155:2);
    \coordinate (B) at (45:2);
    \coordinate (C) at (-20:2);
    \coordinate (D) at (-150:2);

    \draw[thick] (0,0) circle (2);

    \draw[thick] (A)--(B)--(C)--(D)--cycle;

    \draw[densely dotted, thick] (A)--(C);
    \draw[densely dotted, thick] (B)--(D);

    \foreach \P in {A,B,C,D}
        \fill (\P) circle (2pt);

    \node[above left] at (A) {$z_1$};
    \node[above right] at (B) {$z_3$};
    \node[right] at (C) {$z_2$};
    \node[below left] at (D) {$z_4$};

    \draw[->, thick]
        (A) ++(-87.5:0.42)
        arc[start angle=-87.5,end angle=10.3,radius=0.42];

    \node at ($(A)+(-38:0.72)$) {$\alpha$};

    \draw[->, thick]
        (C) ++(184.2:0.42)
        arc[start angle=174.2,end angle=102.5,radius=0.42];

    \node at ($(C)+(138:0.72)$) {$-\beta$};

\end{scope}
\end{tikzpicture}
</script>
</div>

Figure 1: Inscribed angles subtended by the chord joining $$z_3$$ and $$z_4$$.
{: .figcaption}

Now, for an analytical proof, we need only show that the image of the real axis under any Möbius transformation is a circle or a straight line. Indeed, if we take any Möbius transformation $$T(z) = (z, z_2, z_3, z_4)$$ (established above), then this is real for precisely the image of the real axis under the transformation $$T^{-1}$$, as $$T(T^{-1}) = I$$.

The values of $$w=T^{-1}(z)$$ for real $$z$$ satisfy the equation $$T(w) = \overline{T(w)}$$, and using the general representation of the Möbius transformation, we write it as;

$$
\frac{aw+b}{cw+d} = \frac{\overline{a}\overline{w} + \overline{b}}{\overline{c}\overline{w} + \overline{d}}
$$

After cross multiplication, we get;

$$
(a\overline{c} - c\overline{a})|w|^2 + (a\overline{d}-c\overline{b})w+(b\overline{c} - d\overline{a})\overline{w} + b\overline{d} - d\overline{b} = 0
$$

If $$a\overline{c} - c\overline{a} = 0$$, then $$a\overline{d} - c\overline{b}$$ can't also be zero, for then $$ad-bc = 0$$ which isn't possible. (Assume without loss of generality $$a\ne0$$, for both $$c$$ and $$a$$ can't simulaneously be zero, then we get;

$$
\overline{a}(ad-bc) = a(\overline{a}d) - (\overline{a}c)b = a(\overline{c}b) - (a\overline{c})b = 0
$$

).
And so the equation takes the general form $$aw+b\overline{w}+ c = 0$$, which is the general equation of a straight line.

Now, for the case when $$a\overline{c} - c\overline{a} \ne 0$$, then we divide both sides by it to get;

$$
|w|^2 + \frac{a\overline{d} - c\overline{b}}{a\overline{c} - c\overline{a}}w + \frac{b\overline{c} - d\overline{a}}{a\overline{c} - c\overline{a}}\overline{w} + \frac{b\overline{d} - d\overline{b}}{a\overline{c} - c\overline{a}} = 0
$$

Let $$\alpha = \frac{b\overline{c} - d\overline{a}}{a\overline{c} - c\overline{a}}$$. Since $$\overline{a\overline{c} - c\overline{a}} = -(a\overline{c} - c\overline{a})$$, the complex conjugate of $$\alpha$$ is;

$$
\overline{\alpha} = \frac{\overline{b}c - \overline{d}a}{\overline{a}c - \overline{c}a} = \frac{a\overline{d} - c\overline{b}}{a\overline{c} - c\overline{a}}
$$

Rewriting $$|w|^2 = w\overline{w}$$ and completing the square by adding $$|\alpha|^2 = \alpha\overline{\alpha}$$ to both sides, we obtain;

$$
(w + \alpha)(\overline{w} + \overline{\alpha}) = |\alpha|^2 - \frac{b\overline{d} - d\overline{b}}{a\overline{c} - c\overline{a}}
$$

$$
|w + \alpha|^2 = \frac{(b\overline{c} - d\overline{a})(a\overline{d} - c\overline{b})}{(a\overline{c} - c\overline{a})^2} - \frac{b\overline{d} - d\overline{b}}{a\overline{c} - c\overline{a}}
$$

$$
= \frac{(b\overline{c} - d\overline{a})(a\overline{d} - c\overline{b}) - (b\overline{d} - d\overline{b})(a\overline{c} - c\overline{a})}{(a\overline{c} - c\overline{a})^2}
$$

Expanding the numerator;

$$
= (ab\overline{c}\overline{d} - b\overline{b}c\overline{c} - a\overline{a}d\overline{d} + c\overline{a}d\overline{b}) - (ab\overline{c}\overline{d} - \overline{a}bc\overline{d} - a\overline{b}\overline{c}d + c\overline{a}d\overline{b})
$$

$$
= -(a\overline{a}d\overline{d} - a\overline{b}\overline{c}d - \overline{a}bc\overline{d} + b\overline{b}c\overline{c})
$$

$$
= -(ad - bc)(\overline{a}\overline{d} - \overline{b}\overline{c})
$$

$$
= -|ad - bc|^2
$$

Since $$a\overline{c} - c\overline{a}$$ is purely imaginary, $$(a\overline{c} - c\overline{a})^2 = -|a\overline{c} - c\overline{a}|^2$$. Substituting this back gives;

$$
|w + \alpha|^2 = \frac{-|ad - bc|^2}{-|a\overline{c} - c\overline{a}|^2} = \frac{|ad - bc|^2}{|a\overline{c} - c\overline{a}|^2}
$$

Taking the square root of both sides and substituting $$\alpha$$, we obtain the circle equation;

$$
\left| w + \frac{b\overline{c} - d\overline{a}}{a\overline{c} - c\overline{a}} \right| = \left| \frac{ad - bc}{a\overline{c} - c\overline{a}} \right|
$$

which resembles the general form of a circle $$|z-a| = r$$, so it is a circle.

<span class="qed">∎</span>

</div>

So, this makes it clear that the theory of Möbius transformations doesn't distinguish between circles and straight lines, so we can use the term 'circle' in the general sense, that is, to represent both circles and straight lines.

From the preceding two theorems, we get the following theorem;

<div class="theorem" markdown="1">

**Theorem 2.3.** A Möbius transformation carries circles to circles.

</div>

A consequence of this is Ptolemy's theorem, for if we consider $$z_1$$, $$z_2$$, $$z_3$$, and $$z_4$$ to be four consecutive points on a circle, then

$$
|z_1-z_3|\cdot|z_2-z_4| = |z_1-z_2|\cdot|z_3-z_4| + |z_2-z_3|\cdot|z_1-z_4|
$$

Indeed, if we consider $$\lambda = (z_1,z_2, z_3, z_4)$$, then $$\lambda \in (1, \infty)$$ for $$z_2$$ maps to $$1$$, and $$z_4$$ maps to $$\infty$$, and by continuity of the transformation and the fact that $$z_1$$ lies on the arc opposite to the one on which $$z_3$$ lies, which maps to $$0$$, we see that it must be in this interval.
And so we get;

$$
|\lambda| = |-(1-\lambda)| + 1
$$

which is the exact relation. (Note that $$\lambda \in (1,\infty)$$ ensures that we get equality in the triangle inequality).

<div class="tikz-figure">
<script type="text/tikz" data-tex-packages='{"amsmath":""}' data-tikz-libraries="angles,quotes,calc,arrows.meta,intersections,positioning,decorations.markings">
\begin{tikzpicture}[
    >=Stealth,
    pt/.style={circle, fill=black, inner sep=1.6pt},
    side/.style={thick},
    diag/.style={thick, dash pattern=on 4pt off 3pt},
    lab/.style={font=\small, inner sep=1pt}
]
  \def\R{3}
  \coordinate (O) at (0,0);
  \draw[gray!70, thick] (O) circle (\R);

  \coordinate (z1) at (110:\R);
  \coordinate (z2) at (205:\R);
  \coordinate (z3) at (300:\R);
  \coordinate (z4) at (25:\R);

  \draw[side] (z1) -- (z2) -- (z3) -- (z4) -- cycle;

  \draw[diag, red!70!black]  (z1) -- (z3);
  \draw[diag, blue!70!black] (z2) -- (z4);

  \foreach \i/\pos in {1/above left, 2/left, 3/below, 4/right}{
    \node[pt] at (z\i) {};
    \node[\pos] at (z\i) {$z_{\i}$};
  }

  \node[lab] at ($(O)!1.28!($(z1)!.5!(z2)$)$) {$|z_1-z_2|$};
  \node[lab] at ($(O)!1.28!($(z2)!.5!(z3)$)$) {$|z_2-z_3|$};
  \node[lab] at ($(O)!1.28!($(z3)!.5!(z4)$)$) {$|z_3-z_4|$};
  \node[lab] at ($(O)!1.28!($(z4)!.5!(z1)$)$) {$|z_1-z_4|$};

  \node[lab, red!70!black, sloped, fill=white] at ($(z1)!.22!(z3)$) {$|z_1-z_3|$};
  \node[lab, blue!70!black, sloped, fill=white] at ($(z2)!.72!(z4)$) {$|z_2-z_4|$};

  \coordinate (P) at (intersection of z1--z3 and z2--z4);
  \node[pt, inner sep=1pt] at (P) {};
  \node[font=\footnotesize, above right=-14pt] at (P) {$P$};
\end{tikzpicture}
</script>
</div>

Figure 2: Ptolemy's theorem
{: .figcaption}

## 3. Symmetry

The points $$z$$ and $$\overline{z}$$ are symmetric with respect to the real axis. Furthermore, we see that any Möbius transformation that carries $$\mathbb{R}$$ to itself carries $$z$$ and $$\overline{z}$$ to points which are again symmetric with respect to the real axis (this follows from the fact that any Möbius transformation that carries $$\mathbb{R}$$ to itself can be written in the general form with real coefficients, and thus the above claim becomes obvious).

<div class="tikz-figure">
<script type="text/tikz" data-tex-packages='{"amsmath":""}' data-tikz-libraries="angles,quotes,calc,arrows.meta,intersections,positioning,decorations.markings">
\begin{tikzpicture}[
    scale=1.05,
    >=Stealth,
    every node/.style={font=\large},
    axis/.style={thick, -{Stealth[length=3mm]}},
    gridline/.style={gray!25, very thin},
    upper/.style={blue!80!black},
    lower/.style={red!80!black},
    projection/.style={dashed, thick}
    ]

    \draw[step=1, gridline] (-4,-3) grid (4.5,3);

    \draw[axis] (-4.3,0) -- (6,0)
        node[right=5pt] {$\operatorname{Re}(z)$};

    \draw[axis] (0,-3.5) -- (0,3.5)
        node[above=5pt] {$\operatorname{Im}(z)$};

    \node[below left] at (0,0) {$O$};

    \coordinate (Z) at (2.2,1.8);
    \coordinate (Zbar) at (2.2,-1.8);
    \coordinate (A) at (2.2,0);

    \draw[upper, projection] (Z) -- (A);
    \draw[lower, projection] (Zbar) -- (A);

    \draw[upper, projection] (0,1.8) -- (Z);
    \draw[lower, projection] (0,-1.8) -- (Zbar);

    \fill[upper] (Z) circle (3pt);
    \fill[lower] (Zbar) circle (3pt);
    \fill (A) circle (2pt);

    \node[upper, above right=3pt] at (Z)
    {$z=a+ib$};

    \node[lower, below right=3pt] at (Zbar)
    {$\overline z=a-ib$};

    \node[below=5pt] at (A) {$a$};
    \node[left=5pt, upper] at (0,1.8) {$b$};
    \node[left=5pt, lower] at (0,-1.8) {$-b$};

    \draw[
        purple!80!black,
        thick,
        <->,
        bend left=35
    ]
        (4.05,1.25) to (4.05,-1.25);

    \node[
        purple!80!black,
        align=center,
        text width=2.5cm
    ] at (5.4, 1)
        {\textit{Reflection}\\[-2pt]
        \textit{across the}\\[-2pt]
        \textit{real axis}};

\end{tikzpicture}
</script>
</div>

Figure 3: Symmetry about the Real axis.
{: .figcaption}

This also allows us to see that the transformation given by $$z \to \overline{z}$$ is not a Möbius transformation, as by the same argument as in the introduction we can see that it is anti-holomorphic (it depends solely on $$\overline{z}$$ and thus reverses the orientation). And more generally, if $$T$$ is any Möbius transformation that carries the real axis $$\mathbb{R}$$ into a circle $$C$$, then we shall refer to the points $$w=Tz$$ and $$w^* = T\overline{z}$$ as symmetric with respect to the circle $$C$$. Moreover, this is a relation between $$w$$, $$w^*$$, and $$C$$ which doesn't depend on $$T$$. For if $$S$$ is any other transformation that carries $$\mathbb{R}$$ to $$C$$, then $$S^{-1}T$$ is a transformation from $$\mathbb{R}$$ to itself and thus carries the symmetric pair $$z$$, $$\overline{z}$$ to a symmetric pair with respect to the real axis, which shows that $$w$$ and $$w^*$$ are both symmetric with respect to $$C$$ under $$S$$, as $$w=Sz'$$ and $$w^*=S\overline{z'}$$ (Note that the symmetric pair with respect to the real axis may depend on the transformation $$T$$).

<div class="definition" markdown="1">

**Definition 3.1.** The points $$z$$ and $$z^*$$ are said to be symmetric with respect to the circle $$C$$ through $$z_2$$, $$z_3$$, and $$z_4$$ if and only if $$(z^*, z_2, z_3, z_4) = \overline{(z,z_2,z_3,z_4)}$$.

</div>

From this, it is clear that the points on $$C$$ and only those are symmetric with respect to themselves. Also, a mapping (to distinguish it from the transformations that we have referred to till now) from $$w$$ to $$w^*$$ is a one-to-one correspondence and is called a *reflection* with respect to $$C$$, and we can see that this mapping is anti-holomorphic, for if $$S$$ maps $$w$$ to $$w^*$$, then;

$$
S(w) = w^* = T(\overline{z}) = T(\overline{T^{-1}(w)})
$$

where $$T$$ is any Möbius transformation that maps the real axis to $$C$$, and since both $$T$$ and its inverse are holomorphic, the conjugation reverses the orientation. Moreover, *reflection* is self-inverting (an involution) as $$S(S(w)) = w$$.

Now, we will proceed with some of the geometrical consequences of the definition of symmetry. First, let's consider $$C$$ to be a straight line, then we can take $$z_4$$ to be $$\infty$$, and the condition of symmetry becomes;

$$
\frac{z^*-z_3}{z_2-z_3} = \frac{\overline{z} - \overline{z_3}}{\overline{z_2}-\overline{z_3}}
$$

Taking the absolute value, we get $$|z^* - z_3|=|z-z_3|$$, which means that all points on the line $$C$$ are equidistant from both $$z$$ and $$z^*$$. We further have, from the same relation;

$$
\text{Im}\frac{z^*-z_3}{z_2-z_3} = -\text{Im}\frac{z-z_3}{z_2-z_3}
$$

So, the two points are in the opposite half-planes determined by the line $$C$$. Moreover, if we consider the closest point on the line $$C$$ to $$z^*$$, and take it as $$z_3$$ (we know from geometry that it's gonna be the perpendicular projection of the point on the line), then we see that;

$$
\frac{z^*-z_3}{z_2-z_3} = ik
$$

where $$k \in \mathbb{R}$$.
And combining the two equations gives us;

$$
z-z_3 = -(z^*-z_3)
$$

$$
z_3 = \frac{z+z^*}{2}
$$

From this, along with the fact that $$z_3$$ is also the closest point to $$z$$ (from the first observation), we conclude that $$C$$ is the perpendicular bisector of the line segment joining $$z$$ and $$z^*$$.

<div class="tikz-figure">
<script type="text/tikz" data-tex-packages='{"amsmath":""}' data-tikz-libraries="angles,quotes,calc,arrows.meta,intersections,positioning,decorations.markings">
\begin{tikzpicture}[>=Stealth]

    \def\ang{30}
    \coordinate (O)  at (0,0);
    \coordinate (M)  at (5,3);
    \coordinate (z)  at ($(M)+(\ang+90:2)$);
    \coordinate (zs) at ($(M)+(\ang-90:2)$);
    \coordinate (A)  at ($(M)+(\ang+180:5.5)$);
    \coordinate (B)  at ($(M)+(\ang:3.5)$);

    \draw[step=1,gray!25,very thin] (-1,-1) grid (9,6);
    \draw[->] (-1.3,0) -- (9.4,0) node[right] {$\mathrm{Re}(z)$};
    \draw[->] (0,-1.3) -- (0,6.4) node[above] {$\mathrm{Im}(z)$};
    \node[below left] at (O) {$O$};

    \draw[black, thick] (A) -- (B) node[above left] {$C$};

    \draw[dashed, gray!70!black] (z) -- (zs);
    \path[decoration={markings,
            mark=at position 0.25 with {\draw[solid,gray!70!black] (0,-2.5pt) -- (0,2.5pt);},
            mark=at position 0.75 with {\draw[solid,gray!70!black] (0,-2.5pt) -- (0,2.5pt);}},
          postaction=decorate] (z) -- (zs);

    \path (z) -- (M)  node[midway, left=2pt]  {\small $d$};
    \path (M) -- (zs) node[midway, right=2pt] {\small $d$};

    \pic[draw=gray!70!black, angle radius=3mm] {right angle=B--M--z};

    \fill[blue!80!black]  (z)  circle (2.2pt) node[above left]  {$z$};
    \fill[red!80!black]   (zs) circle (2.2pt) node[below right] {$z^{*}$};
    \fill[violet]         (M)  circle (2pt);

    \draw[violet!60, thin] (M) -- (6.5,2.4);
    \node[violet, anchor=west] at (6.5,2.4) {$z_3=\dfrac{z+z^{*}}{2}$};

    \node[gray, font=\small] at (1.9,4.9) {half-plane containing $z$};
    \node[gray, font=\small] at (7.2,0.6) {half-plane containing $z^{*}$};

\end{tikzpicture}
</script>
</div>

Figure 4: Symmetry about an arbitrary line $$C$$.
{: .figcaption}

Consider now a finite circle $$C$$ with center $$a$$ and radius $$R$$. Systematic use of the invariance of the cross ratio allows us to conclude that;

$$
\overline{(z, z_2, z_3, z_4)} = \overline{(z-a, z_2 - a, z_3 - a, z_4-a)}
$$

$$
=(\overline{z} - \overline{a}, \frac{R^2}{z_2-a},\frac{R^2}{z_3-a},\frac{R^2}{z_4-a})
$$

$$
=(\frac{R^2}{\overline{z} - \overline{a}}, z_2-a,z_3-a,z_4-a)
$$

$$
=(\frac{R^2}{\overline{z} - \overline{a}} + a, z_2,z_3,z_4)
$$

This sequence of transformations gives us a way to construct $$z^*$$ from $$z$$, and we see that $$z^* = \frac{R^2}{\overline{z} - \overline{a}} + a$$ or that;

$$
(z^*-a)\cdot(\overline{z}-\overline{a}) = R^2
$$

So the product $$|z^*-a|\cdot|z-a|$$ of the distances to the center is $$R^2$$, and the ratio $$|z^*-a| / |z-a|$$ is positive, meaning that the points lie on the same half-line from the center $$a$$. Finally, we note that the symmetric point of $$a$$ is $$\infty$$.

<div class="tikz-figure">
<script type="text/tikz" data-tex-packages='{"amsmath":""}' data-tikz-libraries="angles,quotes,calc,arrows.meta,intersections,positioning,decorations.markings">
\begin{tikzpicture}[scale=1.2, >=stealth]

  \def\r{2}
  \def\d{3.88}
  \def\th{37.5}
  \pgfmathsetmacro{\dz}{\r*\r/\d}
  \pgfmathsetmacro{\al}{acos(\r/\d)}
  \pgfmathsetmacro{\ta}{\th+\al}
  \pgfmathsetmacro{\tb}{\th-\al}

  \coordinate (a)  at (0,0);
  \coordinate (zs) at (\th:\d);
  \coordinate (z)  at (\th:\dz);
  \coordinate (t1) at (\ta:\r);
  \coordinate (t2) at (\tb:\r);

  \draw (a) circle (\r);
  \node at (160:\r+0.25) {$C$};

  \draw ($(t1)!-0.35!(zs)$) -- (zs);
  \draw ($(t2)!-0.35!(zs)$) -- (zs);

  \draw (t1) -- (t2);

  \draw (a) -- (zs);

  \fill (a)  circle (2pt) node[below=3pt] {$a$};
  \fill (z)  circle (2pt) node[right=3pt, yshift=-2pt] {$z$};
  \fill (zs) circle (2pt) node[above right=1pt] {$z^*$};
  \fill (t1) circle (2pt);
  \fill (t2) circle (2pt);

\end{tikzpicture}
</script>
</div>

Figure 5: Reflection in a circle.
{: .figcaption}

<div class="theorem" markdown="1">

**Theorem 3.1 (The symmetry principle).** If a Möbius transformation carries a circle $$C_1$$ to a circle $$C_2$$, then it transforms any pair of symmetric points with respect to $$C_1$$ into a pair of symmetric points with respect to $$C_2$$ (symmetry is preserved by Möbius transformations).

</div>

<div class="proof" markdown="1">

*Proof.* If either of the two ($$C_1$$ or $$C_2$$) is the real axis, then it follows from the definition of symmetry. Otherwise, (in the general case) we can introduce an intermediate transformation that takes us to the real axis, and it becomes obvious.

<span class="qed">∎</span>

</div>

This gives us an alternative way to express a Möbius transformation, for if we want to transform a circle $$C_1$$ into a circle $$C_2$$, we can take a point $$z_2$$ on the circle and a point $$z_3$$ not on it; then the transformation is given by the relation;

$$
(w, w_2, w_3,w_3^*) = (z,z_2,z_3,z_3^*)
$$

## References

- Lars Ahlfors, *Complex Analysis*.