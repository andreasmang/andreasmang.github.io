---
layout: default
title: Teaching
description: Courses taught by Andreas Mang, with syllabi, course code, and recommended references.
---

Below you can find a list of my upcoming courses as well as courses I have taught in the past. Courses marked with a **\*** are new courses I have developed.

## Upcoming Courses (Tufts University, Spring 2027)

**MATH 126 / CS 126 &ndash; Numerical Linear Algebra**

**Course Description:** Fitting a model to data, simulating diffusion, or reconstructing a CT image all lead to solving *Ax = b* or computing the eigenvalues of a matrix. On a computer, the matrices are large and every operation is rounded. This raises questions that you do not see in a first course in linear algebra: How much work does an algorithm need? How accurate is the computed answer? Is the problem itself sensitive, or is the algorithm the issue? In this course, we develop, analyze, and implement algorithms that answer them.

Topics include floating-point arithmetic, norms, and condition numbers; stability of algorithms and backward error analysis; direct methods for linear systems (LU factorization with pivoting, Cholesky factorization); QR factorization and least-squares problems; the singular value decomposition; algorithms for eigenvalue problems (power iteration, inverse iteration, the QR algorithm); and iterative methods for large, sparse systems (Jacobi, Gauss&ndash;Seidel, GMRES, conjugate gradients). We will also look at connections to optimization and at randomized algorithms such as the randomized SVD.

We study each topic from two angles: mathematically, by deriving algorithms and proving that they work, and computationally, by implementing and testing them in MATLAB, Python, or Julia. Instead of a final exam, students complete a project in a small group and present it at the end of the semester.

**Prerequisites:** MATH 70 or 72 and CS 11 (recommended).

**Textbooks:** Börgers, *Introduction to Numerical Linear Algebra*, SIAM (2022); Trefethen and Bau, *Numerical Linear Algebra*, SIAM (2022); Boyd and Vandenberghe, *Introduction to Applied Linear Algebra*, Cambridge (2018).

**Syllabus:** A [tentative syllabus (PDF)](/assets/docs/syllabi/2027SP-math126-syllabus.pdf) is available. The final syllabus will be posted on <a href="https://canvas.tufts.edu">Canvas</a> at the start of the semester.

**Class Time & Place:** MW 1:30PM&ndash;2:45PM in 574 Boston Avenue, Room 204

**Office Hours:** Wed 9:30AM&ndash;10:30AM and 3:00PM&ndash;4:00PM in the Joyce Cummings Center (JCC), Room 614 (room tentative), or by appointment (<a href="mailto:andreas.mang@tufts.edu">andreas.mang@tufts.edu</a>)

Code examples will be available at [github.com/andreasmang/alan](https://github.com/andreasmang/alan).

## Past Courses (Tufts University)

<details markdown="1">
<summary>MATH 166 &ndash; Statistics</summary>

Whenever we estimate a quantity from data, we have to ask how good the estimate is. How large is the error? How confident can we be in the result? Is an observed effect real, or could it be due to chance? This course covers the mathematical foundations of statistics that answer these questions: how to construct estimators, how to quantify their uncertainty, and how to draw conclusions from data. Topics include the law of large numbers and the central limit theorem; the method of moments and maximum likelihood estimation; bias, variance, and mean squared error; confidence intervals; hypothesis testing and p-values; Bayesian inference; and linear regression. We study each topic both mathematically, by deriving estimators and proving their properties, and computationally, by using simulations to check analytical results.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Fall 2026 | [Syllabus (PDF)](/assets/docs/syllabi/2026FA-math166-syllabus.pdf) |

</details>

## Past Courses (University of Houston)

### Graduate Courses

<details markdown="1">
<summary>MATH 6397 &ndash; Computational and Mathematical Methods in Data Science*</summary>

Rapid advancements in machine learning and data science have been fueled by significant advances in computing. In the age of big data, there is a push to integrate model-based and data-driven frameworks to enable real-time decision-making. This leads to the notion of digital-twin technologies. This course provides students with the mathematical background needed to analyze, implement, and further develop numerical methods at the heart of data-enabled sciences. It is geared towards students who are interested in strengthening their theoretical foundation and honing their skills as a computational scientist and computational mathematician in the emerging field of data science and machine learning. We review traditional approaches and explore state-of-the-art methods. This course is a hands-on experience; while the classes cover both theory and implementation aspects, the main focus of the assignments is on implementation aspects. Students learn how to write mathematical code to solve data science problems. The focus is not to apply existing methods but rather to understand the foundational concepts by implementing mathematically sound methods from scratch.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Fall 2025 | [Syllabus (PDF)](/assets/docs/syllabi/2025FA-math6397-syllabus.pdf) |
| Spring 2024 | [Syllabus (PDF)](/assets/docs/syllabi/2024SP-math6397-syllabus.pdf) |

</details>

<details markdown="1">
<summary>MATH 6397 &ndash; Bayesian Inverse Problems and UQ*</summary>

Inverse problems are of paramount importance and can be found in virtually all scientific disciplines with applications ranging from medicine, geophysics, to engineering. This course covers the mathematical background needed to analyze and further develop numerical methods for Bayesian (statistical) inverse problems and uncertainty quantification. First, we revisit some theoretical foundations of inverse problems and strategies to their solution. Subsequently, we transition to topics surrounding statistical inverse problems. Topics include relevant theory from discrete probability; statistical computing; sampling methods; modern regularization techniques; prior modeling; MAP estimation and Laplace approximation; variational inference; optimization under uncertainty; matrix data and latent factor models; and dimensionality reduction.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Spring 2023 | [Syllabus (PDF)](/assets/docs/syllabi/2023SP-math6397-syllabus.pdf) |

</details>

<details markdown="1">
<summary>MATH 6397 &ndash; Applied Inverse Problems*</summary>

Inverse problems are of paramount importance and can be found in virtually all scientific disciplines with applications ranging from medicine, geophysics, to engineering. This course introduces the theoretical foundations of inverse problems and strategies to their numerical solution. We consider applications in data and physical sciences. Starting from first principles we discuss how to design and analyze direct and iterative methods for efficiently solving different classes of inverse problems. Students explore the design of computational strategies to solve these problems. Examples studied in the class are selected from different areas of computational sciences and engineering, including deblurring, imaging, and continuum mechanics.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Fall 2020 | [Syllabus (PDF)](/assets/docs/syllabi/2020FA-math6397-syllabus.pdf) |

</details>

<details markdown="1">
<summary>MATH 6367 &ndash; Optimization Theory II</summary>

The course starts with some modern topics in convex optimization. We discuss splitting methods, primal dual methods, and Bregman iterative methods. In addition, this course provides an introduction to the modern control theory of dynamic systems, emphasizing key results and characteristics. It covers both linear and nonlinear systems in continuous-time and discrete-time formats, focusing on finite state spaces within deterministic and stochastic frameworks. The course also addresses continuous-time stochastic control problems commonly encountered in modern control theory, as well as discrete-time Markovian decision problems typical in operations research. Additionally, simulation-based approximation techniques for dynamic programming are discussed.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Spring 2025 | [Syllabus (PDF)](/assets/docs/syllabi/2025SP-math6367-syllabus.pdf) |

</details>

<details markdown="1">
<summary>MATH 6366 &ndash; Optimization Theory I</summary>

This course introduces the theoretical foundations of optimization and strategies to its numerical solution. Starting from first principles we discuss how to design and analyze simple iterative methods for efficiently solving a broad class of optimization problems. While the field of optimization is vast, there exists a small set of methods that achieve optimal performance. We assess the efficiency of these techniques on prototypical optimization problems. This class walks through classic results and provides a gateway to cutting edge research in the field.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Fall 2023 | [Syllabus (PDF)](/assets/docs/syllabi/2023FA-math6366-syllabus.pdf) |
| Fall 2022 | [Syllabus (PDF)](/assets/docs/syllabi/2022FA-math6366-syllabus.pdf) |
| Fall 2021 | [Syllabus (PDF)](/assets/docs/syllabi/2021FA-math6366-syllabus.pdf) |
| Fall 2020 | [Syllabus (PDF)](/assets/docs/syllabi/2020FA-math6366-syllabus.pdf) |
| Fall 2019 | [Syllabus (PDF)](/assets/docs/syllabi/2019FA-math6366-syllabus.pdf) |
| Fall 2018 | [Syllabus (PDF)](/assets/docs/syllabi/2018FA-math6366-syllabus.pdf) |

</details>

### Undergraduate Courses

<details markdown="1">
<summary>MATH 3336 &ndash; Discrete Mathematics</summary>

This course is an introduction to proofs and the abstract approach that characterizes upper-level mathematics courses. It serves as a transition to advanced mathematics, and ideally is taken after the initial calculus sequence and before (or concurrently with) mid-level mathematics courses. The objective is for students to develop the skills and techniques they will need as they study any type of advanced mathematics, whether pure or applied. In particular, this course covers topics that are ubiquitous throughout mathematics (e.g., logic, sets, relations, functions) and helps prepare students for classes such as Real Analysis, Abstract Algebra, and Advanced Linear Algebra. The course provides a careful treatment of logic, proofs, sets, functions, and mathematical reasoning. Using this basis, counting techniques are studied thoroughly.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Spring 2022 | [Syllabus (PDF)](/assets/docs/syllabi/2022SP-math3336-syllabus.pdf) |
| Fall 2021 | [Syllabus (PDF)](/assets/docs/syllabi/2021FA-math3336-syllabus.pdf) |
| Spring 2021 | [Syllabus (PDF)](/assets/docs/syllabi/2021SP-math3336-syllabus.pdf) |

</details>

<details markdown="1">
<summary>MATH 2318 / MATH 2331 &ndash; Linear Algebra</summary>

Linear Algebra, rich in applications within mathematics and many other disciplines, is potentially the most interesting and worthwhile undergraduate mathematics course you will complete. For many of you this is the first course to begin bridging the gap between concrete computations and abstract reasoning. Later in your career, computers will do the calculations, but you will have to choose the calculations, know how to interpret the results, and then explain the results to others. Understanding the notions of vector spaces, linear (in)dependence, dimension, and linear transformations will help you make sense of matrix manipulations at a deeper level, clarifying the underlying structure. A key aim of this course is that you will not only be equipped with a computational ability but with the ability to use these notions in their natural scientific contexts, and with an appreciation of their mathematical beauty and power.

**Semesters taught:**

| Semester | Syllabus |
|----------|----------|
| Spring 2024 (MATH 2318) | [Syllabus (PDF)](/assets/docs/syllabi/2024SP-math2318-syllabus.pdf) |
| Spring 2023 (MATH 2318) | [Syllabus (PDF)](/assets/docs/syllabi/2023SP-math2318-syllabus.pdf) |
| Spring 2020 (MATH 2331) | [Syllabus (PDF)](/assets/docs/syllabi/2020SP-math2331-syllabus.pdf) |
| Spring 2019 (MATH 2331) | [Syllabus (PDF)](/assets/docs/syllabi/2019SP-math2331-syllabus.pdf) |
| Spring 2018 (MATH 2331) | [Syllabus (PDF)](/assets/docs/syllabi/2018SP-math2331-syllabus.pdf) |
| Fall 2017 (MATH 2331) | [Syllabus (PDF)](/assets/docs/syllabi/2017FA-math2331-syllabus.pdf) |

</details>

## Code

Code that accompanies my courses is available on GitHub.

- **Numerical Linear Algebra** (MATH 126 / CS 126): [alan](https://github.com/andreasmang/alan) &ndash; Algorithms, Linear Algebra & Numerical Analysis
- **Statistics** (MATH 166): [stan](https://github.com/andreasmang/stan) &ndash; Statistics: Theory, Applications & Numerics
- **Computational Methods for Machine Learning** (MATH 6397): [chameleon](https://github.com/andreasmang/chameleon) &ndash; Computational and Mathematical Methods in Machine Learning, Optimization and Inference
- **Inverse Problems** (MATH 6397): [machine](https://github.com/andreasmang/machine) &ndash; Mathematical and Computational Methods for Inverse Problems
- **Optimization** (MATH 6366): [optik](https://github.com/andreasmang/optik) &ndash; Optimization Toolkit
- **Linear Algebra** (MATH 2318 / MATH 2331): [axisb](https://github.com/andreasmang/axisb) &ndash; *Ax = b*
- **Introduction to Python** (short course): [pylab](https://github.com/andreasmang/pylab) &ndash; Jupyter notebooks and slides

## References

Below you can find a few references that I recommend related to either my research or courses I teach.

<details markdown="1">
<summary><strong>Inverse Problems</strong></summary>

- L. Tenorio, *An Introduction to Data Analysis and Uncertainty Quantification for Inverse Problems*, SIAM, 2017.
- A. Kirsch, *An Introduction to the Mathematical Theory of Inverse Problems*, Springer, 1996.
- C. Vogel, *Computational Inverse Problems*, SIAM, 2002.
- J. Bardsley, *Computational Uncertainty Quantification for Inverse Problems*, SIAM, 2018.
- P.C. Hansen, *Discrete Inverse Problems: Insight and Algorithms*, SIAM, 2010.
- A. Tarantola, *Inverse Problem Theory and Methods for Model Parameter Estimation*, SIAM, 2004.
- P.C. Hansen, *Rank-Deficient and Discrete Ill-Posed Problems*, SIAM, 1998.
- R. C. Aster, B. Borchers, and C. H. Thurber, *Parameter Estimation and Inverse Problems*, Elsevier, 2019.
- J. Kaipio and E. Somersalo, *Statistical and Computational Inverse Problems*, Springer, 2005.

</details>

<details markdown="1">
<summary><strong>Optimization</strong></summary>

- L. D. Berkovitz, *Convexity and Optimization in &#8477;<sup>n</sup>*, John Wiley and Sons, 2002.
- S. Boyd and L. Vandenberghe, *Convex Optimization*, Cambridge University Press, 2004.
- A. Beck, *Introduction to Nonlinear Optimization*, SIAM, 2014.
- Y. Nesterov, *Lectures on Convex Optimization*, Springer, 2018.
- J. Nocedal and S. J. Wright, *Numerical Optimization*, Springer, 2006.
- M. Hinze, R. Pinnau, M. Ulbrich, and S. Ulbrich, *Optimization with PDE Constraints*, Springer, 2009.
- M. D. Gunzburger, *Perspectives in Flow Control and Optimization*, SIAM, 2003.
- G. Lan, *First-order and Stochastic Optimization Methods for Machine Learning*, Springer, 2020.
- Y. Cui and J.-S. Pang, *Modern Nonconvex Nondifferentiable Optimization*, SIAM, 2021.

</details>

<details markdown="1">
<summary><strong>Optimal Control</strong></summary>

- F. Tröltzsch, *Optimal Control of Partial Differential Equations: Theory, Methods and Applications*, AMS, 2010.
- D. P. Bertsekas, *Dynamic Programming and Optimal Control*, Vol. I, 4th ed., Athena Scientific, 2017.
- I. M. Gelfand and S. V. Fomin, *Calculus of Variations*, Dover, 2000.
- M. D. Gunzburger, *Perspectives in Flow Control and Optimization*, SIAM, 2003.
- M. Hinze, R. Pinnau, M. Ulbrich, and S. Ulbrich, *Optimization with PDE Constraints*, Springer, 2009.
- M. Ulbrich, *Semismooth Newton Methods for Variational Inequalities and Constrained Optimization Problems in Function Spaces*, SIAM, 2011.

</details>

<details markdown="1">
<summary><strong>Uncertainty Quantification</strong></summary>

- L. Tenorio, *An Introduction to Data Analysis and Uncertainty Quantification for Inverse Problems*, SIAM, 2017.
- C. Soize, *Uncertainty Quantification: An Accelerated Course with Advanced Applications in Computational Engineering*, Springer, 2017.
- T. J. Sullivan, *Introduction to Uncertainty Quantification*, Springer, 2015.

</details>

<details markdown="1">
<summary><strong>Statistics</strong></summary>

- L. Wasserman, *All of Statistics: A Concise Course in Statistical Inference*, Springer, 2004.

</details>

<details markdown="1">
<summary><strong>Data Science & Machine Learning</strong></summary>

- D. Calvetti and E. Somersalo, *Mathematics of Data Science: A Computational Approach to Clustering and Classification*, SIAM, 2020.
- G. Gan, C. Ma, and J. Wu, *Data Clustering: Theory, Algorithms, and Applications*, 2nd ed., SIAM, 2020.
- O. Calin, *Deep Learning Architectures: A Mathematical Approach*, Springer, 2020.

</details>

<details markdown="1">
<summary><strong>Numerical Linear Algebra</strong></summary>

- L. N. Trefethen and D. Bau III, *Numerical Linear Algebra*, 25th anniversary ed., SIAM, 2022.
- C. Börgers, *Introduction to Numerical Linear Algebra*, SIAM, 2022.
- S. Boyd and L. Vandenberghe, *Introduction to Applied Linear Algebra: Vectors, Matrices, and Least Squares*, Cambridge University Press, 2018.

</details>

<details markdown="1">
<summary><strong>Linear Algebra</strong></summary>

- D. C. Lay, S. R. Lay, and J. J. McDonald, *Linear Algebra and Its Applications*, 6th ed., Pearson, 2020.

</details>

<details markdown="1">
<summary><strong>Discrete Mathematics</strong></summary>

- K. H. Rosen, *Discrete Mathematics and Its Applications*, 8th ed., McGraw-Hill, 2019.

</details>

<details markdown="1">
<summary><strong>Applied & Computational Mathematics</strong></summary>

- E. Haber, *Computational Methods in Geophysical Electromagnetics*, SIAM, 2015.
- C. A. Bouman, *Foundations of Computational Imaging: A Model-Based Approach*, SIAM, 2022.

</details>
