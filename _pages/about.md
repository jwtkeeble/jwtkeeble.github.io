---
layout: splash
permalink: /
title: "James W. T. Keeble"
excerpt: "Computational physicist and research software engineer building machine-learning models and GPU software for hard scientific problems. Open to new roles in industry and academia."
redirect_from: 
  - /about/
  - /about.html
---

<div class="home">

<section class="home__hero">
  <div class="home__intro">
    <p class="home__who">
      <img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="" width="64" height="64">
      <span><strong>James W. T. Keeble</strong><br>Computational physicist, {{ site.author.location }}</span>
    </p>
    <h1>I build <span>machine-learning</span> models and GPU software for hard scientific problems.</h1>
    <p>I'm a research software engineer with a PhD in theoretical nuclear physics. I work across the stack, from neural-network architectures and optimisers to custom CUDA kernels.</p>
    <p class="home__actions">
      <a class="home__btn home__btn--primary" href="mailto:{{ site.author.email }}">Email me</a>
      <a class="home__btn" href="{{ '/cv/' | relative_url }}">View CV</a>
    </p>
    <p class="home__links">
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a>
      <a href="{{ site.author.googlescholar }}">Google Scholar</a>
    </p>
  </div>
  {% include home-nuclear-chart.html %}
</section>

<section>
  <h2 id="looking-for">What I'm looking for</h2>
  <p class="home__lead">My next role, in industry or academia, where machine learning, high-performance computing and science meet.</p>
  <dl class="home__roles">
    <div><dt>Machine learning</dt><dd>Research scientist, research engineer or ML engineer</dd></div>
    <div><dt>GPU and HPC</dt><dd>Performance engineering and multi-GPU scientific software</dd></div>
    <div><dt>Research software</dt><dd>Engineering roles at universities, labs and institutes</dd></div>
    <div><dt>Academic research</dt><dd>Postdocs, fellowships and collaborations</dd></div>
  </dl>
  <p>If that sounds like your team, <a href="mailto:{{ site.author.email }}">email me</a>.</p>
</section>

<section>
  <h2 id="projects">Selected projects</h2>
  <article class="home__card home__card--feature">
    <div>
      <h3>THAMES: GPU nuclear shell-model solver</h3>
      <p>Finds the lowest states of atomic nuclei by exact diagonalisation, on one or more GPUs, and measures their entanglement and magic. It agrees with two established codes across 79 test cases.</p>
      <p>Background papers: <a href="{{ '/publication/2025-03-11-quantum-magic-and-multipartite-entanglement' | relative_url }}">magic and entanglement in nuclei</a> (2025) and <a href="{{ '/publication/2026-11-05-non-local-quantum-correlations-in-nuclei' | relative_url }}">non-local correlations in nuclei</a> (2026)</p>
      <p class="home__tools">Julia, CUDA.jl, MPI. Code release in preparation.</p>
    </div>
    <figure class="home__bars">
      <figcaption>Time to solve a 110-million-dimensional problem on a laptop GPU</figcaption>
      <dl>
        <dt>Before optimisation</dt><dd><i style="width: 100%"></i><span>172 s</span></dd>
        <dt>After</dt><dd class="is-after"><i style="width: 29.1%"></i><span>about 50 s</span></dd>
      </dl>
    </figure>
  </article>
  <div class="home__cards">
    <article class="home__card">
      <h3>nucleax: neural quantum states for nuclei</h3>
      <p>Trains neural-network wavefunctions to find the ground states of nuclei. Its best model gets within about 1% of the exact magnesium-24 energy after 12 minutes or less on a laptop GPU. It is a compact version of the code behind our 2026 paper on neural quantum states, which showed that states with more magic are harder to learn.</p>
      <p class="home__tools">Python, JAX, Equinox. Code release in preparation.</p>
      <p class="home__links"><a href="{{ '/publication/2026-03-30-neural-quantum-states-non-stabilizer' | relative_url }}">Paper</a></p>
    </article>
    <article class="home__card">
      <h3>Decisional Gradient Descent</h3>
      <p>An optimiser derived from game theory. In our test case, a continuous quantum system, it was more stable, more accurate and faster to converge than improved versions of the widely used KFAC optimiser.</p>
      <p class="home__tools">Python, PyTorch</p>
      <p class="home__links"><a href="{{ '/publication/2024-01-31-second-order-optimisation' | relative_url }}">Paper</a> <a href="https://github.com/jwtkeeble/second-order-optimization-NQS">Code</a></p>
    </article>
    <article class="home__card">
      <h3>SpinlessFermions</h3>
      <p>Trains an antisymmetric neural network to find the ground states of trapped fermions in one dimension. In benchmarks with two to six particles, it gave the best energies of the methods compared across a wide range of interaction strengths.</p>
      <p class="home__tools">Python, PyTorch</p>
      <p class="home__links"><a href="{{ '/publication/2023-12-29-machine-learning-one-dimensional' | relative_url }}">Paper</a> <a href="https://github.com/jwtkeeble/SpinlessFermions">Code</a></p>
    </article>
  </div>
  <p>See all <a href="{{ '/software/' | relative_url }}">software</a> and <a href="{{ '/publications/' | relative_url }}">publications</a>.</p>
</section>

<section>
  <h2 id="background">Background</h2>
  <div class="home__background">
  <dl class="home__timeline">
    <dt>2026 – present</dt>
    <dd><strong>Independent researcher</strong>, in collaboration with Bielefeld University</dd>
    <dt>2024 – 2026</dt>
    <dd><strong>Postdoctoral researcher</strong>, Bielefeld University. Multi-GPU neural-network simulations and eigensolvers for atomic nuclei.</dd>
    <dt>2018 – 2023</dt>
    <dd><strong>PhD, theoretical nuclear physics</strong>, University of Surrey</dd>
    <dt>2018</dt>
    <dd><strong>MPhys Physics</strong>, first-class honours, University of Surrey</dd>
  </dl>
  <div>
    <h3>Recognition</h3>
    <p>First recipient of the PyTorch Foundation's <a href="https://pytorch.org/ecosystem/contributor-awards-2023/#:~:text=PYTORCH%20PACE%2DSETTER,James%20Keeble">Pace-Setter Award</a>, 2023</p>
    <h3>Tools</h3>
    <p>Python, PyTorch, JAX, Julia, CUDA.jl, MPI, SLURM, Apptainer, CI/CD</p>
  </div>
  </div>
</section>

</div>
