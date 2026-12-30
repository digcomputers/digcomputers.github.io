---
layout: default
title: Practical AI systems
permalink: /
---

<section class="hero">
  <div class="hero-copy-block">
    <p class="eyebrow">DiG Computers / AI Lab</p>
    <h1>AI research with a practical focus.</h1>
    <p class="hero-copy">
      DiG Computers develops software and conducts research across applied AI,
      information retrieval, and intelligent automation.
    </p>
    <div class="actions">
      <a class="button primary" href="{{ '/research/' | relative_url }}">View research</a>
      <a class="button" href="{{ '/contact/' | relative_url }}">Get updates</a>
    </div>
  </div>
  <div class="cockpit-window">
    <svg class="forecast-viz" viewBox="0 0 480 430" aria-hidden="true" focusable="false">
      <defs>
        <path id="forecast-curve" pathLength="1" d="M40.0 250.0 L56.7 215.0 L73.3 189.4 L90.0 180.0 L106.7 189.4 L123.3 215.0 L140.0 250.0 L156.7 285.0 L173.3 310.6 L190.0 320.0 L206.7 310.6 L223.3 285.0 L240.0 250.0 L256.7 215.0 L273.3 189.4 L290.0 180.0 L306.7 189.4 L323.3 215.0 L340.0 250.0 L356.7 285.0 L373.3 310.6 L390.0 320.0 L406.7 310.6 L423.3 285.0 L440.0 250.0"/>
      </defs>
      <g class="forecast-grid">
        <path d="M40 150 H440 M40 250 H440 M40 350 H440 M120 80 V380 M240 80 V380 M360 80 V380"/>
      </g>
      <path class="forecast-band" d="M40.0 232.0 L56.7 194.4 L73.3 166.2 L90.0 154.2 L106.7 161.0 L123.3 184.1 L140.0 216.5 L156.7 248.9 L173.3 272.0 L190.0 278.8 L206.7 266.8 L223.3 238.6 L240.0 201.0 L256.7 163.4 L273.3 135.2 L290.0 123.2 L306.7 130.0 L323.3 153.1 L340.0 185.5 L356.7 217.9 L373.3 241.0 L390.0 247.8 L406.7 235.8 L423.3 207.6 L440.0 170.0 L440.0 330.0 L423.3 362.4 L406.7 385.5 L390.0 392.2 L373.3 380.3 L356.7 352.1 L340.0 314.5 L323.3 276.9 L306.7 248.7 L290.0 236.8 L273.3 243.5 L256.7 266.6 L240.0 299.0 L223.3 331.4 L206.7 354.5 L190.0 361.2 L173.3 349.3 L156.7 321.1 L140.0 283.5 L123.3 245.9 L106.7 217.7 L90.0 205.8 L73.3 212.5 L56.7 235.6 L40.0 268.0 Z"/>
      <use class="forecast-line" href="#forecast-curve"/>
      <use class="forecast-trail" href="#forecast-curve" stroke-dashoffset="0.15">
        <animate attributeName="stroke-dashoffset" values="0.15;-0.85" dur="6s" repeatCount="indefinite" calcMode="spline" keyTimes="0;1" keySplines=".45 0 .55 1"/>
      </use>
      <g class="forecast-probe">
        <animateMotion dur="6s" repeatCount="indefinite" calcMode="spline" keyTimes="0;1" keySplines=".45 0 .55 1">
          <mpath href="#forecast-curve"/>
        </animateMotion>
        <circle class="probe-pulse" r="6">
          <animate attributeName="r" values="6;22" dur="1.8s" repeatCount="indefinite"/>
          <animate attributeName="opacity" values="0.5;0" dur="1.8s" repeatCount="indefinite"/>
        </circle>
        <circle class="probe-core" r="6"/>
      </g>
    </svg>
    <div class="hud">
      <div class="hud-card">
        <span class="hud-label">System</span>
        <strong>RESEARCH</strong>
        <span>Active / monitoring</span>
      </div>
      <div class="hud-card">
        <span class="hud-label">Vector</span>
        <strong>FORWARD</strong>
        <span>Evidence + forecast</span>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <p class="section-label">01 / Areas of work</p>
  <div class="card-grid">
    <article class="card">
      <span class="card-number">01</span>
      <h2>Applied AI</h2>
      <p>Software experiments using language models and structured data.</p>
    </article>
    <article class="card">
      <span class="card-number">02</span>
      <h2>Intelligent workflows</h2>
      <p>Tools that reduce repetitive work and keep people in control.</p>
    </article>
    <article class="card">
      <span class="card-number">03</span>
      <h2>Information systems</h2>
      <p>Research in retrieval, document understanding, and knowledge organization.</p>
    </article>
  </div>
</section>

<section class="section split">
  <div>
    <p class="section-label">02 / Approach</p>
  </div>
  <div>
    <h2>Define the problem. Test the system. Improve from evidence.</h2>
    <p>
      Projects begin with a specific use case and available information.
      We evaluate implementation choices against measurable results and
      user needs before expanding a prototype.
    </p>
  </div>
</section>

<section class="cta">
  <p class="section-label">03 / Updates</p>
  <h2>Follow project announcements and research updates.</h2>
  <a class="button primary" href="https://mailchi.mp/14c1b67a4822/sign-up">Subscribe</a>
</section>