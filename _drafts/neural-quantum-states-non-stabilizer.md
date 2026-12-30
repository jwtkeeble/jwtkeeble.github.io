---
title: "How 'magical' is a Neural Quantum State?"
date: 2026-08-19
permalink: /posts/2026-08-19/neural-quantum-states-non-stabilizer/
header:
  overlay_image: nqs-non-stabilizer/fig2-infidelity-vs-m2.png
  overlay_filter: 0.65
  teaser: nqs-non-stabilizer/fig2-infidelity-vs-m2.png
  title: 'Neural quantum states in non-stabilizer regimes'
tags:
  - neural-quantum-states
  - nuclear-structure
  - quantum-complexity
  - machine-learning
excerpt: "What quantum complexity can tell us about neural quantum states"
---

The use of Neural Quantum States (NQS) --- using neural networks to represent quantum many-body wavefunctions --- have become the gold standard of classical techniques over the past few years. However, the performance of NQS models in representing quantum many-body wavefunctions remains an open question.

In recent research with Alessandro Lovato (IFIC, University of Valencia) and Caroline Robin (Microsoft Quantum, Seattle), we demonstrate how the performance of an Restricted Boltzmann Machine (RBM) directly correlates with its non-stabilizerness and not the number of configurations, which directly highlights the role of quantum information science in analysing NQS.

<!-- TODO (your part): the plain-English one-line version of the result, if you want a subtitle here. -->

## Why ask this question?

A **neural quantum state** (NQS) represents a many-body wavefunction with a neural network: give it a configuration of particles and it returns that configuration's amplitude. NQS are known to capture states with very large entanglement, even in their simplest form, the restricted Boltzmann machine (RBM). So entanglement is not what limits them. Then what is?

Quantum information offers a natural candidate. Entanglement alone does not make a state hard to simulate: *stabilizer states* can be maximally entangled and are still easy for a classical computer. What makes a state genuinely complex is its distance from that family, its **non-stabilizerness**, or **magic**. If magic is what makes quantum states expensive in general, perhaps it is also what makes them hard for a neural network to compress.

Atomic nuclei are an ideal place to test this. They have two kinds of fermions, protons and neutrons, interacting through a strong and complicated force. Their configuration spaces grow extremely fast, and [we had already mapped](/posts/2024-09-18/quantum-magic-multipartite-entanglement/) how much magic and multi-nucleon entanglement their ground states contain.

## The set-up

**The interacting shell model.** We describe each nucleus as an inert core plus nucleons moving in a set of active orbitals. Here that is the *sd* shell: 12 proton and 12 neutron orbitals on top of an oxygen-16 core, with the well-tested USDB interaction. Exact diagonalisation in this space, the interacting shell model (ISM), gives the exact ground state $$\vert \Psi_{\rm ex}\rangle$$ to compare against. For the nuclei studied this means between 10 and 93,710 configurations.

**The network.** This is the first time NQS have been used in *second quantisation* for nuclei, an approach borrowed from quantum chemistry. Each of the 24 orbitals becomes a visible node of an RBM, holding the occupation of that orbital, $$n_i = \pm 1$$. The visible nodes connect to $$M = \alpha N$$ hidden nodes, and summing out the hidden nodes gives the amplitude

$$
\ln \langle n | \Psi_{\boldsymbol\theta} \rangle = \sum_i a_i n_i + \sum_{j=1}^{M} \ln \cosh\!\Big(b_j + \sum_i W_{ji} n_i\Big) + \text{const},
$$

with complex parameters $$\boldsymbol\theta = \{a, b, W\}$$. The hidden-unit density $$\alpha = 1, 2, 4, 8$$ sets the size: from 1,248 to 9,648 parameters.

**Two ways to train.** First, to measure pure *representational* power, we fit the network directly to the exact state by maximising the fidelity

$$
\mathcal{F}_{\boldsymbol\theta} = \frac{|\langle \Psi_{\boldsymbol\theta} | \Psi_{\rm ex}\rangle|^2}{\langle \Psi_{\boldsymbol\theta} | \Psi_{\boldsymbol\theta}\rangle} .
$$

Second, to test the realistic case where the exact answer is unknown, we minimise the energy by **variational Monte Carlo** (VMC) with stochastic reconfiguration. Configurations are sampled by Metropolis–Hastings moves that swap nucleons between orbitals, which preserve proton and neutron numbers, after an initial stage that fixes the desired $$J_z$$.

**Measuring magic.** We use the second stabilizer Rényi entropy $$\mathcal{M}_2$$ of the exact state, computed in [our earlier work](/posts/2024-09-18/quantum-magic-multipartite-entanglement/) with the same orbital-to-qubit mapping.

{% include figures/sd-shell.html %}

## The key result

When the network has fewer parameters than the state has configurations, **the nuclei with more magic are the ones it learns worst**, and the number of configurations alone does not predict this.

{% include figures/nqs-infidelity.html %}

With $$\alpha=1$$ (1,248 parameters), every nucleus with up to about that many configurations is reproduced with fidelity above 99.6%. Beyond that threshold the fidelity drops, and at fixed problem size it drops further for states with more magic. The cleanest example is a pair of nuclei with *identical* problem size:

| nucleus | configurations | $$\mathcal{M}_2$$ | $$\mathcal{F}$$ ($$\alpha=1$$) | $$\mathcal{F}$$ ($$\alpha=8$$) |
|---|---|---|---|---|
| oxygen-26 | 14 | 0.31 | 1.000 | 1.000 |
| neon-20 | 640 | 8.38 | 0.997 | 1.000 |
| neon-21 | 1,736 | 8.88 | 0.922 | 1.000 |
| sodium-23 | 11,940 | 10.03 | 0.707 | 0.972 |
| **sulphur-32** | **28,503** | **5.79** | **0.813** | **0.952** |
| **magnesium-24** | **28,503** | **10.60** | **0.585** | **0.895** |
| magnesium-26 | 51,630 | 7.09 | 0.738 | 0.929 |
| silicon-28 | 93,710 | 8.11 | 0.640 | 0.872 |

*Fidelity of the fidelity-maximised RBM. Sulphur-32 and magnesium-24 have exactly the same number of configurations, but magnesium-24 has nearly twice the magic and is learned far worse. Data: supplemental material of [arXiv:2603.28646](https://arxiv.org/abs/2603.28646).*

Magnesium-24 has the most magic of any *sd*-shell nucleus and the lowest fidelity. It is also one of the most strongly deformed nuclei in the shell. Adding hidden units improves every nucleus, but the correlation with magic persists at every $$\alpha$$. The paper notes slight exceptions around sulphur-32, a nucleus with a large amount of *non-local* magic. Even at $$\alpha=8$$ the worst wavefunction, silicon-28, is within 13% in fidelity, using a network with only about 10% as many parameters as the state has configurations.

{% include figures/nqs-nuclear-chart.html %}

Two cross-checks support the picture. Simple entanglement measures, such as single-orbital entropies, show no comparable correlation with accuracy. Multi-nucleon *proton–neutron* entanglement does: the fidelity tracks the summed proton–neutron 8-tangles, but not the pure-proton or pure-neutron ones. That fits our earlier finding that proton–neutron entanglement and magic go hand in hand in these nuclei. And the trained networks systematically *underestimate* the magic of the exact state, while they sometimes overestimate its entanglement.

## Training on energy alone

In real applications the exact state is unknown, so the network must be trained by minimising the energy. The same pattern appears:

```plotly
{"data":[{"type":"scatter","mode":"markers","name":"α = 2","visible":true,"x":[0.081,0.107,0.309,0.312,1.2,1.774,0.395,0.968,4.191,0.284,0.289,1.199,0.52,1.21,0.524,0.533,1.498,1.94,1.804,1.961,0.472,0.702,5.545,0.514,1.425,0.92,3.105,6.052,1.811,2.552,1.252,4.536,2.733,4.196,8.379,1.174,2.913,1.702,2.83,1.815,2.375,1.371,2.651,3.149,3.988,8.881,3.049,8.087,3.391,3.606,4.025,7.828,3.574,5.993,5.323,3.313,4.011,3.877,5.182,4.3,6.762,3.896,5.256,10.03,3.995,4.107,5.147,4.67,4.389,6.171,5.793,6.435,10.598,5.311,8.512,5.153,6.121,5.281,5.494,7.085,6.838,4.93,5.988,8.113],"y":[8.310000000000001e-10,2.73e-13,4.42e-10,1.56e-10,1.85e-11,6.45e-10,3.5099999999999998e-12,3.2e-11,6.29e-10,3.37e-10,2.37e-07,5.07e-06,0.000373,9.9e-07,5.12e-08,9.48e-06,6.079999999999999e-07,2.32e-10,6.440000000000001e-05,3.02e-06,2.9100000000000002e-08,1.62e-06,0.000303,7.81e-05,0.0014,2.0099999999999996e-07,3.16e-05,1.04e-05,5.67e-05,0.00037000000000000005,0.00017700000000000002,3.33e-05,0.00157,2.5300000000000002e-05,7.76e-07,6.85e-05,6.290000000000001e-05,0.0017800000000000001,0.000593,0.000196,0.000188,0.000226,0.000254,0.00037400000000000004,0.000302,0.00523,0.0005740000000000001,0.0242,0.0015500000000000002,0.00229,0.0014,0.0197,0.00122,0.00751,0.0024700000000000004,0.0015500000000000002,0.00505,0.00202,0.008740000000000001,0.005690000000000001,0.0173,0.0033,0.0053,0.022400000000000003,0.0068,0.004240000000000001,0.013600000000000001,0.00434,0.004860000000000001,0.0143,0.00819,0.013700000000000002,0.049800000000000004,0.01,0.0256,0.0085,0.016399999999999998,0.013500000000000002,0.012,0.0248,0.0183,0.010700000000000001,0.0139,0.022400000000000003],"customdata":[["³⁸K","10",1.0],["²⁸F","10",1.0],["²⁶O","14",1.0],["³⁸Ar","14",1.0],["³⁰Ne","14",1.0],["¹⁸O","14",1.0],["³¹Na","22",1.0],["¹⁹O","22",1.0],["¹⁸F","25",1.0],["³⁷Cl","32",1.0],["²⁵O","32",1.0],["²⁷F","79",1.0],["³³Al","80",0.996],["²¹O","80",1.0],["²⁴O","81",1.0],["³⁶S","81",1.0],["³²Mg","81",1.0],["²⁰O","81",1.0],["³⁷Ar","109",0.999],["²⁹Ne","109",1.0],["³⁵P","119",1.0],["²³O","119",1.0],["¹⁹F","128",0.988],["³⁴Si","142",0.999],["²²O","142",0.997],["³⁶Cl","303",1.0],["³⁰Na","303",0.999],["²⁰F","303",1.0],["²⁶F","369",0.998],["²²F","526",0.999],["²⁵F","579",0.999],["²¹F","579",1.0],["²⁸Ne","640",0.986],["³⁶Ar","640",0.999],["²⁰Ne","640",1.0],["³⁵S","732",0.999],["³¹Mg","732",1.0],["²⁴F","787",0.993],["²³F","1,068",0.998],["³⁴P","1,222",0.997],["³²Al","1,222",0.998],["³³Si","1,322",0.998],["²⁹Na","1,395",0.998],["²⁷Ne","1,736",0.998],["³⁵Cl","1,736",0.995],["²¹Ne","1,736",0.744],["³⁴Cl","3,968",0.986],["²²Na","3,968",0.625],["³⁴S","4,206",0.977],["²⁶Ne","4,206",0.989],["³⁰Mg","4,206",0.99],["²²Ne","4,206",0.823],["³¹Al","4,882",0.99],["²³Ne","4,882",0.952],["²⁸Na","5,052",0.96],["³³P","6,457",0.977],["²⁵Ne","6,457",0.974],["³²Si","7,562",0.981],["²⁴Ne","7,562",0.961],["²⁷Na","10,014",0.958],["²⁴Na","10,435",0.863],["³³S","11,940",0.929],["²⁹Mg","11,940",0.948],["²³Na","11,940",0.374],["²⁶Na","14,099",0.949],["³⁰Al","14,099",0.926],["²⁵Na","18,411",0.895],["³²P","19,728",0.737],["³¹Si","21,713",0.925],["²⁶Al","26,914",0.853],["³²S","28,503",0.781],["²⁸Mg","28,503",0.862],["²⁴Mg","28,503",0.375],["²⁹Al","34,971",0.893],["²⁵Mg","34,971",0.627],["³¹P","44,133",0.828],["²⁷Mg","44,133",0.825],["²⁸Al","49,884",0.798],["³⁰Si","51,630",0.82],["²⁶Mg","51,630",0.708],["²⁷Al","64,299",0.739],["³⁰P","67,251",0.834],["²⁹Si","80,115",0.772],["²⁸Si","93,710",0.578]],"marker":{"size":9,"color":[1.0,1.0,1.146,1.146,1.146,1.146,1.342,1.342,1.398,1.505,1.505,1.898,1.903,1.903,1.908,1.908,1.908,1.908,2.037,2.037,2.076,2.076,2.107,2.152,2.152,2.481,2.481,2.481,2.567,2.721,2.763,2.763,2.806,2.806,2.806,2.865,2.865,2.896,3.029,3.087,3.087,3.121,3.145,3.24,3.24,3.24,3.599,3.599,3.624,3.624,3.624,3.624,3.689,3.689,3.703,3.81,3.81,3.879,3.879,4.001,4.018,4.077,4.077,4.077,4.149,4.149,4.265,4.295,4.337,4.43,4.455,4.455,4.455,4.544,4.544,4.645,4.645,4.698,4.713,4.713,4.808,4.828,4.904,4.972],"colorscale":[[0,"#e9f2fd"],[0.25,"#9dc8f7"],[0.5,"#519ced"],[0.75,"#2370cd"],[1,"#0e3d7e"]],"cmin":1,"cmax":5,"colorbar":{"title":{"text":"N<sub>conf</sub>"},"tickvals":[1,2,3,4,5],"ticktext":["10","100","10³","10⁴","10⁵"],"thickness":12,"outlinewidth":0,"len":0.62,"y":0,"yanchor":"bottom"},"line":{"width":1,"color":"rgba(132,139,149,0.8)"}},"hovertemplate":"%{customdata[0]}<br>configurations: %{customdata[1]}<br>M₂ = %{x}<br>energy error %{y:.2e}<br>fidelity %{customdata[2]}<extra></extra>"},{"type":"scatter","mode":"markers","name":"α = 4","visible":false,"x":[0.081,0.107,0.309,0.312,1.2,1.774,0.395,0.968,4.191,0.284,0.289,1.199,0.52,1.21,0.524,0.533,1.498,1.94,1.804,1.961,0.472,0.702,5.545,0.514,1.425,0.92,3.105,6.052,1.811,2.552,1.252,4.536,2.733,4.196,8.379,1.174,2.913,1.702,2.83,1.815,2.375,1.371,2.651,3.149,3.988,8.881,3.049,8.087,3.391,3.606,4.025,7.828,3.574,5.993,5.323,3.313,4.011,3.877,5.182,4.3,6.762,3.896,5.256,10.03,3.995,4.107,5.147,4.67,4.389,6.171,5.793,6.435,10.598,5.311,8.512,5.153,6.121,5.281,5.494,7.085,6.838,4.93,5.988,8.113],"y":[6.55e-09,8.09e-14,6.9699999999999996e-12,3.9299999999999996e-11,1.9299999999999997e-11,1.18e-09,1.3400000000000001e-12,4.98e-12,2.55e-09,1.85e-10,5.15e-11,4.35e-10,0.000141,1.35e-06,2.8999999999999998e-08,6.400000000000001e-10,1.34e-06,2.82e-09,7.129999999999999e-11,1.8400000000000003e-08,0.00017700000000000002,1.2199999999999998e-07,0.000877,4.1900000000000005e-08,0.0009029999999999999,1.55e-07,3.37e-07,1.5199999999999998e-06,1.2e-05,1.3000000000000001e-05,1.11e-06,2.1e-06,1.1900000000000001e-05,7.03e-06,2.64e-08,2.74e-06,1.2e-06,1.3100000000000002e-05,0.00014900000000000002,9.36e-05,0.000116,6.469999999999999e-06,5.530000000000001e-05,0.00015800000000000002,6.02e-05,0.00463,0.00038500000000000003,0.0044800000000000005,0.000985,0.00116,0.000742,0.006240000000000001,0.000562,0.0029900000000000005,0.00135,0.00117,0.00256,0.00116,0.00381,0.00318,0.0076,0.00232,0.00304,0.016399999999999998,0.005030000000000001,0.00269,0.00875,0.00304,0.00327,0.009710000000000002,0.0064800000000000005,0.009380000000000001,0.0404,0.00697,0.0189,0.00658,0.0117,0.00979,0.00893,0.0189,0.0147,0.00779,0.011200000000000002,0.0191],"customdata":[["³⁸K","10",1.0],["²⁸F","10",1.0],["²⁶O","14",1.0],["³⁸Ar","14",1.0],["³⁰Ne","14",1.0],["¹⁸O","14",1.0],["³¹Na","22",1.0],["¹⁹O","22",1.0],["¹⁸F","25",1.0],["³⁷Cl","32",1.0],["²⁵O","32",1.0],["²⁷F","79",1.0],["³³Al","80",0.998],["²¹O","80",1.0],["²⁴O","81",1.0],["³⁶S","81",1.0],["³²Mg","81",1.0],["²⁰O","81",1.0],["³⁷Ar","109",1.0],["²⁹Ne","109",1.0],["³⁵P","119",0.998],["²³O","119",1.0],["¹⁹F","128",0.73],["³⁴Si","142",1.0],["²²O","142",0.997],["³⁶Cl","303",1.0],["³⁰Na","303",1.0],["²⁰F","303",1.0],["²⁶F","369",1.0],["²²F","526",1.0],["²⁵F","579",1.0],["²¹F","579",1.0],["²⁸Ne","640",1.0],["³⁶Ar","640",1.0],["²⁰Ne","640",1.0],["³⁵S","732",1.0],["³¹Mg","732",1.0],["²⁴F","787",1.0],["²³F","1,068",1.0],["³⁴P","1,222",0.998],["³²Al","1,222",0.998],["³³Si","1,322",0.999],["²⁹Na","1,395",0.999],["²⁷Ne","1,736",0.999],["³⁵Cl","1,736",0.999],["²¹Ne","1,736",0.285],["³⁴Cl","3,968",0.994],["²²Na","3,968",0.925],["³⁴S","4,206",0.988],["²⁶Ne","4,206",0.995],["³⁰Mg","4,206",0.995],["²²Ne","4,206",0.976],["³¹Al","4,882",0.995],["²³Ne","4,882",0.989],["²⁸Na","5,052",0.99],["³³P","6,457",0.986],["²⁵Ne","6,457",0.989],["³²Si","7,562",0.99],["²⁴Ne","7,562",0.985],["²⁷Na","10,014",0.979],["²⁴Na","10,435",0.907],["³³S","11,940",0.955],["²⁹Mg","11,940",0.969],["²³Na","11,940",0.466],["²⁶Na","14,099",0.967],["³⁰Al","14,099",0.949],["²⁵Na","18,411",0.941],["³²P","19,728",0.278],["³¹Si","21,713",0.957],["²⁶Al","26,914",0.911],["³²S","28,503",0.836],["²⁸Mg","28,503",0.929],["²⁴Mg","28,503",0.492],["²⁹Al","34,971",0.932],["²⁵Mg","34,971",0.691],["³¹P","44,133",0.877],["²⁷Mg","44,133",0.879],["²⁸Al","49,884",0.875],["³⁰Si","51,630",0.879],["²⁶Mg","51,630",0.801],["²⁷Al","64,299",0.799],["³⁰P","67,251",0.884],["²⁹Si","80,115",0.827],["²⁸Si","93,710",0.657]],"marker":{"size":9,"color":[1.0,1.0,1.146,1.146,1.146,1.146,1.342,1.342,1.398,1.505,1.505,1.898,1.903,1.903,1.908,1.908,1.908,1.908,2.037,2.037,2.076,2.076,2.107,2.152,2.152,2.481,2.481,2.481,2.567,2.721,2.763,2.763,2.806,2.806,2.806,2.865,2.865,2.896,3.029,3.087,3.087,3.121,3.145,3.24,3.24,3.24,3.599,3.599,3.624,3.624,3.624,3.624,3.689,3.689,3.703,3.81,3.81,3.879,3.879,4.001,4.018,4.077,4.077,4.077,4.149,4.149,4.265,4.295,4.337,4.43,4.455,4.455,4.455,4.544,4.544,4.645,4.645,4.698,4.713,4.713,4.808,4.828,4.904,4.972],"colorscale":[[0,"#e9f2fd"],[0.25,"#9dc8f7"],[0.5,"#519ced"],[0.75,"#2370cd"],[1,"#0e3d7e"]],"cmin":1,"cmax":5,"colorbar":{"title":{"text":"N<sub>conf</sub>"},"tickvals":[1,2,3,4,5],"ticktext":["10","100","10³","10⁴","10⁵"],"thickness":12,"outlinewidth":0,"len":0.62,"y":0,"yanchor":"bottom"},"line":{"width":1,"color":"rgba(132,139,149,0.8)"}},"hovertemplate":"%{customdata[0]}<br>configurations: %{customdata[1]}<br>M₂ = %{x}<br>energy error %{y:.2e}<br>fidelity %{customdata[2]}<extra></extra>"},{"type":"scatter","mode":"markers","name":"α = 8","visible":false,"x":[0.081,0.107,0.309,0.312,1.2,1.774,0.395,0.968,4.191,0.284,0.289,1.199,0.52,1.21,0.524,0.533,1.498,1.94,1.804,1.961,0.472,0.702,5.545,0.514,1.425,0.92,3.105,6.052,1.811,2.552,1.252,4.536,2.733,4.196,8.379,1.174,2.913,1.702,2.83,1.815,2.375,1.371,2.651,3.149,3.988,8.881,3.049,8.087,3.391,3.606,4.025,7.828,3.574,5.993,5.323,3.313,4.011,3.877,5.182,4.3,6.762,3.896,5.256,10.03,3.995,4.107,5.147,4.67,4.389,6.171,5.793,6.435,10.598,5.311,8.512,5.153,6.121,5.281,5.494,7.085,6.838,4.93,5.988,8.113],"y":[1.8200000000000001e-09,4.0800000000000003e-13,1.08e-08,1.66e-11,3.73e-10,5.33e-11,5.0499999999999994e-11,4.95e-10,7.55e-10,1.6000000000000003e-09,3.57e-09,1.59e-07,3.8399999999999994e-07,1.8300000000000002e-08,6.28e-06,3.09e-09,3.3500000000000003e-10,7.43e-10,1.973e-11,2.4300000000000004e-10,2.2599999999999997e-08,5.37e-07,4.38e-05,1.46e-06,8e-08,3.12e-07,4.929999999999999e-06,1.1899999999999998e-06,8.720000000000002e-05,5.0899999999999995e-06,5.3200000000000006e-05,6.809999999999999e-06,3.27e-05,0.000294,2.4e-07,4.6200000000000005e-05,3.3600000000000004e-05,7.010000000000001e-05,4.89e-05,0.000125,0.000143,7.510000000000001e-05,5.17e-05,0.000349,0.00149,0.000303,0.000471,0.0025299999999999997,0.00031400000000000004,0.000942,0.000978,0.00663,0.000386,0.00193,0.000767,0.00076,0.001,0.000606,0.00334,0.00177,0.00394,0.00163,0.00191,0.012700000000000001,0.00391,0.00691,0.005070000000000001,0.0024100000000000002,0.00223,0.00696,0.0046,0.006940000000000001,0.028900000000000002,0.00475,0.0168,0.00566,0.00844,0.0058200000000000005,0.0071200000000000005,0.016,0.0116,0.00595,0.00953,0.015300000000000001],"customdata":[["³⁸K","10",1.0],["²⁸F","10",1.0],["²⁶O","14",1.0],["³⁸Ar","14",1.0],["³⁰Ne","14",1.0],["¹⁸O","14",1.0],["³¹Na","22",1.0],["¹⁹O","22",1.0],["¹⁸F","25",1.0],["³⁷Cl","32",1.0],["²⁵O","32",1.0],["²⁷F","79",1.0],["³³Al","80",1.0],["²¹O","80",1.0],["²⁴O","81",1.0],["³⁶S","81",1.0],["³²Mg","81",1.0],["²⁰O","81",1.0],["³⁷Ar","109",1.0],["²⁹Ne","109",1.0],["³⁵P","119",1.0],["²³O","119",1.0],["¹⁹F","128",0.985],["³⁴Si","142",1.0],["²²O","142",1.0],["³⁶Cl","303",1.0],["³⁰Na","303",0.999],["²⁰F","303",1.0],["²⁶F","369",0.999],["²²F","526",1.0],["²⁵F","579",1.0],["²¹F","579",1.0],["²⁸Ne","640",1.0],["³⁶Ar","640",0.996],["²⁰Ne","640",1.0],["³⁵S","732",0.999],["³¹Mg","732",0.999],["²⁴F","787",1.0],["²³F","1,068",1.0],["³⁴P","1,222",0.998],["³²Al","1,222",0.997],["³³Si","1,322",0.999],["²⁹Na","1,395",1.0],["²⁷Ne","1,736",0.998],["³⁵Cl","1,736",0.952],["²¹Ne","1,736",0.977],["³⁴Cl","3,968",0.992],["²²Na","3,968",0.953],["³⁴S","4,206",0.996],["²⁶Ne","4,206",0.995],["³⁰Mg","4,206",0.992],["²²Ne","4,206",0.965],["³¹Al","4,882",0.997],["²³Ne","4,882",0.993],["²⁸Na","5,052",0.984],["³³P","6,457",0.992],["²⁵Ne","6,457",0.994],["³²Si","7,562",0.995],["²⁴Ne","7,562",0.988],["²⁷Na","10,014",0.989],["²⁴Na","10,435",0.977],["³³S","11,940",0.972],["²⁹Mg","11,940",0.982],["²³Na","11,940",0.55],["²⁶Na","14,099",0.978],["³⁰Al","14,099",0.709],["²⁵Na","18,411",0.968],["³²P","19,728",0.358],["³¹Si","21,713",0.972],["²⁶Al","26,914",0.941],["³²S","28,503",0.887],["²⁸Mg","28,503",0.946],["²⁴Mg","28,503",0.799],["²⁹Al","34,971",0.956],["²⁵Mg","34,971",0.87],["³¹P","44,133",0.899],["²⁷Mg","44,133",0.924],["²⁸Al","49,884",0.936],["³⁰Si","51,630",0.911],["²⁶Mg","51,630",0.837],["²⁷Al","64,299",0.852],["³⁰P","67,251",0.896],["²⁹Si","80,115",0.865],["²⁸Si","93,710",0.745]],"marker":{"size":9,"color":[1.0,1.0,1.146,1.146,1.146,1.146,1.342,1.342,1.398,1.505,1.505,1.898,1.903,1.903,1.908,1.908,1.908,1.908,2.037,2.037,2.076,2.076,2.107,2.152,2.152,2.481,2.481,2.481,2.567,2.721,2.763,2.763,2.806,2.806,2.806,2.865,2.865,2.896,3.029,3.087,3.087,3.121,3.145,3.24,3.24,3.24,3.599,3.599,3.624,3.624,3.624,3.624,3.689,3.689,3.703,3.81,3.81,3.879,3.879,4.001,4.018,4.077,4.077,4.077,4.149,4.149,4.265,4.295,4.337,4.43,4.455,4.455,4.455,4.544,4.544,4.645,4.645,4.698,4.713,4.713,4.808,4.828,4.904,4.972],"colorscale":[[0,"#e9f2fd"],[0.25,"#9dc8f7"],[0.5,"#519ced"],[0.75,"#2370cd"],[1,"#0e3d7e"]],"cmin":1,"cmax":5,"colorbar":{"title":{"text":"N<sub>conf</sub>"},"tickvals":[1,2,3,4,5],"ticktext":["10","100","10³","10⁴","10⁵"],"thickness":12,"outlinewidth":0,"len":0.62,"y":0,"yanchor":"bottom"},"line":{"width":1,"color":"rgba(132,139,149,0.8)"}},"hovertemplate":"%{customdata[0]}<br>configurations: %{customdata[1]}<br>M₂ = %{x}<br>energy error %{y:.2e}<br>fidelity %{customdata[2]}<extra></extra>"}],"layout":{"paper_bgcolor":"rgba(0,0,0,0)","plot_bgcolor":"rgba(0,0,0,0)","font":{"color":"#848b95"},"hoverlabel":{"align":"left","namelength":-1},"height":480,"margin":{"l":80,"r":15,"t":70,"b":60},"legend":{"orientation":"h","x":0,"y":1.02,"yanchor":"bottom"},"xaxis":{"title":{"text":"non-stabilizerness of the exact state, M₂"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false},"yaxis":{"title":{"text":"relative energy error |E − E<sub>exact</sub>| / |E<sub>exact</sub>|"},"gridcolor":"rgba(128,128,128,0.25)","zeroline":false,"type":"log","exponentformat":"power"},"updatemenus":[{"type":"buttons","direction":"right","x":0,"y":1.06,"xanchor":"left","yanchor":"bottom","showactive":true,"active":0,"pad":{"r":4,"t":0},"bgcolor":"rgba(0,0,0,0)","bordercolor":"#848b95","font":{"color":"#848b95"},"buttons":[{"label":"α = 2","method":"update","args":[{"visible":[true,false,false]}]},{"label":"α = 4","method":"update","args":[{"visible":[false,true,false]}]},{"label":"α = 8","method":"update","args":[{"visible":[false,false,true]}]}]}],"showlegend":false,"modebar":{"orientation":"v","remove":["lasso2d","select2d","autoScale2d"]}}}
```

*Relative energy error of the RBM after VMC energy minimisation, against the magic of the exact state. Colour shows the number of configurations. Switch network size with the buttons (α = 2, 4, 8 means 2,448, 4,848 and 9,648 parameters); hover for each nucleus, its configuration count and the fidelity of the trained state. Data: supplemental tables of [arXiv:2603.28646](https://arxiv.org/abs/2603.28646).*

Energies come out within 5% for $$\alpha=2$$ and within 3% for $$\alpha=8$$, with the largest errors again at large magic (magnesium-24 is the worst case). The wavefunctions themselves are harder to get right this way: fidelities are lower than with direct fitting. That is a known feature of high-dimensional variational problems, whose energy landscapes can be very flat. Nuclei with an odd number of protons or neutrons are particularly troublesome. Fluorine-19, neon-21, sodium-23 and phosphorus-32 have first excited states only 77–399 keV above the ground state, compared with 1.5–2 MeV for typical even-even nuclei, and the optimiser often settles on a mixture of the two. Neon-21 at $$\alpha=4$$, with fidelity 0.29 despite an energy error of only 0.5%, is an example.

## Why might magic matter?

<!-- TODO (your part): your own intuition for the mechanism. Some threads from the paper you could draw on:
  - Stabilizer states have amplitudes of equal magnitude and simple phases on a structured set of configurations; low-magic states are close to that and highly compressible.
  - An RBM's parameters scale as alpha*N^2, so once N_conf exceeds N_theta the network must compress, and magic measures how incompressible the amplitude/sign structure is.
  - Magic correlates with multi-proton-neutron entanglement, which is generated by the p-n interaction. -->

## Caveats and what's next

- **One architecture.** The RBM is the simplest NQS. More expressive networks, such as Vision Transformers, may push the threshold, and it will be interesting to see whether magic still sets the difficulty.
- **One shell.** The study covers *sd*-shell nuclei with up to about $$10^5$$ configurations, where exact answers are available. The real target is much larger spaces where they are not.
- **Basis dependence.** Magic depends on the basis. Choosing a basis that lowers the complexity of the state, or starting the network from a stabilizer state, could make training easier. A [companion study of non-local magic](/posts/2026-12-08/nonlocal-magic-nuclei/) looks at the part of the magic that no single-species basis change can remove.

## Takeaways

- Neural networks can represent medium-mass nuclear ground states in second quantisation, the first NQS calculations of nuclei beyond light systems.
- Once the network must compress, **magic, not problem size, predicts how hard a nucleus is to learn**.
- Quantum-information measures are useful diagnostics for classical machine-learning methods, not just for quantum computers.

## Read the paper

J. W. T. Keeble, A. Lovato and C. E. P. Robin, *Neural quantum states in non-stabilizer regimes: benchmarks with atomic nuclei*, [arXiv:2603.28646](https://arxiv.org/abs/2603.28646).

```bibtex
@article{Keeble_2026,
  author        = {Keeble, James W. T. and Lovato, Alessandro and Robin, Caroline E. P.},
  title         = {Neural Quantum States in Non-Stabilizer Regimes: Benchmarks with Atomic Nuclei},
  eprint        = {2603.28646},
  archivePrefix = {arXiv},
  primaryClass  = {nucl-th},
  year          = {2026},
  url           = {https://arxiv.org/abs/2603.28646}
}
```
