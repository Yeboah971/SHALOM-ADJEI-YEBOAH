---
layout: page
title: Research directions
description: Where I am heading. Groundwater, contamination, geohazards and data-driven geoscience, and the open questions that link them.
importance: 0
category: research
---

<style>
  .rd-hero {
    position: relative;
    overflow: hidden;
    border-radius: 14px 14px 0 0;
    padding: 2.4rem 2rem 5.5rem;
    margin: 0.5rem 0 2rem;
    color: #fff;
    background: linear-gradient(160deg, #0b3d5c 0%, #0e6a8f 45%, #2aa3c4 100%);
  }
  .rd-hero p {
    position: relative;
    z-index: 2;
    max-width: 46rem;
    margin: 0;
    font-size: 1.1rem;
    line-height: 1.65;
    color: #eaf7fb;
  }
  .rd-hero .rd-kicker {
    font-size: 0.8rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #9fe3f2;
    margin-bottom: 0.6rem;
  }
  .rd-hero svg.rd-waves {
    position: absolute;
    left: 0;
    bottom: 0;
    width: 200%;
    height: 90px;
    z-index: 1;
    animation: rd-drift 18s linear infinite;
  }
  .rd-hero svg.rd-waves.rd-back {
    animation-duration: 28s;
    animation-direction: reverse;
    opacity: 0.55;
    bottom: 8px;
  }
  @keyframes rd-drift {
    from {
      transform: translateX(0);
    }
    to {
      transform: translateX(-50%);
    }
  }
  @media (prefers-reduced-motion: reduce) {
    .rd-hero svg.rd-waves {
      animation: none;
    }
  }
  .rd-hero .rd-bubble {
    position: absolute;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.12);
    z-index: 1;
  }
  .rd-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 1.25rem;
    margin-bottom: 2rem;
  }
  .rd-card {
    position: relative;
    background: var(--global-card-bg-color);
    border: 1px solid var(--global-divider-color);
    border-top: 4px solid var(--rd-accent);
    border-radius: 12px;
    padding: 1.4rem 1.4rem 1.1rem;
    box-shadow: 0 6px 18px rgba(14, 106, 143, 0.08);
    transition:
      transform 0.2s ease,
      box-shadow 0.2s ease;
  }
  @media (min-width: 700px) {
    .rd-card:last-child:nth-child(odd) {
      grid-column: 1 / -1;
    }
  }
  .rd-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 24px rgba(14, 106, 143, 0.16);
  }
  .rd-card .rd-icon {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--rd-accent);
    margin-bottom: 0.9rem;
  }
  .rd-card .rd-icon svg {
    width: 26px;
    height: 26px;
    fill: none;
    stroke: #fff;
    stroke-width: 1.8;
    stroke-linecap: round;
    stroke-linejoin: round;
  }
  .rd-card .rd-num {
    position: absolute;
    top: 0.9rem;
    right: 1.1rem;
    font-size: 2.2rem;
    font-weight: 300;
    color: var(--rd-accent);
    opacity: 0.35;
  }
  .rd-card h3 {
    font-size: 1.15rem;
    margin: 0 0 0.5rem;
    color: var(--global-text-color);
  }
  .rd-card p {
    font-size: 0.95rem;
    color: var(--global-text-color-light);
    margin-bottom: 0.7rem;
  }
  .rd-card ul {
    list-style: none;
    padding: 0;
    margin: 0;
  }
  .rd-card li {
    position: relative;
    padding-left: 1.3rem;
    margin-bottom: 0.5rem;
    font-size: 0.93rem;
    color: var(--global-text-color);
  }
  .rd-card li::before {
    content: "";
    position: absolute;
    left: 0.15rem;
    top: 0.45rem;
    width: 8px;
    height: 11px;
    background: var(--rd-accent);
    border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
    transform: rotate(180deg);
  }
  .rd-divider {
    display: block;
    width: 100%;
    height: 28px;
    margin: 0.5rem 0 1.5rem;
  }
  .rd-tools {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1rem;
  }
  .rd-tools span {
    padding: 0.3rem 0.8rem;
    border-radius: 999px;
    font-size: 0.85rem;
    color: var(--global-text-color);
    background: rgba(42, 163, 196, 0.12);
    border: 1px solid rgba(42, 163, 196, 0.35);
  }
</style>

<div class="rd-hero">
  <span class="rd-bubble" style="width:90px;height:90px;right:6%;top:12%"></span>
  <span class="rd-bubble" style="width:40px;height:40px;right:18%;top:48%"></span>
  <span class="rd-bubble" style="width:22px;height:22px;right:11%;top:62%"></span>
  <p class="rd-kicker">Below the water table</p>
  <p>
    I work across hydrogeology, engineering geology and data science, and I am open to new methods and collaborations in all of them. These are
    the five themes I want to build on, each with questions I find genuinely open.
  </p>
  <svg class="rd-waves rd-back" viewBox="0 0 2400 90" preserveAspectRatio="none" aria-hidden="true">
    <path
      fill="#7fd3e6"
      d="M0 45 C150 15 300 75 450 45 S750 15 900 45 1200 75 1200 45 C1350 15 1500 75 1650 45 S1950 15 2100 45 2400 75 2400 45 V90 H0Z"
    />
  </svg>
  <svg class="rd-waves" viewBox="0 0 2400 90" preserveAspectRatio="none" aria-hidden="true">
    <path
      fill="var(--global-bg-color)"
      d="M0 55 C200 25 400 80 600 55 S1000 25 1200 55 C1400 80 1600 25 1800 55 S2200 80 2400 55 V90 H0Z"
    />
  </svg>
</div>

<div class="rd-grid">
  <div class="rd-card" style="--rd-accent:#0e7fa8">
    <span class="rd-num">01</span>
    <div class="rd-icon">
      <svg viewBox="0 0 24 24"><path d="M12 2.5s-6 6.6-6 11a6 6 0 0 0 12 0c0-4.4-6-11-6-11z" /><path d="M9 15a3 3 0 0 0 3 3" /></svg>
    </div>
    <h3>Contaminant transport and water quality</h3>
    <p>
      Plumes from mines, tailings and agriculture follow preferential pathways that sparse boreholes rarely capture, and models calibrated to water
      levels say little about them.
    </p>
    <ul>
      <li>
        How reliably can we forecast when a plume reaches a well or river, and which data (concentrations, tracer tests, geophysics) reduce that
        uncertainty most?
      </li>
      <li>How do sorption and redox control metals, arsenic and nitrate in tropical, weathered aquifers?</li>
    </ul>
  </div>

  <div class="rd-card" style="--rd-accent:#1b9aaa">
    <span class="rd-num">02</span>
    <div class="rd-icon">
      <svg viewBox="0 0 24 24"
        ><circle cx="12" cy="12" r="9" /><path d="M3.5 9h17M3.5 15h17" /><path d="M12 3c2.5 2.6 3.5 5.6 3.5 9s-1 6.4-3.5 9c-2.5-2.6-3.5-5.6-3.5-9s1-6.4 3.5-9z"
      /></svg>
    </div>
    <h3>Groundwater under global change</h3>
    <p>
      Recharge, abstraction and land use are all shifting at once, and many aquifers in West Africa and southern Europe are poorly monitored.
    </p>
    <ul>
      <li>How will climate and land-use change alter recharge and groundwater–surface water exchange in data-scarce basins?</li>
      <li>Can managed aquifer recharge and nature-based solutions buffer droughts and seawater intrusion?</li>
    </ul>
  </div>

  <div class="rd-card" style="--rd-accent:#2a7ab8">
    <span class="rd-num">03</span>
    <div class="rd-icon">
      <svg viewBox="0 0 24 24"
        ><circle cx="12" cy="12" r="2" /><ellipse cx="12" cy="12" rx="9" ry="3.6" /><ellipse cx="12" cy="12" rx="9" ry="3.6" transform="rotate(60 12 12)" /><ellipse
          cx="12"
          cy="12"
          rx="9"
          ry="3.6"
          transform="rotate(120 12 12)"
      /></svg>
    </div>
    <h3>Isotopes and hydrochemistry as tracers</h3>
    <p>Environmental isotopes and major-ion chemistry record where water came from and what it has passed through.</p>
    <ul>
      <li>How can isotopic and multivariate fingerprints separate natural sources (fluoride, iron, manganese) from mining and urban pollution?</li>
      <li>How old is the water that communities depend on, and how fast is it renewed?</li>
    </ul>
  </div>

  <div class="rd-card" style="--rd-accent:#3c6e91">
    <span class="rd-num">04</span>
    <div class="rd-icon">
      <svg viewBox="0 0 24 24"><path d="M2 20l6.5-11 4 6 3-4.5L22 20z" /><path d="M4 20c2-1.2 4-1.2 6 0s4 1.2 6 0 4-1.2 6 0" /></svg>
    </div>
    <h3>Geohazards and mine water</h3>
    <p>Water drives most slope failures, embankment problems and tailings dam incidents.</p>
    <ul>
      <li>How do pore pressure and seepage evolve in tailings storage facilities and open-pit slopes, and how can monitoring give early warning?</li>
      <li>How should flood and landslide susceptibility maps account for changing rainfall and land cover?</li>
    </ul>
  </div>

  <div class="rd-card" style="--rd-accent:#14866d">
    <span class="rd-num">05</span>
    <div class="rd-icon">
      <svg viewBox="0 0 24 24"><path d="M4 19V5M4 19h16" /><path d="M7 15l3.5-4 3 2.5L20 7" /><circle cx="20" cy="7" r="1.2" /></svg>
    </div>
    <h3>Data-driven geoscience</h3>
    <p>
      Machine learning, geostatistics and remote sensing can fill gaps that field data alone cannot, as long as their uncertainty is honest.
    </p>
    <ul>
      <li>When can data-driven models and surrogates be trusted outside the conditions they were trained on?</li>
      <li>How can satellite data (Sentinel, Landsat, GRACE) be combined with sparse ground observations to map groundwater and its risks?</li>
    </ul>
  </div>
</div>

<svg class="rd-divider" viewBox="0 0 600 28" preserveAspectRatio="none" aria-hidden="true">
  <path d="M0 14 C50 2 100 26 150 14 S250 2 300 14 400 26 450 14 550 2 600 14" fill="none" stroke="#2aa3c4" stroke-width="2" opacity="0.6" />
  <path d="M0 20 C50 8 100 32 150 20 S250 8 300 20 400 32 450 20 550 8 600 20" fill="none" stroke="#0e6a8f" stroke-width="1.5" opacity="0.35" />
</svg>

### Tools

<div class="rd-tools">
  <span>MODFLOW 6 (flow and transport)</span><span>FloPy</span><span>PEST++</span><span>Python</span><span>scikit-learn</span><span>Kriging / GSTools</span
  ><span>QGIS</span><span>ArcGIS Pro</span><span>Rocscience Slide3 and RS3</span>
</div>
