# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Barry–Kevrekidis conjecture on real instability directions of collinear vortex equilibria

## Original statement

    For every integer $N\ge 3$, consider any fixed point $q_j=(x_j,0)$ of the planar point-vortex equations below with $x_1<\cdots<x_N$, $x_{N+1-j}=-x_j$ for all $1\le j\le N$, and alternating unit charges $S_j=(-1)^{j+1}$.
    
    Let $J$ be the real $2N\times 2N$ Jacobian of the planar vector field at this fixed point, with both Cartesian coordinates of each vortex allowed to vary. Show that $J$ has exactly $N-2$ strictly positive real eigenvalues counted with algebraic multiplicity. In particular, the fixed point is linearly unstable.

## Source or original work

    Anna M. Barry and P. G. Kevrekidis, Few-Particle Vortex Cluster Equilibria in Bose–Einstein Condensates: Existence and Stability, Journal of Physics A: Mathematical and Theoretical, volume 46, article 445001 (2013). Section Four, second subsection, Conjecture Four point Six, page thirteen of the revised preprint.

## Definitions and assumptions

    Use the interaction coefficient $b=2$ and the constant precession frequency normalized to $\Omega=1$. For $q_j=(x_j,y_j)$ and $r_{jk}^2=(x_j-x_k)^2+(y_j-y_k)^2$, the equations of motion are
    
    $$
    \begin{aligned}
    \dot x_j &= -S_j y_j-\sum_{\substack{1\le k\le N\\ k\ne j}}S_k\,\frac{y_j-y_k}{r_{jk}^2},\\
    \dot y_j &= S_j x_j+\sum_{\substack{1\le k\le N\\ k\ne j}}S_k\,\frac{x_j-x_k}{r_{jk}^2}.
    \end{aligned}
    $$
    
    At a strictly ordered collinear configuration, the fixed point condition reduces to
    
    $$
    S_j x_j+\sum_{\substack{1\le k\le N\\ k\ne j}}\frac{S_k}{x_j-x_k}=0
    \qquad (1\le j\le N).
    $$
    
    For odd $N$, central symmetry places the middle vortex at the origin. For a general positive constant $\Omega$, multiplying the equilibrium positions by $\sqrt{\Omega}$ brings the equations to the normalization above. The original Jacobian eigenvalues are $\Omega$ times the normalized eigenvalues.
