---
layout: post
title: "Three Geometric Views of a Linear System"
date: 2026-12-24
category: Research
description: "A linear system Ax = b can be understood as intersecting hyperplanes, combining column vectors, or applying a linear transformation."
math: true
tags: [linear algebra, mathematics, machine learning]
---

A linear system is often introduced as a collection of equations to solve. That is useful, but it hides a deeper idea: the same system can be interpreted geometrically in several complementary ways.

Consider

$$
A x = b,
$$

where $$A \in \mathbb{R}^{m \times n}$$, $$x \in \mathbb{R}^{n}$$, and $$b \in \mathbb{R}^{m}$$. We want to find a vector $$x$$ whose image under $$A$$ is $$b$$.

The equation is compact. Its geometry is richer.

## 1. The row view: intersecting constraints

Write the matrix row by row. Each row $$a_i^\top$$ defines one scalar equation:

$$
a_i^\top x = b_i.
$$

In two dimensions, this equation describes a line. In three dimensions, it describes a plane. More generally, it describes a hyperplane in the input space.

A solution must satisfy every equation simultaneously. Geometrically, it lies in the intersection of all these hyperplanes.

For example, the system

$$
x_1 + x_2 = 4,\qquad x_1 - x_2 = 0
$$

has the solution $$x=(2,2)$$: the intersection of the two lines.

This view is intuitive when there are two or three variables. It becomes difficult to draw as the number of dimensions grows, but it remains useful conceptually: every row is a constraint on the unknown vector.

## 2. The column view: a linear combination

Now write the matrix in terms of its columns:

$$
A = [a_1\;a_2\;\cdots\;a_n].
$$

Then matrix-vector multiplication becomes

$$
Ax = x_1a_1+x_2a_2+\cdots+x_na_n.
$$

The unknown values $$x_i$$ are coefficients. We are asking whether the target vector $$b$$ can be constructed as a linear combination of the columns of $$A$$.

This leads directly to the column space:

$$
\mathcal{C}(A)=\operatorname{span}\{a_1,\ldots,a_n\}.
$$

A solution exists exactly when $$b$$ belongs to this column space.

This interpretation is especially useful in machine learning. In a linear model, feature vectors contribute weighted directions to a prediction. The coefficients determine how much each direction contributes. The same algebra appears in linear regression, least squares, and many optimization problems.

## 3. The transformation view: what does the matrix do?

A matrix can also be understood as a function:

$$
A:\mathbb{R}^{n}\rightarrow\mathbb{R}^{m},\qquad x\mapsto Ax.
$$

It maps every input vector to an output vector. Solving $$Ax=b$$ means finding an input that is mapped to the desired output.

This view separates two questions:

- **Reachability:** can the transformation produce $$b$$?
- **Uniqueness:** is there exactly one input that produces $$b$$?

The first is governed by the column space. The second depends on the null space.

## 4. Matrix-vector multiplication: rows and columns, same answer

The row interpretation computes each output coordinate independently:

$$
(Ax)_i = a_i^\top x.
$$

The column interpretation sums scaled columns:

$$
Ax = \sum_{j=1}^{n}x_j a_j.
$$

These are not different operations. They are two ways to inspect the same multiplication. One emphasizes constraints and output coordinates; the other emphasizes combinations of directions.

## 5. Singular matrices and the geometry of solutions

If the columns of $$A$$ are linearly independent, no column is redundant. For a square matrix, this means $$A$$ is invertible and every $$b$$ has exactly one solution.

If the columns are linearly dependent, the transformation collapses at least one direction. There is a non-zero vector $$z$$ such that

$$
Az=0.
$$

That vector belongs to the null space. If a solution $$x_0$$ exists, then every vector $$x_0+z$$, for $$z$$ in the null space, is also a solution:

$$
A(x_0+z)=Ax_0+Az=b.
$$

So a singular system has either no solution or infinitely many solutions. It cannot have exactly one.

## Why these views matter

The row view teaches us to think in terms of constraints. The column view reveals spans, linear combinations, and feature contributions. The transformation view connects the equation to the behaviour of a function.

Together, they provide a foundation for understanding linear regression, projections, dimensionality reduction, and optimization. They also prepare us for numerical methods such as Gaussian elimination, which determine whether a system is consistent and how its solutions can be found.
