---
title: "Machine learning the deuteron"
date: 2019-11-29
permalink: /posts/2019-11-29/machine-learning-deuteron/
tags:
  - neural-quantum-states
  - nuclear-structure
  - machine-learning
excerpt: "A neural network with 24 parameters binds the deuteron to within 0.1% of the exact answer"
---

Can a neural network learn the wavefunction of an atomic nucleus? In [this paper](https://arxiv.org/abs/1911.13092) with Arnau Rios, published in *Physics Letters B*, we tried the simplest nucleus that is actually bound: the deuteron, one proton and one neutron. A network with a single hidden layer of six nodes, 24 parameters in total, gives a binding energy within 0.1% of the exact result.

<!-- TODO (your part): why you started with the deuteron, in a sentence or two. -->

## The problem

The deuteron is the only bound state of two nucleons. Its binding energy is small, about 2.2 MeV, and its wavefunction has two parts:

- an **S state** ($$L=0$$), where the proton and neutron orbit each other with no angular momentum. This is most of the wavefunction.
- a **D state** ($$L=2$$), mixed in by the *tensor* part of the nuclear force. It carries only about 4.5% of the probability, but without it the deuteron would have no quadrupole moment.

We work in **momentum space**, with the relative momentum $$q$$ between the two nucleons as the only coordinate, and use the realistic Entem–Machleidt N3LO interaction. Momentum space has three practical advantages here. The kinetic energy is just a number for each $$q$$, so no derivatives of the network are needed. The centre-of-mass motion separates out exactly. And the interaction routines can be used as they are.

Here is the exact answer the network has to find, from diagonalising the Hamiltonian on the same 64-point momentum mesh:

```plotly
{"data":[{"type":"scatter","mode":"lines+markers","name":"S state (L = 0)","x":[0.00015,0.00078,0.00193,0.00357,0.00572,0.00836,0.01149,0.01511,0.01921,0.02378,0.02883,0.03434,0.04031,0.04675,0.05366,0.06103,0.06888,0.07721,0.08604,0.09538,0.10527,0.11571,0.12676,0.13844,0.15081,0.16392,0.17783,0.19263,0.2084,0.22524,0.24328,0.26267,0.28355,0.30614,0.33066,0.35739,0.38665,0.41882,0.45437,0.49386,0.53798,0.58757,0.64366,0.70754,0.78085,0.86566,0.96466,1.08136,1.22039,1.38807,1.59303,1.84746,2.16892,2.58354,3.13145,3.87701],"y":[11.42035,11.42022,11.41954,11.41756,11.4132,11.40507,11.39151,11.37057,11.34012,11.29781,11.2412,11.16778,11.07504,10.9606,10.82222,10.65798,10.46627,10.24596,9.99642,9.71758,9.40998,9.07479,8.71376,8.32924,7.92407,7.50155,7.06531,6.6192,6.16722,5.71338,5.26163,4.81573,4.37922,3.9553,3.54686,3.15637,2.78594,2.43725,2.1116,1.80991,1.53276,1.28037,1.05269,0.8494,0.6699,0.51342,0.37896,0.26533,0.1712,0.09512,0.03576,-0.00745,-0.03255,-0.03377,-0.01473,-0.00088],"line":{"color":"#257de0","width":2},"marker":{"size":6,"color":"#257de0"},"xaxis":"x","yaxis":"y","hovertemplate":"S state<br>q = %{x} fm⁻¹<br>ψ = %{y}<extra></extra>"},{"type":"scatter","mode":"lines+markers","name":"D state (L = 2)","x":[0.00015,0.00078,0.00193,0.00357,0.00572,0.00836,0.01149,0.01511,0.01921,0.02378,0.02883,0.03434,0.04031,0.04675,0.05366,0.06103,0.06888,0.07721,0.08604,0.09538,0.10527,0.11571,0.12676,0.13844,0.15081,0.16392,0.17783,0.19263,0.2084,0.22524,0.24328,0.26267,0.28355,0.30614,0.33066,0.35739,0.38665,0.41882,0.45437,0.49386,0.53798,0.58757,0.64366,0.70754,0.78085,0.86566,0.96466,1.08136,1.22039,1.38807,1.59303,1.84746,2.16892,2.58354,3.13145,3.87701],"y":[0.0,0.0,2e-05,7e-05,0.00018,0.00038,0.00071,0.00122,0.00197,0.00301,0.0044,0.0062,0.00847,0.01128,0.01466,0.01868,0.02336,0.02872,0.03479,0.04155,0.04899,0.05706,0.06571,0.07487,0.08446,0.09438,0.10452,0.11477,0.125,0.13509,0.1449,0.15431,0.16319,0.17141,0.17885,0.18537,0.19086,0.19518,0.19822,0.19982,0.19987,0.19822,0.19472,0.18925,0.18169,0.17197,0.16006,0.14602,0.13003,0.11233,0.09299,0.07122,0.04378,0.00978,-0.0021,-8e-05],"line":{"color":"#f47230","width":2},"marker":{"size":6,"color":"#f47230"},"xaxis":"x2","yaxis":"y2","hovertemplate":"D state<br>q = %{x} fm⁻¹<br>ψ = %{y}<extra></extra>"}],"layout":{"paper_bgcolor":"rgba(0,0,0,0)","plot_bgcolor":"rgba(0,0,0,0)","font":{"color":"#848b95"},"hoverlabel":{"align":"left","namelength":-1},"height":470,"margin":{"l":70,"r":15,"t":60,"b":120},"legend":{"orientation":"h","x":0,"y":-0.2,"yanchor":"top","xanchor":"left"},"xaxis":{"title":{"text":"q (fm⁻¹), S state"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log","domain":[0,0.46],"range":[-3,0.65]},"xaxis2":{"title":{"text":"q (fm⁻¹), D state"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log","domain":[0.54,1],"range":[-3,0.65]},"yaxis":{"title":{"text":"ψ<sup>S</sup>(q) (fm<sup>3/2</sup>)"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false},"yaxis2":{"title":{"text":"ψ<sup>D</sup>(q) (fm<sup>3/2</sup>)"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"anchor":"x2"},"modebar":{"orientation":"v","remove":["lasso2d","select2d","autoScale2d"]}}}
```

*The exact S- and D-state wavefunctions of the deuteron in momentum space. Each dot is a point of the 64-point quadrature mesh used for every integral; note how sparse the mesh is at high momentum. The horizontal axis is logarithmic so the low-momentum region is visible. The S state changes sign near $$q \approx 1.8$$ fm⁻¹. Data: exact diagonalisation file from the [public code repository](https://github.com/javier-rozalen/deuteron).*

## The network

The ansatz is about as small as a neural network can be. It takes a single number, $$q$$, feeds it to $$N_{\rm hid}$$ hidden nodes, and returns two numbers, one for each state:

$$
\psi^{L}_{\rm ANN}(q) = \sum_{i=1}^{N_{\rm hid}} W^{(2)}_{i,L}\, \sigma\!\left(W^{(1)}_{i}\, q + b_i\right), \qquad L = 0, 2 .
$$

The hidden layer is shared, so the S and D states are built from the same features. With $$N_{\rm hid}$$ hidden nodes there are $$4N_{\rm hid}$$ parameters. We tried two activation functions $$\sigma$$: the **sigmoid** and the **softplus**.

Training happens in three steps:

1. **Random start.** The weights are drawn from uniform distributions. The standard Xavier initialisation turned out to work poorly here.
2. **Pre-training.** The randomly initialised network has no physical shape, so it is first fitted to simple target functions, $$q^L e^{-\xi^2 q^2/2}$$, with a deliberately unphysical 50% D-state admixture.
3. **Energy minimisation.** The network then minimises the energy
   $$E = \langle \Psi \vert  \hat H \vert  \Psi \rangle / \langle \Psi \vert  \Psi \rangle$$
   with RMSprop for 250,000 iterations, computing gradients with PyTorch's automatic differentiation.

Because a single run can be lucky or unlucky, every result below is the mean and standard deviation of **50 independent runs** with different random seeds.

## How many hidden nodes do you need?

```plotly
{"data":[{"type":"scatter","mode":"lines+markers","name":"Sigmoid","legendgroup":"Sigmoid","showlegend":true,"visible":true,"x":[3.85,5.85,7.85,9.85,11.85,13.85,15.85,17.85,19.85],"y":[76.7,3.7,2.0,1.8,1.4,1.3,1.3,1.2,1.1],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[160.0,1.0,0.7,0.8,0.7,0.6,0.6,0.5,0.5],"visible":false,"thickness":1.5,"width":3,"color":"#257de0"},"line":{"color":"#257de0","width":2},"marker":{"color":"#257de0","size":8},"hovertemplate":"Sigmoid<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines+markers","name":"Softplus","legendgroup":"Softplus","showlegend":true,"visible":true,"x":[4.15,6.15,8.15,10.15,12.15,14.15,16.15,18.15,20.15],"y":[86.7,6.7,2.4,1.9,1.6,1.6,1.5,1.6,1.5],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[120.0,6.0,1.8,0.8,0.7,0.7,0.8,0.8,0.8],"visible":false,"thickness":1.5,"width":3,"color":"#f47230"},"line":{"color":"#f47230","width":2},"marker":{"color":"#f47230","size":8},"hovertemplate":"Softplus<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines","name":"exact","legendgroup":"exact","showlegend":false,"visible":true,"x":[3,21],"y":[null,null],"line":{"color":"#848b95","dash":"dash","width":1.5},"hoverinfo":"skip"},{"type":"scatter","mode":"lines+markers","name":"Sigmoid","legendgroup":"Sigmoid","showlegend":false,"visible":false,"x":[3.85,5.85,7.85,9.85,11.85,13.85,15.85,17.85,19.85],"y":[4.64,4.51,4.52,4.53,4.52,4.52,4.51,4.52,4.51],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[0.22,0.07,0.06,0.06,0.05,0.05,0.04,0.05,0.05],"visible":true,"thickness":1.5,"width":3,"color":"#257de0"},"line":{"color":"#257de0","width":2},"marker":{"color":"#257de0","size":8},"hovertemplate":"Sigmoid<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines+markers","name":"Softplus","legendgroup":"Softplus","showlegend":false,"visible":false,"x":[4.15,6.15,8.15,10.15,12.15,14.15,16.15,18.15,20.15],"y":[4.57,4.5,4.52,4.5,4.51,4.51,4.53,4.52,4.51],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[0.44,0.12,0.09,0.07,0.08,0.08,0.06,0.07,0.07],"visible":true,"thickness":1.5,"width":3,"color":"#f47230"},"line":{"color":"#f47230","width":2},"marker":{"color":"#f47230","size":8},"hovertemplate":"Softplus<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines","name":"exact","legendgroup":"exact","showlegend":false,"visible":false,"x":[3,21],"y":[4.51,4.51],"line":{"color":"#848b95","dash":"dash","width":1.5},"hoverinfo":"skip"},{"type":"scatter","mode":"lines+markers","name":"Sigmoid","legendgroup":"Sigmoid","showlegend":false,"visible":false,"x":[3.85,5.85,7.85,9.85,11.85,13.85,15.85,17.85,19.85],"y":[0.002,6e-05,2.7e-05,1.9e-05,1.5e-05,1.3e-05,1.1e-05,1e-05,8e-06],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[0.002,2e-05,7e-06,5e-06,4e-06,3e-06,4e-06,3e-06,3e-06],"visible":false,"thickness":1.5,"width":3,"color":"#257de0"},"line":{"color":"#257de0","width":2},"marker":{"color":"#257de0","size":8},"hovertemplate":"Sigmoid<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines+markers","name":"Softplus","legendgroup":"Softplus","showlegend":false,"visible":false,"x":[4.15,6.15,8.15,10.15,12.15,14.15,16.15,18.15,20.15],"y":[0.002,0.00017,5e-05,3.6e-05,3e-05,2.7e-05,2.5e-05,2.5e-05,2.4e-05],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[0.0016,0.00013,2.1e-05,7e-06,6e-06,4e-06,6e-06,4e-06,5e-06],"visible":false,"thickness":1.5,"width":3,"color":"#f47230"},"line":{"color":"#f47230","width":2},"marker":{"color":"#f47230","size":8},"hovertemplate":"Softplus<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines","name":"exact","legendgroup":"exact","showlegend":false,"visible":false,"x":[3,21],"y":[null,null],"line":{"color":"#848b95","dash":"dash","width":1.5},"hoverinfo":"skip"},{"type":"scatter","mode":"lines+markers","name":"Sigmoid","legendgroup":"Sigmoid","showlegend":false,"visible":false,"x":[3.85,5.85,7.85,9.85,11.85,13.85,15.85,17.85,19.85],"y":[0.005,5e-05,2.6e-05,2.6e-05,1.7e-05,1.4e-05,1.4e-05,1.8e-05,1.5e-05],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[0.01,4e-05,2.2e-05,2.1e-05,2e-05,1.4e-05,1.4e-05,1.7e-05,1.1e-05],"visible":false,"thickness":1.5,"width":3,"color":"#257de0"},"line":{"color":"#257de0","width":2},"marker":{"color":"#257de0","size":8},"hovertemplate":"Sigmoid<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines+markers","name":"Softplus","legendgroup":"Softplus","showlegend":false,"visible":false,"x":[4.15,6.15,8.15,10.15,12.15,14.15,16.15,18.15,20.15],"y":[0.007,0.00024,3.7e-05,1.9e-05,1.7e-05,1.9e-05,1.5e-05,1.9e-05,1.6e-05],"customdata":[4,6,8,10,12,14,16,18,20],"error_y":{"type":"data","array":[0.021,0.0002,3e-05,1e-05,1.2e-05,1.4e-05,1.1e-05,1.6e-05,1.4e-05],"visible":false,"thickness":1.5,"width":3,"color":"#f47230"},"line":{"color":"#f47230","width":2},"marker":{"color":"#f47230","size":8},"hovertemplate":"Softplus<br>N<sub>hid</sub> = %{customdata}<br>%{y}<extra></extra>"},{"type":"scatter","mode":"lines","name":"exact","legendgroup":"exact","showlegend":false,"visible":false,"x":[3,21],"y":[null,null],"line":{"color":"#848b95","dash":"dash","width":1.5},"hoverinfo":"skip"}],"layout":{"paper_bgcolor":"rgba(0,0,0,0)","plot_bgcolor":"rgba(0,0,0,0)","font":{"color":"#848b95"},"hoverlabel":{"align":"left","namelength":-1},"height":520,"margin":{"l":75,"r":15,"t":70,"b":120},"legend":{"orientation":"h","x":0,"y":-0.2,"yanchor":"top","xanchor":"left"},"xaxis":{"title":{"text":"hidden nodes, N<sub>hid</sub>"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"dtick":2,"range":[3,21]},"yaxis":{"title":{"text":"energy above exact, E − E<sub>exact</sub> (keV)"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log"},"updatemenus":[{"type":"buttons","direction":"right","x":0,"y":1.04,"xanchor":"left","yanchor":"bottom","showactive":true,"active":0,"pad":{"r":4,"t":0},"bgcolor":"rgba(0,0,0,0)","bordercolor":"#848b95","font":{"color":"#848b95"},"buttons":[{"label":"Energy","method":"update","args":[{"visible":[true,true,true,false,false,false,false,false,false,false,false,false]},{"yaxis":{"title":{"text":"energy above exact, E − E<sub>exact</sub> (keV)"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log","range":null,"autorange":true}}]},{"label":"D-state %","method":"update","args":[{"visible":[false,false,false,true,true,true,false,false,false,false,false,false]},{"yaxis":{"title":{"text":"D-state probability (%)"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"linear","range":[4.3,4.85],"autorange":false}}]},{"label":"S infidelity","method":"update","args":[{"visible":[false,false,false,false,false,false,true,true,true,false,false,false]},{"yaxis":{"title":{"text":"S-state infidelity 1 − F<sup>S</sup>"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log","range":null,"autorange":true}}]},{"label":"D infidelity","method":"update","args":[{"visible":[false,false,false,false,false,false,false,false,false,true,true,true]},{"yaxis":{"title":{"text":"D-state infidelity 1 − F<sup>D</sup>"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log","range":null,"autorange":true}}]}]}],"modebar":{"orientation":"v","remove":["lasso2d","select2d","autoScale2d"]}}}
```

*Results against the number of hidden nodes, for both activation functions; the two series are offset slightly to the left and right so they do not overlap. Use the buttons to switch between the energy (distance above the exact −2.2267 MeV, in keV, on a log scale), the D-state probability (exact value 4.51%, dashed line) and the infidelities $$1-\mathcal{F}^L$$ of each state with respect to the exact wavefunction. Error bars on the D-state probability show the spread over 50 runs. Hover for values. Data: Table 1 of [arXiv:1911.13092](https://arxiv.org/abs/1911.13092).*

A few things stand out:

- **Two hidden nodes already bind the deuteron**, by about 0.8 MeV (not shown in the table).
- **Four nodes** give a fidelity within 2% of perfect and an energy within about 5% of the exact value, with a large spread between runs.
- **Six nodes**, or 24 parameters, bring the energy within 10 keV (0.05%) and the fidelities above 99.97%. Other variational methods using the same interaction need a similar number of parameters (24–32) to reach the same accuracy.
- **Above ten nodes, nothing much changes.** The energy settles 1–2 keV above the exact value, and the spread between runs stays roughly constant.
- **The D-state probability** is off by only just over 0.1 percentage points from the exact 4.51% even with four nodes, and closer still with more. It is a by-product of the calculation, not something the network was trained on.

The sigmoid networks do slightly better than softplus ones, particularly for the S state, but the two activations agree qualitatively. That is reassuring: the result does not hinge on one design choice.

## Where the network goes wrong

If the network is so flexible, why does the energy never quite reach the exact value? Comparing wavefunctions point by point answers this. The agreement is excellent across almost all momenta, including the sign change of the S state. The visible failure is very close to the origin, $$q \lesssim 0.05$$ fm⁻¹. There, softplus networks overshoot the S state linearly and undershoot the D state.

The reason is the integration measure. Every integral in momentum space carries a factor of $$q^2$$:

$$
\langle \psi | \psi \rangle = \int_0^\infty dq\, q^2\, |\psi(q)|^2 .
$$

So the region near $$q=0$$ contributes almost nothing to the energy, and the optimiser feels no pressure to get the wavefunction right there. We argued that this is also why the spread between runs stays constant as the network grows: the extra freedom goes where it costs nothing. In an appendix we showed that this low-momentum spread is the largest anywhere, and that it grows with $$N_{\rm hid}$$ beyond about 20 nodes, a bias–variance trade-off that integrated quantities like the energy cannot see.

The $$q^2$$ factor also means the remaining keV-level gap in energy must come from finite momenta; a preliminary analysis placed it at roughly 2–10 fm⁻¹. Building the correct low-momentum behaviour, $$\psi^L(q) \propto q^L$$, into the ansatz could improve things near the origin. That would need an extra layer, against the minimal spirit of the study.

## What comes next

The deuteron is a one-body problem in disguise, so this is a proof of principle rather than a competitive method. Moving to heavier nuclei raises three challenges: building antisymmetry into the network, handling many configurations and three-nucleon forces, and dealing with arbitrary spin and isospin. The [follow-up paper](/posts/2022-05-25/deuteron-architectures-uncertainty/) tested deeper networks and a better error estimate on the same problem, and our later work moved on to [many fermions](/posts/2023-04-10/one-dimensional-trapped-fermions/).

<!-- TODO (your part): anything you found surprising, and a pointer to the code (https://github.com/jwtkeeble/machine-learning-the-deuteron). -->

## Read the paper

J. W. T. Keeble and A. Rios, *Machine learning the deuteron*, [Phys. Lett. B **809**, 135743 (2020)](https://www.sciencedirect.com/science/article/pii/S0370269320305463), [arXiv:1911.13092](https://arxiv.org/abs/1911.13092).

```bibtex
@article{keeble2020machine,
  title     = {Machine learning the deuteron},
  author    = {Keeble, J. W. T. and Rios, A.},
  journal   = {Physics Letters B},
  volume    = {809},
  pages     = {135743},
  year      = {2020},
  doi       = {10.1016/j.physletb.2020.135743},
  eprint    = {1911.13092},
  archivePrefix = {arXiv}
}
```
