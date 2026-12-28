---
layout: page
permalink: /research/
title: Research Interests
nav: true
nav_order: 1
---

{% include pub-style.html %}
<style>
  .lead-statement {
    font-size: 1.15rem;
    font-weight: 400;
    color: var(--global-theme-color);
    border-left: 3px solid var(--global-theme-color);
    padding-left: 1rem;
    margin: 1.5rem 0;
  }
  article h4 { margin-top: 2.5rem; margin-bottom: 0.5rem; }
  .publications { margin-top: 0; }
  .publications ol.bibliography { margin-bottom: 0; }
  .publications ol.bibliography li { margin-bottom: 0.75rem; }
</style>

[Cosmic Inflation](#inflation) · [CMB B Modes](#bmodes) · [Primordial Black Holes](#pbhs) · …

---

## Cosmic Inflation {#inflation}

<p class="lead-statement">Inflation provides the leading explanation for the origin of cosmic structure, linking microscopic physics in the early universe to the macroscopic properties of the cosmos.</p>

In the inflationary paradigm, the seeds of cosmic structure originate as quantum fluctuations of the vacuum amplified by the accelerated expansion of spacetime. The statistical properties of these fluctuations are imprinted in observables like the cosmic microwave background (CMB) and the large-scale distribution of matter, offering a window into the physics of the very early universe. Current observations constrain only the simplest statistical properties of primordial fluctuations and remain broadly consistent with many inflationary models, leaving questions of the inflationary energy scale, field content, and dynamics unresolved. My research explores these questions from both phenomenological and fundamental perspectives. 

Recently, I have been especially interested in understanding the quantum nature of inflationary perturbations. Inflation provides a rare setting in which both quantum theory and gravity are simultaneously important, and so understanding how these fluctuations evolve could offer insights into their interplay. At the same time, understanding the quantum evolution of these perturbations may be practically important for accurate predictions of cosmological observables, particularly for phenomena sensitive to rare fluctuations, such as primordial black holes. 

While the conventional picture holds that these perturbations should rapidly become effectively classical after horizon exit, my work has shown that this need not be the case. During departures from slow roll, quantum coherences can instead be generated and grow on the super-horizon scales responsible for seeding structure. This growth can outpace decoherence for physically motivated backgrounds, allowing these quantum features to remain relevant to the subsequent evolution. I am currently developing a phase-space framework based on the Wigner function and the effective field theory (EFT) of inflation to identify how these quantum features might affect cosmological observables. For example, quantum coherence may leave distinctive signatures in higher-point correlation functions, such as configurations of the CMB bispectrum and trispectrum.

Beyond these quantum aspects, I am interested in the broader phenomenology of inflationary dynamics, and in particular scenarios involving departures from the standard single-field slow-roll paradigm. Examples I have worked on include stochastic effects and quantum diffusion near flat regions in the inflaton potential, localized features in the potential arising from particle production or backreaction, and more complex potential landscapes involving additional fields. These departures leave distinctive observational features, such as primordial non-Gaussianities and enhanced small-scale power, which can lead to scalar-induced gravitational waves and primordial black holes. 

<div class="row justify-content-center mt-3">
  <div class="col-sm-8">{% include figure.liquid path="assets/img/wigner.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 1.</b> Wigner function (a phase-space representation of the quantum state) for a long-wavelength mode of the curvature perturbation during slow roll (left) and ultra-slow roll (right). During slow roll, the state remains a globally positive Gaussian, and so admits an effective classical, stochastic description. During departures from slow roll, by contrast, the state develops interference fringes and regions of negativity which reflect the presence of quantum coherences.</div>

#### Selected Work

<div class="publications">
{% bibliography --query @*[key=Ireland:2026txt] --group_by none %}
{% bibliography --query @*[key=Ireland:2026hmy] --group_by none %}
</div>

---

## CMB B Modes {#bmodes}
…

---

## Primordial Black Holes {#pbhs}
…
