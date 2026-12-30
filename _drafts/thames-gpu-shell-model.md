---
title: "THAMES: A Julia/CUDA Shellmodel code built with Claude Opus 5.5"
date: 2026-12-07
permalink: /posts/2026-12-07/thames-gpu-shell-model/
header:
  overlay_image: /images/thames/roofline_timeline_dark.png
  overlay_filter: 0.65
  teaser: /images/thames/roofline_timeline_dark.png
  title: 'THAMES: GPU nuclear shell-model diagonalisation'
tags:
  - nuclear-structure
  - shell-model
  - gpu
  - julia
  - hpc
  - llm-assisted-development
excerpt: "How THAMES compares to the BIGSTICK and KSHELL Nuclear Shell Model (NSM) codes for computing ground-state eigenstates in terms of accuracy and throughput in a CUDA-based eigensolver built with Opus 5.5"
---

<!-- TODO: opening paragraph (2-3 sentences): what THAMES is and the headline result.
     Numbers you already have: 52Fe pf/gxpf1a, dim 109,954,620; kernel 1.78 s -> 0.62 s per matvec (2.9x);
     27% -> 79% of FP64 peak; full solve 172 s -> 54 s (3.2x) on an RTX 5080 laptop GPU. -->

## What is the nuclear shell model?

Protons and neutrons occupy orbitals inside a nucleus, much as electrons do in an atom. The interacting shell model splits these orbitals into a **core**, which is completely filled and left alone, and an **active space**, usually one shell, which is partly filled. Only the nucleons in the active space move around, and they interact through

$$
\hat{H} = \sum_a \varepsilon_a\, c^\dagger_a c_a + \frac{1}{4}\sum_{abcd} \tilde{v}_{ab,cd}\, c^\dagger_a c^\dagger_b c_d c_c ,
$$

where $$c^\dagger_a$$ ($$c_a$$) creates (removes) a nucleon in orbital $$a$$. The first term is the energy of each nucleon on its own, and the second moves pairs of nucleons between orbitals. The numbers $$\varepsilon_a$$ and $$\tilde{v}_{ab,cd}$$ are chosen to reproduce low-energy experimental data.

Solving the model exactly means listing every allowed arrangement of the nucleons, writing $$\hat{H}$$ as a matrix over those arrangements and diagonalising it (quantum chemists will recognise complete active-space configuration interaction). In the *m-scheme* each orbital has a fixed angular-momentum projection, so we only need arrangements with the right number of protons and neutrons and the same total projection $$M$$.

The *sd*-shell has 12 proton and 12 neutron orbitals, which gives at most about $$10^5$$ arrangements:

{% include figures/sd-shell.html %}

That number grows combinatorially with the size of the active space. Taking the nucleus in the middle of each space, where the count is largest:

| active space | core | interaction | orbitals (protons + neutrons) | nucleus | arrangements ($$M=0$$) |
|---|---|---|---|---|---|
| *sd* | oxygen-16 | USDB | 12 + 12 | silicon-28 | 93,710 |
| *pf* | calcium-40 | GXPF1A | 20 + 20 | zinc-60 | 2,292,604,744 |
| *sd* + *pf* | oxygen-16 | SDPF-MU | 32 + 32 | chromium-48 | 10,588,222,945,231,460 |

The last row, about $$10^{16}$$, counts positive-parity states with no restriction on how many nucleons jump from *sd* to *pf*. Storing a single vector that long in single precision would take about 42 petabytes. Just one vector would fill about 300,000 of NVIDIA's H200 NVL GPUs, each with 141 GB of memory. So spaces like this, and the larger ones needed for heavy nuclei, are out of reach of exact diagonalisation even on the largest supercomputers. This limit is what motivates approximations such as [neural-network quantum states](https://arxiv.org/abs/2603.28646), and also faster exact codes.


## So why build THAMES?

<!-- TODO
- M-scheme dimensions grow combinatorially; 52Fe is already ~1.1e8, and THAMES targets up to 1e11.
- BIGSTICK and KSHELL are mature CPU codes. What does a GPU change?
- Why Julia + CUDA.jl? -->

## How THAMES works

We only want the few lowest states, so there is no need to diagonalise the whole matrix. The Lanczos algorithm builds up a small set of vectors, one for each multiplication of the matrix with a vector (a *matvec*), and finds the best approximate states within that set. Each vector for iron-52 has about 110 million entries, so only a limited number fit in GPU memory. When the space is full, *thick-restart* Lanczos squeezes it down to the most useful combinations and carries on, rather than starting again.

{% include figures/thick-restart.html %}

<!-- TODO
- Thick-restarted Lanczos; the matvec is the cost.
- Proton/neutron blocks split the matvec into PP, NN and PN terms. PN is ~74% of the multiply-adds (101G of 136G per matvec).
- Why the matvec is a memory-bound gather, not a dense GEMM. -->

## Validation against KSHELL and BIGSTICK

A fast code is only useful if it is right, so THAMES is checked against two established shell-model codes, [KSHELL](https://github.com/jorgenem/kshell_public) and [BIGSTICK](https://github.com/cwjsdsu/BigstickPublick), with all three solving the same Hamiltonian. For each case we compare the basis dimension and, state by state, the energy $$E$$, angular momentum $$J$$ and isospin $$T$$ of the lowest states.

The two references differ in precision. KSHELL works in double precision (FP64) and is accurate to about $$10^{-7}$$ MeV, although the energies compared here are recorded only to $$10^{-6}$$ MeV. BIGSTICK uses single precision (FP32), and a case passes if its energies agree to better than $$2 \times 10^{-4}$$ MeV, our pass limit.

| | KSHELL | BIGSTICK |
|---|---|---|
| cases in agreement | 26 of 26 | 53 of 53 |
| states compared | 260 | 265 |
| largest difference in $$E$$ (MeV) | $$2.8 \times 10^{-6}$$ | $$6.5 \times 10^{-5}$$ |
| largest difference in $$J$$ | $$3.5 \times 10^{-7}$$ | $$3.5 \times 10^{-7}$$ |
| largest difference in $$T$$ | $$9 \times 10^{-8}$$ | $$4 \times 10^{-8}$$ |
| largest dimension | 2,843,770 | 2,843,770 |

The cases cover the *p*, *sd*, *pf* and *pfg* spaces (KSHELL also *sd* + *pf*), with even-even, odd-mass and odd-odd nuclei. Of the 53 BIGSTICK cases, 45 agree to better than $$10^{-5}$$ MeV. The largest differences are in nuclei near the end of the *sd* shell (potassium-38, argon-37 and chlorine-35), and come from BIGSTICK's single-precision matrix elements: an exact diagonalisation in double precision agrees with THAMES to $$1.2 \times 10^{-5}$$ MeV.

As an example, here are the five lowest states of chromium-48 (*pf* shell, GXPF1A, dimension 1,963,461). All three codes give the same $$J$$ and $$T$$:

| $$J$$ | $$T$$ | THAMES (MeV) | KSHELL (MeV) | BIGSTICK (MeV) |
|---|---|---|---|---|
| 0 | 0 | −99.577917 | −99.577917 | −99.577919 |
| 2 | 0 | −98.789461 | −98.789461 | −98.789461 |
| 4 | 0 | −97.861035 | −97.861035 | −97.861030 |
| 6 | 0 | −96.348994 | −96.348994 | −96.348998 |
| 2 | 0 | −96.183788 | −96.183789 | −96.183793 |

These tests check correctness on problems of up to about 3 million dimensions. They do not test behaviour at much larger sizes.


<!-- TODO: a table, then be upfront that it is a 16-thread CPU vs a laptop GPU.

| case | dimension | KSHELL (16-thread CPU) | THAMES (RTX 5080 laptop) |
|---|---|---|---|
| 48Cr gxpf1a | 1,963,461 | 367 s | 3.3 s |
| 64Ge jun45 (+) | 1,831,531 | 351 s | 2.4 s |
| 52Ti gxpf1a | 2,843,770 | 949 s | 7.2 s |

Times are from the THAMES README, for the same 10 states. Not like for like: KSHELL is the whole run at Lanczos tolerance 1e-8;
THAMES is the solver call only, at 1e-6, without Julia start-up or compilation. Say so in the post.
Check before publishing: benchmarks/thames/thames_reference.json stores 5.7, 3.0 and 5.8 s for these cases. -->

<!--
## Optimising with Claude

<!-- TODO: this is the core of the post, and only you can write the "how it went" part.
- The loop: measure the roofs, profile, hypothesis, one change per commit, one JSON roofline point per version.
- What you asked Claude, what it got right, what it got wrong, and what you had to correct.
- v04 is missing from the series: was it a dead end? That is worth a paragraph.
- How you checked correctness after each change (results/validate/). -->

<!-- roofline:start (written by THAMES/tools/roofline_timeline.py) -->
<!--
```plotly
{"data": [{"type": "scatter", "mode": "lines", "name": "DRAM 764 GB/s", "x": [0.01, 0.72673, 300.0], "y": [7.64, 555.06, 555.06], "line": {"color": "#848b95", "width": 1.5, "dash": "solid"}, "hoverinfo": "name"}, {"type": "scatter", "mode": "lines", "name": "L2 3312 GB/s", "x": [0.01, 0.16757, 300.0], "y": [33.12, 555.06, 555.06], "line": {"color": "#848b95", "width": 1.5, "dash": "dash"}, "hoverinfo": "name"}, {"type": "scatter", "mode": "lines", "name": "L1 8942 GB/s", "x": [0.01, 0.06207, 300.0], "y": [89.42, 555.06, 555.06], "line": {"color": "#848b95", "width": 1.5, "dash": "dashdot"}, "hoverinfo": "name"}, {"type": "scatter", "mode": "lines", "name": "FP64 with hardware convert", "x": [0.01, 300.0], "y": [289.7, 289.7], "line": {"color": "#848b95", "width": 1, "dash": "dot"}, "hoverinfo": "name"}, {"type": "scatter", "mode": "lines", "x": [0.1538, 157.6695], "y": [443.2, 443.2], "line": {"color": "#338ced", "width": 2}, "opacity": 0.4, "showlegend": false, "hoverinfo": "skip"}, {"type": "scatter", "mode": "markers", "showlegend": false, "x": [0.1516, 0.1475, 0.1475, 0.1536, 0.1747, 0.1747, 0.1747, 0.1747, 0.1747, 0.1747, 0.1747], "y": [152.6, 183.5, 240.5, 282.5, 344.1, 362.6, 444.6, 442.1, 438.0, 447.1, 443.2], "customdata": [["v00", "starting code", "1.783", "27"], ["v01", "launch autotune", "1.483", "33"], ["v02", "exact int f32→f64", "1.132", "43"], ["v03", "SELL-32 NN table", "0.963", "51"], ["v05", "PN 4 survivors/lane", "0.791", "62"], ["v06", "RED.ADD.F64 into L2", "0.751", "65"], ["v07", "heaviest blocks first", "0.612", "80"], ["v08", "precompile (less JIT)", "0.616", "80"], ["v09", "auto Lanczos basis", "0.621", "79"], ["v10", "locality launch order", "0.609", "81"], ["v11", "GPU post-processing", "0.614", "80"]], "marker": {"size": 10, "color": "#338ced"}, "hovertemplate": "<b>%{customdata[0]}</b> %{customdata[1]}<br>%{y:.0f} GFLOP/s, %{customdata[3]}% of FP64 peak<br>%{customdata[2]} s per matvec<extra></extra>"}], "layout": {"height": 480, "margin": {"l": 60, "r": 15, "t": 40, "b": 50}, "paper_bgcolor": "rgba(0,0,0,0)", "plot_bgcolor": "rgba(0,0,0,0)", "font": {"color": "#848b95"}, "annotations": [{"x": -0.8193007987039652, "y": 2.1835545336188615, "text": "v00", "showarrow": false, "xanchor": "left", "xshift": 9, "font": {"size": 11}}, {"x": -0.8312079796858183, "y": 2.263636068588108, "text": "v01", "showarrow": false, "xanchor": "left", "xshift": 9, "font": {"size": 11}}, {"x": -0.8312079796858183, "y": 2.3811150807098507, "text": "v02", "showarrow": false, "xanchor": "left", "xshift": 9, "font": {"size": 11}}, {"x": -0.8136087843045068, "y": 2.4510184521554574, "text": "v03", "showarrow": false, "xanchor": "left", "xshift": 9, "font": {"size": 11}}, {"x": -0.7577070950170691, "y": 2.5366846726209302, "text": "v05–v06", "showarrow": false, "xanchor": "left", "xshift": 9, "font": {"size": 11}}, {"x": -0.7577070950170691, "y": 2.6414741105040993, "text": "v07–v11", "showarrow": false, "xanchor": "left", "xshift": 9, "font": {"size": 11}}, {"x": 2.4771212547196626, "y": 2.744341135343033, "text": "FP64 peak 555 GFLOP/s", "showarrow": false, "xanchor": "right", "yanchor": "bottom", "font": {"size": 11}}], "hovermode": "closest", "legend": {"x": 1, "y": 0.02, "xanchor": "right", "yanchor": "bottom", "bgcolor": "rgba(0,0,0,0)"}, "xaxis": {"title": {"text": "arithmetic intensity (FLOP / byte)"}, "type": "log", "range": [-2.0, 2.4771212547196626], "dtick": 1, "gridcolor": "rgba(128,128,128,0.25)", "zeroline": false}, "yaxis": {"title": {"text": "useful GFLOP/s (FP64)"}, "type": "log", "range": [1.6020599913279625, 2.9542425094393248], "tickvals": [50, 100, 200, 500], "gridcolor": "rgba(128,128,128,0.25)", "zeroline": false}}}
```

*Roofline of the matvec kernel, one point per version. Points count the bytes modelled as reaching the L2 cache, so they can sit above the DRAM roof: not all of that data has to come from DRAM. The faint bar (v11) spans all requested bytes to the minimum DRAM traffic.*
-->
<!-- roofline:end -->

<!--
| version | what was optimised | kernel (s/matvec) |
|---|---|---|
| v00 | Starting point: the original kernel with a fixed GPU launch shape | 1.783 |
| v01 | Launch settings: the solver times several and keeps the fastest; PN work list reordered | 1.483 |
| v02 | Number conversion: Float32→Float64 done with cheaper instructions, sparing the slow FP64 units | 1.132 |
| v03 | Neutron–neutron term: table re-laid out (SELL-32) so neighbouring threads read adjacent memory | 0.963 |
| v05 | Proton–neutron term: each thread processes four "survivors" at once, sharing table reads; largest groups first | 0.791 |
| v06 | Proton–neutron sums: native atomic adds replace a slow retry loop in shared memory | 0.751 |
| v07 | Load balance: heaviest blocks launched first | 0.612 |
| v08 | Startup: code compiled ahead of time, so less waiting on the first run | 0.616 |
| v09 | Solver: larger automatic Lanczos basis, so fewer matvecs per solve | 0.621 |
| v10 | Memory locality: similar-sized blocks that share data are launched together | 0.609 |
| v11 | Post-processing: orbital occupations computed on the GPU, plus faster setup | 0.614 |

### What are "survivors"?

The proton–neutron (PN) part of the Hamiltonian is a sum of products of a proton operator and a neutron operator:

$$
H_{pn} = \sum V \, (a^\dagger_p a_{p'}) \, (a^\dagger_n a_{n'})
$$

Take one neutron "jump" $$q = a^\dagger_n a_{n'}$$ with $$n \neq n'$$. Acting on a neutron Slater determinant (a bit pattern), it gives zero unless orbital $$n'$$ is occupied and $$n$$ is empty (Pauli). The neutron states on which $$q$$ does not vanish are its **survivors**. For each one, THAMES stores which output row it belongs to, which column it maps to, and the fermion sign.

On the GPU, each survivor is combined with every proton jump that pairs with $$q$$, at one FP64 multiply-add each, so the PN work is survivors × proton jumps. "Four survivors at once" means each GPU thread carries four of these rows together, reading each proton jump's table entry once for all four.

<!-- TODO: a short paragraph per step that mattered. v02 was the largest single gain (1.483 -> 1.132 s). -->

## Optimizing walltime with Claude

I gave Claude Opus 5.5 a measurable goal: make the iron-52 solve on my laptop's RTX 5080 as fast as possible without losing accuracy. Every change had to pass the same checks before it counted: agreement with KSHELL and BIGSTICK, no drift from THAMES's own earlier energies, and a GPU matvec that matches a double-precision reference computed on the CPU. Claude worked in a loop of profiling, forming a hypothesis and timing the change against the current code in alternating runs, and each change that won became its own commit. Over the campaign the matvec went from 1.78 s to 0.61 s and the full solve from 172 s to about 50 s, more than three times faster.

Plenty of ideas did not survive. The most appealing was to use the symmetry of the Hamiltonian to skip nearly half of the proton–neutron memory reads. The results were exact, but the kernel ran at less than half the speed, because each skipped read turned into an atomic write that cost far more. Keeping a double-precision copy of the input vector, to avoid converting it inside the kernel, was 1.31 times slower, as it doubled the data to be read. Rearranging how table entries are loaded lost too: the limit was the GPU's double-precision arithmetic, not the wait for memory. Each of these is logged with its measurements, alongside the wins.

<!-- TODO (your part): how you steered, what you questioned or corrected, and any rules you set. -->

<!-- timeline:start (written by THAMES/tools/roofline_timeline.py) -->
```plotly
{"data": [{"type": "scatter", "mode": "lines+markers", "name": "matvec kernel", "x": [0.0, 2.26, 2.6, 2.75, 5.02, 5.1, 6.59, 7.56, 9.04, 10.95, 11.96, 15.99, 19.22, 19.6], "y": [1.0, 1.202, 1.576, 1.851, 2.254, 2.376, 2.913, 2.896, 2.869, 2.929, 2.903, 2.954, 2.942, 2.935], "line": {"shape": "hv", "color": "#338ced", "width": 2}, "marker": {"size": 9, "color": "#338ced"}, "text": ["<b>v00</b> · baseline<br>The matvec kernel as first committed, before<br>this campaign.<br>1.00× over v00 (1.783 s per matvec)", "<b>v01</b> · bandwidth, occupancy<br>Launch settings autotuned per GPU; PN<br>survivors reordered for contiguous memory<br>access.<br><b>+20% speed</b> vs v00<br>1.20× over v00 (1.483 s per matvec)", "<b>v02</b> · fewer instructions per entry<br>Exact integer-only Float32→Float64<br>conversion replaces the slower conversion<br>instructions.<br><b>+31% speed</b> vs v01<br>1.58× over v00 (1.132 s per matvec)", "<b>v03</b> · coalescing<br>NN term reads a SELL-32 table, so<br>coefficient and column loads are coalesced.<br><b>+17% speed</b> vs v02<br>1.85× over v00 (0.963 s per matvec)", "<b>v05</b> · compute, load balance<br>Each thread handles 4 PN survivors at once;<br>integer sign flips; largest groups first.<br><b>+22% speed</b> vs v03<br>2.25× over v00 (0.791 s per matvec)", "<b>v06</b> · atomics<br>PN sums use native FP64 atomic adds in L2,<br>replacing a slow compare-and-swap loop.<br><b>+5% speed</b> vs v05<br>2.38× over v00 (0.751 s per matvec)", "<b>v07</b> · load balance<br>Heaviest proton blocks launch first, so big<br>blocks no longer straggle at the end.<br><b>+23% speed</b> vs v06<br>2.91× over v00 (0.612 s per matvec)", "<b>v08</b> · startup, kernel unchanged<br>Code is precompiled, cutting startup<br>compilation from 11 s to 1 s.<br><b>-1% speed</b> vs v07 (timing noise)<br>2.90× over v00 (0.616 s per matvec)", "<b>v09</b> · algorithm<br>Larger default Lanczos basis, fitted to GPU<br>memory: fewer matvecs per solve.<br><b>-1% speed</b> vs v08 (timing noise)<br>2.87× over v00 (0.621 s per matvec)", "<b>v10</b> · cache locality<br>Similar-sized blocks are launched together,<br>so they reuse tables and vectors in L2.<br><b>+2% speed</b> vs v09 (timing noise)<br>2.93× over v00 (0.609 s per matvec)", "<b>v11</b> · post-processing, setup<br>Occupations are computed on the GPU after<br>the solve; setup is faster.<br><b>-1% speed</b> vs v10 (timing noise)<br>2.90× over v00 (0.614 s per matvec)", "<b>v12</b> · setup<br>Jump tables are built with a radix sort and<br>reused buffers, so setup is faster.<br><b>+2% speed</b> vs v11 (timing noise)<br>2.95× over v00 (0.604 s per matvec)", "<b>v13</b> · startup, solver unchanged<br>Less time spent outside the solver: printing<br>code precompiled, lighter project loading.<br><b>no change</b> vs v12<br>2.94× over v00 (0.606 s per matvec)", "<b>v14</b> · orthogonalisation<br>Orthogonalisation does two vector operations<br>in one pass, cutting that phase from 3.2 s<br>to 2.5 s.<br><b>no change</b> vs v13<br>2.94× over v00 (0.607 s per matvec)"], "hovertemplate": "%{text}<extra>matvec kernel</extra>"}, {"type": "scatter", "mode": "lines+markers", "name": "full solve", "x": [0.0, 2.26, 2.6, 2.75, 5.02, 5.1, 6.59, 7.56, 9.04, 10.95, 11.96, 15.99, 19.22, 19.6], "y": [1.0, 1.064, 1.419, 1.65, 1.98, 2.17, 2.529, 3.075, 3.198, 3.207, 3.287, 3.343, 3.404, 3.453], "line": {"shape": "hv", "color": "#0aac23", "width": 2}, "marker": {"size": 9, "color": "#0aac23"}, "text": ["<b>v00</b> · baseline<br>The matvec kernel as first committed, before<br>this campaign.<br>1.00× over v00 (171.7 s solve)", "<b>v01</b> · bandwidth, occupancy<br>Launch settings autotuned per GPU; PN<br>survivors reordered for contiguous memory<br>access.<br><b>+6% speed</b> vs v00<br>1.06× over v00 (161.3 s solve)", "<b>v02</b> · fewer instructions per entry<br>Exact integer-only Float32→Float64<br>conversion replaces the slower conversion<br>instructions.<br><b>+33% speed</b> vs v01<br>1.42× over v00 (121.0 s solve)", "<b>v03</b> · coalescing<br>NN term reads a SELL-32 table, so<br>coefficient and column loads are coalesced.<br><b>+16% speed</b> vs v02<br>1.65× over v00 (104.1 s solve)", "<b>v05</b> · compute, load balance<br>Each thread handles 4 PN survivors at once;<br>integer sign flips; largest groups first.<br><b>+20% speed</b> vs v03<br>1.98× over v00 (86.7 s solve)", "<b>v06</b> · atomics<br>PN sums use native FP64 atomic adds in L2,<br>replacing a slow compare-and-swap loop.<br><b>+10% speed</b> vs v05<br>2.17× over v00 (79.1 s solve)", "<b>v07</b> · load balance<br>Heaviest proton blocks launch first, so big<br>blocks no longer straggle at the end.<br><b>+17% speed</b> vs v06<br>2.53× over v00 (67.9 s solve)", "<b>v08</b> · startup, kernel unchanged<br>Code is precompiled, cutting startup<br>compilation from 11 s to 1 s.<br><b>+22% speed</b> vs v07<br>3.07× over v00 (55.8 s solve)", "<b>v09</b> · algorithm<br>Larger default Lanczos basis, fitted to GPU<br>memory: fewer matvecs per solve.<br><b>+4% speed</b> vs v08<br>3.20× over v00 (53.7 s solve)", "<b>v10</b> · cache locality<br>Similar-sized blocks are launched together,<br>so they reuse tables and vectors in L2.<br><b>no change</b> vs v09<br>3.21× over v00 (53.5 s solve)", "<b>v11</b> · post-processing, setup<br>Occupations are computed on the GPU after<br>the solve; setup is faster.<br><b>+2% speed</b> vs v10 (timing noise)<br>3.29× over v00 (52.2 s solve)", "<b>v12</b> · setup<br>Jump tables are built with a radix sort and<br>reused buffers, so setup is faster.<br><b>+2% speed</b> vs v11 (timing noise)<br>3.34× over v00 (51.4 s solve)", "<b>v13</b> · startup, solver unchanged<br>Less time spent outside the solver: printing<br>code precompiled, lighter project loading.<br><b>+2% speed</b> vs v12 (timing noise)<br>3.40× over v00 (50.4 s solve)", "<b>v14</b> · orthogonalisation<br>Orthogonalisation does two vector operations<br>in one pass, cutting that phase from 3.2 s<br>to 2.5 s.<br><b>+1% speed</b> vs v13 (timing noise)<br>3.45× over v00 (49.7 s solve)"], "hovertemplate": "%{text}<extra>full solve</extra>"}], "layout": {"height": 480, "margin": {"l": 55, "r": 15, "t": 70, "b": 50}, "paper_bgcolor": "rgba(0,0,0,0)", "plot_bgcolor": "rgba(0,0,0,0)", "font": {"color": "#848b95"}, "legend": {"orientation": "h", "x": 0, "y": 1.02, "yanchor": "bottom"}, "annotations": [{"x": 0.0, "y": 1.0, "text": "v00", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 2.26, "y": 1.202, "text": "v01", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 2.6, "y": 1.576, "text": "v02", "showarrow": false, "xanchor": "right", "xshift": -8, "yshift": 0, "font": {"size": 11}}, {"x": 2.75, "y": 1.851, "text": "v03", "showarrow": false, "xanchor": "left", "xshift": 8, "yshift": 0, "font": {"size": 11}}, {"x": 5.02, "y": 2.254, "text": "v05", "showarrow": false, "xanchor": "right", "xshift": -8, "yshift": 0, "font": {"size": 11}}, {"x": 5.1, "y": 2.376, "text": "v06", "showarrow": false, "xanchor": "left", "xshift": 8, "yshift": 0, "font": {"size": 11}}, {"x": 6.59, "y": 2.913, "text": "v07", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 7.56, "y": 3.075, "text": "v08", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 9.04, "y": 3.198, "text": "v09", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 10.95, "y": 3.207, "text": "v10", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 11.96, "y": 3.287, "text": "v11", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 15.99, "y": 3.343, "text": "v12", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 19.22, "y": 3.404, "text": "v13", "showarrow": false, "xanchor": "right", "xshift": -8, "yshift": 0, "font": {"size": 11}}, {"x": 19.6, "y": 3.453, "text": "v14", "showarrow": false, "xanchor": "center", "xshift": 0, "yshift": 14, "font": {"size": 11}}, {"x": 0, "y": 3.632812299476863, "text": "kernel ceiling at FP64 peak, 3.6×", "showarrow": false, "xanchor": "left", "yanchor": "bottom", "font": {"size": 11}}], "hoverlabel": {"align": "left"}, "shapes": [{"type": "line", "xref": "paper", "x0": 0, "x1": 1, "y0": 3.633, "y1": 3.633, "line": {"color": "#888888", "width": 1, "dash": "dash"}}], "xaxis": {"title": {"text": "active research time since v00 (hours)"}, "range": [-0.5, 20.3], "gridcolor": "rgba(128,128,128,0.25)", "zeroline": false}, "yaxis": {"title": {"text": "speed-up over v00"}, "range": [0.8, 3.93], "ticksuffix": "×", "gridcolor": "rgba(128,128,128,0.25)", "zeroline": false}}}
```

*52Fe pf gxpf1a, dimension 109,954,620, on an NVIDIA GeForce RTX 5080 Laptop GPU. v00: 1.78 s per matvec, 172 s solve; v14: 0.61 s, 50 s. Time is estimated from commit timestamps. Solve times for v11 onwards are medians of 3 alternating runs; single runs vary by a few seconds, so small steps in the full solve are within the noise.*
<!-- timeline:end -->

<!-- TODO
- About 9.6 active hours (estimated from commit times): kernel 2.9x, full solve 3.2x over v00.
- Rejected ideas: Float64 input copy (A2, 1.31x slower); NN row sort (A3, sized out at <= 1.4% gain, never built).
- ~80% of FP64 peak since v07: the kernel is close to the roof, so further gains came from elsewhere.
- v08: startup/JIT fell from 11.0 s to 0.7 s.
- v09: a larger Lanczos basis cut the matvec count from 66 to 60; solve 55.8 s -> 53.7 s. -->

## Limitations and next steps

<!-- TODO
- Single GPU so far; MPI and multi-GPU tests exist (validate_mpi.jl, validate_multigpu.jl).
- Cluster runs toward 1e11; larger pfg and sdpf cases.
- Timings are from a laptop GPU and drift a few % with temperature. -->
