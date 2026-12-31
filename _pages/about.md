---
layout: mondrian-home
permalink: /
author_profile: false
research_filters: true
excerpt: "Chenghua Liu is a PhD student conducting research on large language models at MiMo, with prior interests in quantum computing, algorithms, and complexity."
redirect_from:
  - /about/
  - /about.html
---

<header class="profile-header">
  <h1 itemprop="name">Chenghua Liu</h1>
  <p class="affiliation" itemprop="jobTitle">Fourth-year PhD student · Advisors: <strong><a href="https://www.cs.tsinghua.edu.cn/csen/info/1312/4388.htm" rel="external">Zhengfeng Ji</a></strong> and <strong><a href="https://www.cs.tsinghua.edu.cn/csen/info/1312/4395.htm" rel="external">Mingsheng Ying</a></strong><br><span itemprop="affiliation">Institute of Software, Chinese Academy of Sciences</span></p>
  <p class="contact-links">
    <a href="mailto:{{ site.author.email }}" itemprop="email">Email</a>
  </p>
</header>

<section class="home-section" aria-labelledby="about-title">
  <h2 id="about-title">About</h2>
  <p>I received my B.Sc. in Computer Science and Technology, with a minor in Statistics, from Tsinghua University. My earlier research was in theoretical computer science, particularly quantum computing, algorithms, and complexity.</p>
  <p>Since June 2026, I have been working on large language models at <a class="mimo-link" href="https://mimo.xiaomi.com/" rel="external" aria-label="MiMo official website"><span>MiMo</span></a>. My research focuses on advancing model intelligence, particularly in mathematics and science, and on recursive self-improvement.</p>

  <details class="about-essay">
    <summary aria-describedby="essay-title-note">
      <em>“Dee, It May All End Tomorrow”</em> <time datetime="2026-12">December 2026</time>
      <span id="essay-title-note" class="essay-tooltip" role="tooltip">
        <small>A song from the album</small>
        <strong>The OK Thing to Do on Sunday Afternoon Is to Toddle in the Zoo</strong>
        <small>by my little airport</small>
      </span>
    </summary>
    <div class="about-essay-body">
      <p>In July, I thought GPT-5.6 Sol was about as good at mathematics as a top PhD student. Five months later, after the proofs of the Riemann hypothesis and the emergence of arithmetic tensor geometry, an entirely new theory developed with AI, I’d put the best models well beyond any human mathematician. Almost every hard problem I know of seems either solved or within reach. My collaborators and I were lucky enough to solve a few we cared about along the way (see Rising Sea).</p>
      <p>Reading through OpenAI’s 722 manuscripts on October 6, I kept coming across familiar problems. I’d burned through tokens and repeatedly redesigned my harness trying to solve them. OpenAI’s internal model seemed to do it effortlessly. It felt as though thousands of us were spending a hundred times the compute to simulate a single call to an oracle that already existed. I stopped sampling for a while.</p>
      <p>With better public models, we can now get proofs we wouldn’t have dreamed of a few months ago. Understanding a proof often takes far, far, far longer than finding one. But if we can’t understand what we’ve proved, we can’t go any further.</p>
    </div>
  </details>

  <p>My current interests are <em><span class="interest-term" tabindex="0" aria-describedby="arcadia-note">Arcadia<span role="tooltip" id="arcadia-note">A quiet life</span></span> and <span class="interest-term" tabindex="0" aria-describedby="apocalypse-note">the apocalypse<span role="tooltip" id="apocalypse-note">AI safety</span></span>.</em></p>
</section>

<section class="home-section works-days-section" aria-labelledby="works-days-title">
  <h2 id="works-days-title">Works &amp; Days</h2>
  <ol class="publication-list">
    <li class="publication">
      <div class="publication-title">MiMo-V2.6</div>
      <div class="publication-details">Core contributor · <a href="https://mimo.xiaomi.com/mimo-v2-6">Website</a> · <a href="https://arxiv.org/abs/2610.11959">Technical report</a></div>
    </li>

    <li class="publication harness-family">
      <div class="publication-title">Harness Design</div>
      <div class="publication-details">Harnesses for autonomous research, formal verification, and proof refinement.
        <details class="work-design harness-family-design">
          <summary>Explore</summary>
          {% include harness-design.html %}
        </details>
      </div>
    </li>

    <li class="publication">
      <div class="publication-title"><a href="{{ '/countinglib/' | relative_url }}">CountingLib</a> {% include countinglib-mark.html %}</div>
      <div class="publication-details">A Lean library for counting complexity, unifying reusable foundations, verified algorithms, and classification theorems across counting models. <a href="{{ '/countinglib/' | relative_url }}">Website</a></div>
      <div class="publication-details"><span class="picture-book-mark" aria-hidden="true">🧸</span> <a href="{{ '/files/counting-problems-for-babies.pdf' | relative_url }}">Counting Problems for Babies</a> — A picture-book introduction to counting complexity.</div>
    </li>
  </ol>
</section>

<section class="home-section rising-sea-section" aria-labelledby="rising-sea-title">
  <div class="section-heading">
    <h2 id="rising-sea-title">Rising Sea <span class="rising-sea-marks">
      {% include pinkarc-mark.html %}
      {% include pinkfold-mark.html tooltip=true %}
      {% include pinkyak-mark.html tooltip=true %}
    </span></h2>
    <a class="repository-link" href="{{ '/repository.html' | relative_url }}">Repository <span aria-hidden="true">→</span></a>
  </div>

  <nav class="research-filters" aria-label="Filter papers by research area" hidden>
    <button type="button" data-research-filter="all" aria-pressed="true">All <span class="research-count">36</span></button>
    <button type="button" data-research-filter="quantum" aria-pressed="false">Quantum <span class="research-count">8</span></button>
    <button type="button" data-research-filter="combinatorics" aria-pressed="false">Combinatorics &amp; complexity <span class="research-count">13</span></button>
    <button type="button" data-research-filter="algorithms" aria-pressed="false">Algorithms &amp; optimization <span class="research-count">10</span></button>
    <button type="button" data-research-filter="ml" aria-pressed="false">Learning <span class="research-count">5</span></button>
  </nav>
  <div class="research-group" data-research-group="quantum" role="region" aria-labelledby="research-quantum-title">
    <h3 class="research-group-title" id="research-quantum-title">Quantum computing</h3>
    <ol class="publication-list">
      <li class="publication">
        <div class="publication-title">A Dichotomy for Approximating Quantum Circuit Output Probabilities</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="{{ '/files/amplitude-norm-dichotomy.pdf' | relative_url }}">PDF</a> · <a href="https://github.com/liuchliuch/amplitude-norm-dichotomy-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">A Dichotomy for Additive Estimation of Quantum Circuit Probabilities</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="{{ '/files/additive-dichotomy.pdf' | relative_url }}">PDF</a> · <a href="https://github.com/liuchliuch/additive-dichotomy-lean">Lean</a></div>
      </li>

      <li class="publication">
      <div class="publication-title">A Dichotomy for Exact Quantum Circuit Amplitudes</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2611.22899">arXiv</a> · <a href="https://github.com/liuchliuch/exact-quantum-circuit-amplitudes-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">A Simplified Proof of PARITY ∉ QAC<sup>0</sup></div>
      <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://eccc.weizmann.ac.il/report/2026/258/">ECCC</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">Simultaneously Query-Optimal Quantum Linear-System Algorithm</div>
      <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details"><a class="venue-link" href="https://qipconference.org/2027/accepted-papers/">QIP 2027 (Contributed talk)</a> · <a href="https://arxiv.org/abs/2609.33686">arXiv</a> · <a href="https://github.com/liuchliuch/optimal-qls-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">A Generalized Stein Lemma for Quantum Channels</div>
      <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.30762">arXiv</a> · <a href="https://github.com/liuchliuch/generalized-channel-stein-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">Quantum Channel Stein’s Lemma with an Exponential Strong Converse</div>
      <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.27196">arXiv</a> · <a href="https://github.com/liuchliuch/quantum-channel-stein-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">Quantum Behaviors Are Not Semialgebraic</div>
      <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details"><a class="venue-link" href="https://qipconference.org/2027/accepted-papers/">QIP 2027 (Contributed talk)</a> · <a href="https://arxiv.org/abs/2609.18865">arXiv</a> · <a href="https://github.com/liuchliuch/nonsemialgebraic-quantum-behaviors-lean">Lean</a></div>
    </li>
    </ol>
  </div>
  <div class="research-group" data-research-group="combinatorics" role="region" aria-labelledby="research-combinatorics-title">
    <h3 class="research-group-title" id="research-combinatorics-title">Combinatorics &amp; complexity</h3>
    <ol class="publication-list">
      <li class="publication">
        <div class="publication-title">Reflected Entropy and the Holant Dichotomy</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong>.</div>
        <div class="publication-details">Preprint · <a href="{{ '/files/reflected-entropy-and-the-holant-dichotomy.pdf' | relative_url }}">PDF</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Separating Kolmogorov–Loveland randomness from Martin–Löf randomness</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2611.31004">arXiv</a> · <a href="https://github.com/bjoernkjoshanssen/klr">Lean</a> (formalized by <a class="credit-link" href="https://math.hawaii.edu/wordpress/bjoern/" rel="external">Bjørn Kjos-Hanssen</a>)</div>
      </li>

      <li class="publication">
        <div class="publication-title">A disproof of the El-Zahar–Erdős conjecture</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2611.24735">arXiv</a> · <a href="https://github.com/r13n-group/erdos-1111-lean">Lean</a></div>
      </li>

      <li class="publication">
      <div class="publication-title">A Simplified Proof of the FPRAS for Counting Perfect Matchings</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2610.26803">arXiv</a></div>
    </li>

      <li class="publication">
        <div class="publication-title">A Holant<sup>∗</sup> Dichotomy for a Single Real Symmetric Ternary Signature on Arbitrary Finite Domains</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2612.34529">arXiv</a> · <a href="https://github.com/liuchliuch/holant-arbitrary-domain-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Exact Counting Dichotomies for Temporal and Permutation CSPs</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2612.45250">arXiv</a> · <a href="https://github.com/liuchliuch/temporal-counting-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">A Complexity Dichotomy for Counting Matrices with Prescribed Margins</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2612.34544">arXiv</a> · <a href="https://github.com/liuchliuch/margin-counting-lean">Lean</a></div>
      </li>

      <li class="publication">
      <div class="publication-title">A Dichotomy for Planar Graph Homomorphisms with Nonnegative Weights</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2610.05412">arXiv</a> · <a href="https://github.com/liuchliuch/planar-homomorphisms-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">Hidden Circuits and Exact Counting in Ordered Graphs</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.18132">arXiv</a> · <a href="https://github.com/liuchliuch/hidden-circuits-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">A Full Complexity Dichotomy for Complex-Valued Boolean Holant Problems</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong>, Boning Meng, and Juqiu Wang. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2610.00081">arXiv</a> · <a href="https://github.com/liuchliuch/holant-dichotomy-lean">Lean</a> · <a href="{{ '/holant-comic.html' | relative_url }}"><span aria-hidden="true">💬</span> Comic</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">When Matchgate Base Collapse Fails</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2610.00079">arXiv</a> · <a href="https://github.com/liuchliuch/matchgate-width-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">A Dichotomy for Complex Boolean Holant with Binary Disequality</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.00219">arXiv</a> · <a href="https://github.com/liuchliuch/holant-binary-disequality-lean">Lean</a></div>
    </li>

      <li class="publication">
      <div class="publication-title">From Block Orthogonality to Decidability in Complex-Weighted Counting CSP</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2608.14845">arXiv</a> · <a href="https://github.com/liuchliuch/complex-csp-decidability-lean">Lean</a></div>
    </li>
    </ol>
  </div>
  <div class="research-group" data-research-group="algorithms" role="region" aria-labelledby="research-algorithms-title">
    <h3 class="research-group-title" id="research-algorithms-title">Algorithms &amp; optimization</h3>
    <ol class="publication-list">
      <li class="publication">
        <div class="publication-title">The Gvozdenović–Laurent neighborhood bound for the stability number</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://hexagonmath.org/2611.01074v1">Hexagon</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Tight Bounds for Differentially Private Cut Release</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2611.19538">arXiv</a> · <a href="https://github.com/liuchliuch/dp-cut-release-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Approximating Combinatorial Contracts with Arbitrary Costs</div>
        <div class="publication-authors">Xiaotie Deng, Hanyu Li, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">SOSA 2027 · <a href="https://arxiv.org/abs/2609.35803">arXiv</a> · <a href="https://github.com/liuchliuch/combinatorial-contracts-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Cardinality-Constrained Randomized Assortments with Balanced Market Share</div>
        <div class="publication-authors">Xiaotie Deng, Hanyu Li, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.35802">arXiv</a> · <a href="https://github.com/liuchliuch/balanced-assortments-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Exact Hill Shares Are Simultaneous Guarantees</div>
        <div class="publication-authors">Bo Li, Hanyu Li, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.35801">arXiv</a> · <a href="https://github.com/liuchliuch/exact-hill-shares-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Optimal Covariance Inflation under Gaussian Tilts</div>
        <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.08930">arXiv</a> · <a href="https://github.com/liuchliuch/gaussian-tilt-covariance-lean">Lean</a></div>
      </li>

      <li class="publication">
      <div class="publication-title">Bounded Relative Boundary Implies Narrow DNF Approximation</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.00240">arXiv</a> · <a href="https://github.com/liuchliuch/narrow-dnf-lean">Lean</a></div>
    </li>

      <li class="publication">
        <div class="publication-title">Independent Set Discovery on Biclique-Free Graphs Is Fixed-Parameter Tractable</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.27837">arXiv</a> · <a href="https://github.com/liuchliuch/independent-set-discovery-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">Lower Bounds for Domination-Type Problems Parameterized by Rank-Width</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Boning Meng. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2608.18854">arXiv</a> · <a href="https://github.com/liuchliuch/rankwidth-domination-lean">Lean</a></div>
      </li>

      <li class="publication">
        <div class="publication-title">A Correlation-Gap Bound for Nonlinear Gaussian PCA</div>
        <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2607.15035">arXiv</a> · <a href="https://github.com/liuchliuch/gaussian-pca-lean">Lean</a></div>
      </li>
    </ol>
  </div>
  <div class="research-group" data-research-group="ml" role="region" aria-labelledby="machine-learning-title">
    <h3 class="research-group-title" id="machine-learning-title">Machine learning</h3>
    <ol class="publication-list">
      <li class="publication">
        <div class="publication-title">The Exact Cost of Additive Contamination in Distribution Learning</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Hanyu Li. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
        <div class="publication-details">AAAI 2027</div>
      </li>

      <li class="publication">
        <div class="publication-title">The Exact Polynomial Price of Moment-Order Adaptation in Heavy-Tailed Bandits</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Hanyu Li. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
        <div class="publication-details">AAAI 2027 (Oral)</div>
      </li>

      <li class="publication">
        <div class="publication-title">Beyond the Uniform Cube: Dimension-Independent Certificate Finding under Boolean Product Distributions</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Hanyu Li. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
        <div class="publication-details">AAAI 2027</div>
      </li>

      <li class="publication">
        <div class="publication-title">Forward-KL Risk Bounds for Conjugate MAP at Every Sample Size</div>
        <div class="publication-authors"><strong>Chenghua Liu</strong> and Hanyu Li. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
        <div class="publication-details">AAAI 2027 (Oral)</div>
      </li>

      <li class="publication" aria-describedby="motion-priors-note">
        <div class="publication-title">Flow-Matched Motion Priors: Online Optimal-Transport Rewards for Imitation Learning<sup class="paper-note-mark" aria-hidden="true">†</sup></div>
        <div class="publication-authors">Yilin Zou, <strong>Chenghua Liu</strong>, Chenglong Wu, and Fanghua Jiang. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
        <div class="publication-details">Preprint · <a href="https://arxiv.org/abs/2609.15631">arXiv</a></div>
      </li>
    </ol>
    <p class="paper-note" id="motion-priors-note"><span aria-hidden="true">†</span> <em>Unharnessed.</em></p>
  </div>
</section>

<section class="home-section publications-section" aria-labelledby="publications-title">
  <h2 id="publications-title">Publications <span class="section-era">(Ancient)</span></h2>

  <ol class="publication-list">
    <li class="publication">
      <div class="publication-title">Quantum Communication Lower Bounds for Search Problems via Matrix Discrepancy</div>
      <div class="publication-authors">Minbo Gao, <strong>Chenghua Liu</strong>, Guangxu Yang, and Tianyi Zhang. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">SODA 2027 · <a href="https://arxiv.org/abs/2607.08517">arXiv</a></div>
    </li>

    <li class="publication">
      <div class="publication-title">Lévy-Khintchine Structure Enables Fast-Forwardable Lindbladian Simulation</div>
      <div class="publication-authors">Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details"><em>Physical Review Letters</em> · <a href="https://journals.aps.org/prl/accepted/29072Y78A3e1f69775ac7c56757f9afcfd0003bc9">APS</a> · <a href="https://arxiv.org/abs/2511.10253">arXiv</a></div>
    </li>

    <li class="publication">
      <div class="publication-title">Quantum Speedups for Log-Concave Sampling from Local Structure</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong>, Qisheng Wang, and Zhengfeng Ji. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
      <div class="publication-details"><span title="Not accepted to NeurIPS 2026">🪦 NeurIPS 2026 <em>casualty</em></span> (<abbr class="rip-mark" tabindex="0" data-tooltip="Laid to rest on arXiv. For eternity." aria-label="R.I.P. — Laid to rest on arXiv. For eternity.">R.I.P.</abbr>) · <a href="https://arxiv.org/abs/2609.20253">arXiv</a></div>
    </li>

    <li class="publication">
      <div class="publication-title">Quantum Composite Hypothesis Testing with Small Error</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Qisheng Wang. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
      <div class="publication-details"><a class="venue-link" href="https://neurips.cc/virtual/2026/poster/155745">NeurIPS 2026</a> · <a href="https://arxiv.org/abs/2611.39646">arXiv</a></div>
    </li>

    <li class="publication">
      <div class="publication-title">Accelerating Regression Tasks with Quantum Algorithms</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong> and Zhengfeng Ji. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
      <div class="publication-details">ICML 2026 · <a href="https://arxiv.org/abs/2509.24757">arXiv</a></div>
    </li>

    <li class="publication">
      <div class="publication-title">Quantum Speedup for Hypergraph Sparsification</div>
      <div class="publication-authors"><strong>Chenghua Liu</strong>, Minbo Gao, Zhengfeng Ji, and Mingsheng Ying. <abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr></div>
      <div class="publication-details">ICML 2025 · <a href="https://arxiv.org/abs/2505.01763">arXiv</a> · <a href="{{ '/files/2505.01763-Poster.pdf' | relative_url }}">Poster</a></div>
    </li>

    <li class="publication">
      <div class="publication-title">Quantum Speedup for Sampling Random Spanning Trees</div>
      <div class="publication-authors">Simon Apers, Minbo Gao, Zhengfeng Ji, and <strong>Chenghua Liu</strong>. <abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr></div>
      <div class="publication-details">ICALP 2025 · <a href="https://arxiv.org/abs/2504.15603">arXiv</a> · <a href="{{ '/files/2504.15603-Poster.pdf' | relative_url }}">Poster</a> · <a href="{{ '/files/2504.15603-Lecture.pdf' | relative_url }}">Lecture</a></div>
    </li>
  </ol>
</section>

<aside class="author-order-notes" aria-label="Author order notes">
  <p><abbr class="order-mark" data-order="Alphabetical order" aria-label="Alphabetical order">A</abbr><span>Alphabetical order, common in theoretical fields.</span></p>
  <p><abbr class="order-mark" data-order="Contribution order" aria-label="Contribution order">C</abbr><span>Authors listed in order of contribution.</span></p>
</aside>
