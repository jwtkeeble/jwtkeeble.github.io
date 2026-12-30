---
title: "Machine learning the deuteron: new architectures and uncertainty quantification"
collection: publications
category: manuscripts
permalink: /publication/2024-02-25-machine-learning-deuteron-architectures
excerpt: 'We solve the ground state of the deuteron using a variational neural network ansatz for the wavefunction in momentum space. This ansatz provides a flexible representation of both the S and the D states, with relative errors in the energy which are within fractions of a percent of a full diagonalization benchmark. We extend the previous work on this area in two directions. First, we study new architectures by adding more layers to the network and by exploring different connections between the states. Second, we provide a better estimate of the numerical uncertainty by taking into account the final oscillations at the end of the minimization process. Overall, we find that the best performing architecture is the simple one-layer, state-connected network. Two-layer networks show indications of overfitting, in regions that are not probed by the fixed momentum basis where calculations are performed. In all cases, the errors associated to the model oscillations around the real minimum are larger than the stochastic initialization uncertainties.'
date: 2024-02-25
venue: 'The European Physical Journal Plus'
paperurl: https://doi.org/10.1140/epjp/s13360-024-04983-w
citation: 'Rozalén Sarmiento, J., <b>Keeble, J. W. T.</b>, & Rios, A. (2024). Machine learning the deuteron: new architectures and uncertainty quantification. <i>The European Physical Journal Plus</i>, 139(2), 189.'
bibtex: |
    @article{RozalenSarmiento2024,
    title={Machine learning the deuteron: new architectures and uncertainty quantification},
    author={Rozal{\'e}n Sarmiento, J. and Keeble, J. W. T. and Rios, A.},
    journal={The European Physical Journal Plus},
    volume={139},
    number={2},
    pages={189},
    year={2024},
    doi={10.1140/epjp/s13360-024-04983-w},
    publisher={Springer}
    }
---

We solve the ground state of the deuteron using a variational neural network ansatz for the wavefunction in momentum space. This ansatz provides a flexible representation of both the *S* and the *D* states, with relative errors in the energy which are within fractions of a percent of a full diagonalization benchmark. We extend the previous work on this area in two directions. First, we study new architectures by adding more layers to the network and by exploring different connections between the states. Second, we provide a better estimate of the numerical uncertainty by taking into account the final oscillations at the end of the minimization process.

Overall, we find that the best performing architecture is the simple one-layer, state-connected network. Two-layer networks show indications of overfitting, in regions that are not probed by the fixed momentum basis where calculations are performed. In all cases, the errors associated to the model oscillations around the real minimum are larger than the stochastic initialization uncertainties.

**Authors:** J. Rozalén Sarmiento, J. W. T. Keeble, and A. Rios

**Links:** [Eur. Phys. J. Plus 139, 189](https://doi.org/10.1140/epjp/s13360-024-04983-w) · [arXiv:2205.12795](https://arxiv.org/abs/2205.12795) · [PDF](https://arxiv.org/pdf/2205.12795) · [Code](https://github.com/javier-rozalen/deuteron)

<!-- Uncomment when the blog post is published (it is in _drafts/ until then):
**Blog post:** [A plain-language summary with interactive figures](/posts/2022-05-25/deuteron-architectures-uncertainty/)
-->
