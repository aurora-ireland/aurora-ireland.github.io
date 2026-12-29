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
  article hr { margin-top: 2.5rem; margin-bottom: 1rem; }
  .publications { margin-top: 0; }
  .publications ol.bibliography { margin-bottom: 0; }
  .publications ol.bibliography li { margin-bottom: 0.75rem; }
</style>

[Cosmic Inflation](#inflation) · [Gravitational Waves](#gw) · [Primordial Black Holes](#pbhs) · [Cosmological Phase Transitions](#pts) · [Dark Matter](#dm)

---

## Cosmic Inflation {#inflation}

<p class="lead-statement">Inflation provides the leading explanation for the origin of cosmic structure, linking microscopic physics in the early universe to the macroscopic properties of the cosmos.</p>

In the inflationary paradigm, the seeds of cosmic structure originate as quantum fluctuations of the vacuum amplified by the accelerated expansion of spacetime. The statistical properties of these fluctuations are imprinted in observables like the cosmic microwave background (CMB) and the large-scale distribution of matter, offering a window into the physics of the very early universe. Current observations constrain only the simplest statistical properties of primordial fluctuations and remain broadly consistent with many inflationary models, leaving questions of the inflationary energy scale, field content, and dynamics unresolved. My research explores these questions from both phenomenological and fundamental perspectives. 

Recently, I have been especially interested in understanding the quantum nature of inflationary perturbations. Inflation provides a rare setting in which both quantum theory and gravity are simultaneously important, and so understanding how these fluctuations evolve could offer insights into their interplay. At the same time, understanding the quantum evolution of these perturbations may be practically important for accurate predictions of cosmological observables, particularly for phenomena sensitive to rare fluctuations, such as primordial black holes. 

While the conventional picture holds that these perturbations should rapidly become effectively classical after horizon exit, my work has shown that this need not be the case. During departures from slow roll, quantum coherences can instead be generated and grow on the super-horizon scales responsible for seeding structure. This growth can outpace decoherence for physically motivated backgrounds, allowing these quantum features to remain relevant to the subsequent evolution. I am currently developing a phase-space framework based on the Wigner function and the effective field theory (EFT) of inflation to identify how these quantum features might affect cosmological observables. For example, quantum coherence may leave distinctive signatures in higher-point correlation functions, such as configurations of the CMB bispectrum and trispectrum.

Beyond these quantum aspects, I am interested in the broader phenomenology of inflationary dynamics, and in particular scenarios involving departures from the standard single-field slow-roll paradigm. Examples I have worked on include stochastic effects and quantum diffusion near flat regions in the inflaton potential, localized features in the potential arising from particle production or backreaction, and more complex potential landscapes involving additional fields. These departures leave distinctive observational features, such as primordial non-Gaussianities and enhanced small-scale power, which can lead to scalar-induced gravitational waves and primordial black holes. 

<div class="row justify-content-center mt-5">
  <div class="col-sm-8">{% include figure.liquid path="assets/img/wigner.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 1.</b> Wigner function (a phase-space representation of the quantum state) for a long-wavelength mode of the curvature perturbation during slow roll (left) and ultra-slow roll (right). During slow roll, the state remains Gaussian and globally positive, and so admits an effective classical description. By contrast, during departures from slow roll, the state develops interference fringes and regions of negativity which reflect the presence of quantum coherences.</div>

#### Selected Work

<div class="publications">
{% bibliography --query @*[key=Ireland:2026txt] --group_by none %}
{% bibliography --query @*[key=Ireland:2026hmy] --group_by none %}
</div>

---

## Gravitational Waves {#gw}

<p class="lead-statement">Gravitational waves offer an especially clean window into the early universe, allowing us to peer into epochs before the universe became transparent to light.</p>

Gravitational waves are propagating distortions of spacetime generated by the acceleration of massive objects (more precisely, by distributions of mass-energy with a time-varying quadrupole moment). Because they interact very weakly with matter, they can carry information about their sources across cosmic history largely unscathed. Strong gravitational waves from individual events like black hole mergers can be detected by ground-based interferometers like LIGO, Virgo, and KAGRA, while the combined signals from weaker or more distant sources—which cannot be resolved individually—contribute to the stochastic gravitational wave background, which can also be probed with interferometers and pulsar timing arrays. Gravitational waves can also imprint a characteristic B-mode polarization pattern in the CMB. Taken together, these approaches can probe gravitational waves across an enormous range of frequencies, providing access to different eras of cosmic history. 

My work explores gravitational waves from a range of early-universe processes, including inflation, scalar-induced gravitational waves, black hole evaporation and mergers, cosmological phase transitions, and topological defects such as cosmic strings and domain walls. For each, the microphysics of the source and the expansion history of the universe combine to predict the gravitational-wave spectrum, whose amplitude and shape encode properties such as the energy scale and epoch at production. Making these predictions robust often requires confronting significant theoretical uncertainties, such as modeling the out-of-equilibrium dynamics of expanding bubble walls or the highly-nonlinear dynamics of cosmic string networks. Given accurate predictions, though, one can put very strong constraints on scenarios beyond the Standard Model and standard cosmological picture by comparing with data.

A central focus of my recent work has been CMB B-mode polarization from post-inflationary sources. A primordial (as opposed to lensing) B-mode signal has long been regarded as a smoking gun for tensor modes produced during inflation, in part because tensor power from post-inflationary sources was expected to be irrelevant on CMB scales. I have shown that this need not be the case. Rather, post-inflationary tensor sources are also capable of observable B-mode signals. This opens an entirely new channel for constraining processes that produce gravitational waves in the early universe, such as cosmological phase transitions. Many of these sources predict the same B-mode spectrum (red curve in Fig. 2) since only their causality-limited white noise tails contribute on CMB scales, and so constitute a universality class of so-called "early causal tensor" (ECT) sources. In collaboration with members of the South Pole Telescope (SPT) Collaboration, I used data from BICEP/Keck, SPTpol, SPT-3G, *Planck*, and *WMAP* to translate this universal prediction into the first observational constraints on the ECT class. The resulting bound can further be mapped to a strong constraint on the ultra-low-frequency stochastic gravitational wave background (see Fig. 3). 

<div class="row justify-content-center mt-5">
  <div class="col-sm-6">{% include figure.liquid path="assets/img/ECT_spectrum.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 2.</b> B-mode power spectra measured by SPT-3G (diamonds), SPTpol (empty circles), and BICEP/Keck (filled circles) compared with the predicted contributions from lensing (dot-dashed gray), inflation (dashed blue), and the ECT universality class (solid red). The ECT and inflationary amplitudes are set to their respective 95% CL upper limits. The ECT limit is primarily driven by the absence of excess power at small angular scales (high multipoles).</div>

<div class="row justify-content-center mt-5">
  <div class="col-sm-6">{% include figure.liquid path="assets/img/ECT_constraints.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 3.</b> Limits on the energy density in gravitational waves today, as parameterized by the spectral density parameter Ω<sub>GW</sub>h<sup>2</sup>. The red shaded region is excluded at 95% CL for gravitational waves from ECT sources, and the dashed red line shows the forecast sensitivity from SPT-3G+. We also show limits (solid shaded) and projected sensitivities (dashed) from various pulsar timing arrays and gravitational-wave interferometers for comparison. Together, these probes span more than twenty orders of magnitude in frequency.</div>

#### Selected Work

<div class="publications">
{% bibliography --query @*[key=Greene:2026one] --group_by none %}
{% bibliography --query @*[key=Zebrowski:2026pye] --group_by none %}
{% bibliography --query @*[key=Greene:2024xgq] --group_by none %}
{% bibliography --query @*[key=Ireland:2023avg] --group_by none %}
</div>

---

## Primordial Black Holes {#pbhs}

<p class="lead-statement">Primordial black holes may form from the collapse of rare overdensities in the early universe. In addition to accounting for some or all of the dark matter, they may also be connected to unresolved astrophysical puzzles.</p>

Many inflationary models feature transient departures from slow roll which amplify fluctuations on small scales. When these fluctuations re-enter the horizon following inflation, the entire horizon-sized region may collapse to form a primordial black hole (PBH) if its density contrast exceeds the critical threshold. The mass of the resulting PBH is determined by that contained in the horizon at the time of collapse, and so unlike astrophysical black holes, PBHs can span many decades in mass—from Planck mass to millions of solar masses. The abundance and spatial distribution of PBHs follow in a quantitative way from the shape of the inflaton potential, and so constraints on PBHs can be used to draw inferences about the small-scale power spectrum—and hence inflation (see Fig. 4). 

My work explores PBHs in this inflationary context, as well as their cosmological signatures and potential astrophysical implications. PBH scenarios can produce gravitational waves through several mechanisms, including binary mergers, graviton emission during Hawking evaporation, and scalar-induced gravitational waves associated with their formation. PBHs in the asteroid mass range remain viable dark matter candidates, while more massive PBHs may help explain otherwise puzzling observations, such as the anomalous orbital decays observed in nearby low-mass X-ray binary systems and the apparent excess of supermassive black holes at high redshift. More broadly, PBHs can affect the growth of cosmic structure, potentially facilitating early star formation and accelerating the formation of the first galaxies (see Fig. 5).

Looking ahead, I am especially interested in how a more complete understanding of PBH formation and population statistics can reveal more about the inflationary perturbations that produced them—in particular, information about the quantum state of these perturbations. During non-slow-roll periods, quantum features develop first far from the origin in phase space, making their effects most pronounced in the tails of probability distributions. Since these same tails govern PBH abundances, the statistics of these rare objects may offer a way to probe the quantum origins of primordial perturbations.

<div class="row justify-content-center mt-5">
  <div class="col-sm-8">{% include figure.liquid path="assets/img/pbh_formation.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 4.</b> Features in the inflaton potential (left) can produce localized enhancements of the primordial power spectrum 𝒫<sub>ℛ</sub> (center) resulting in large density perturbations that collapse to form primordial black holes (right). Conversely, primordial black hole abundances constrain the amplitude of small-scale power, and by extension, the dynamics of inflation.</div>

<div class="row justify-content-center mt-5">
  <div class="col-sm-6">{% include figure.liquid path="assets/img/universe_with_pbhs.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 5.</b> A schematic of the evolution of the universe with (bottom) and without (top) primordial black holes. In addition to sourcing gravitational waves, primordial black holes may help seed structure, potentially leading to early star formation and accelerating galaxy formation.</div>

#### Selected Work

<div class="publications">
{% bibliography --query @*[key=Hooper:2023nnl] --group_by none %}
{% bibliography --query @*[key=Ireland:2024lye] --group_by none %}
</div>

---

## Cosmological Phase Transitions {#pts}

<p class="lead-statement">First-order phase transitions in the early universe can produce copious gravitational waves signaling new physics beyond the Standard Model, and may have played a role in generating the observed matter-antimatter asymmetry.</p>

The early universe is expected to have undergone a series of phase transitions as it expanded and cooled. These include the QCD phase transition, when quarks and gluons became confined within hadrons, and the electroweak phase transition, when the Higgs field acquired its vacuum expectation value, giving mass to most of the known elementary particles. While both transitions are smooth crossovers in the Standard Model, new physics—such as extended Higgs sectors—can make them first order (i.e. with a potential barrier separating the potential minima, see Fig. 6). Hidden sectors beyond the Standard Model may also undergo first-order phase transitions of their own.

First-order phase transitions proceed through the nucleation of true-vacuum bubbles in the metastable phase. The potential energy differential drives the bubbles to expand into the unbroken phase, perturbing and heating the surrounding plasma as it does so (see Fig. 7). The expansion and collision of these bubbles, together with sound waves and turbulence in the plasma, can source gravitational waves, making first-order phase transitions potential probes of physics beyond the Standard Model. A strongly first-order electroweak phase transition is an especially compelling possibility since it is a prerequisite for electroweak baryogenesis, one of the leading explanations for the observed matter-antimatter asymmetry. 

Reliable predictions for phase-transition dynamics are essential for connecting these possibilities with observations. My work develops improved calculations of several key quantities, such as the bubble wall velocity and the finite-temperature effective potential, which governs the phase transition's thermodynamics. These developments enable more accurate predictions of gravitational wave signals and, in the case of the electroweak phase transition, the baryon asymmetry. This research also connects to my work on primordial gravitational waves and CMB B-mode polarization described above. Since gravitational waves from first-order phase transitions at the electroweak scale are expected to peak in the LISA frequency band, resolving these theoretical uncertainties will be important for interpreting future observations.

<div class="row justify-content-center mt-5">
  <div class="col-sm-4">{% include figure.liquid path="assets/img/fopt_potential.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 6.</b> Schematic evolution of the finite-temperature effective potential for a first-order phase transition. At high temperatures T &gt; T<sub>c</sub> (solid), there is a single minimum at the origin in field space. At the critical temperature T = T<sub>c</sub> (dashed), there exist two degenerate minima separated by a potential barrier. As the temperature continues to fall, T &lt; T<sub>c</sub> (dotted), the minimum at ⟨φ⟩ ≠ 0 becomes the global minimum.</div>

<div class="row justify-content-center mt-5">
  <div class="col-sm-4">{% include figure.liquid path="assets/img/fopt_vw.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 7.</b> The bubble wall velocity v<sub>w</sub> is determined by a competition between the pressure from the vacuum energy released in the transition (latent heat), which drives the bubble to expand into the unbroken phase, and friction from particles in the plasma. This quantity is essential for accurate predictions of the gravitational wave spectrum and, in the case of a first-order electroweak phase transition, the baryon asymmetry.</div>

#### Selected Work

<div class="publications">
{% bibliography --query @*[key=Carena:2026rlq] --group_by none %}
{% bibliography --query @*[key=Carena:2025flp] --group_by none %}
</div>

---

## Dark Matter {#dm}

<p class="lead-statement">Dark matter remains one of the clearest indications that our current understanding of fundamental physics is incomplete.</p>

There is now a great wealth of cosmological observations which indicate that approximately 84% of our universe’s mass is in the form of dark matter—non-baryonic matter that does not seem to interact with ordinary matter, except through gravity. Despite decades of searching in laboratory experiments and at colliders, its fundamental nature remains unknown. Viable dark matter candidates span many decades in mass, ranging from ultra-light axion-like particles to ultra-massive compact objects. So far, all of the evidence for dark matter comes from gravitational effects. Since gravity couples democratically to all matter, gravitational probes offer a way to test dark matter’s properties regardless of whether it interacts with ordinary matter in any other way. 

My work develops new ways to use gravitational dynamics to constrain dark matter across cosmological and astrophysical settings. Much of it has relied on dynamical friction: as a massive object moves through a background of lighter particles, it gravitationally deflects them, building an overdense wake behind the object which exerts a drag force called “dynamical friction” (see Fig. 8). Because the strength of this effect depends on the mass and velocity of the object as well as the density and velocity distribution of the background, dynamical friction offers a way to probe the properties of dark matter through its gravitational dynamics alone. This is true regardless of the dark matter mass: In the case that the dark matter is a light particle, dense dark matter environments can exert dynamical friction on stars and black holes moving through them. Alternatively if dark matter consists of massive compact objects, such as primordial black holes or axion minihalos, dynamical friction from these objects can heat stars in ultra-faint dwarf galaxies, or heat the baryon fluid at the end of the cosmic dark ages (potentially impacting the 21-cm signal).

Currently, I am most interested in dark matter in the ultra-light mass range, both because axion-like particles are especially well-motivated in UV-complete scenarios, and because ultra-light dark matter can demonstrate interesting wave effects. Some of our best constraints on ultra-light dark matter in the “fuzzy” regime (m ≲ 10<sup>−18</sup> eV) come from stellar heating. Ultra-light dark matter exhibits stochastic density fluctuations on the scale of the dark matter’s de Broglie wavelength. Intuitively, one can think of these density fluctuations as quasi-particle granules with masses corresponding to the mass contained within the de Broglie volume. These effective granules behave similarly to massive compact objects in that they can gravitationally heat distributions of stars, causing e.g. ultra-faint dwarf galaxies to “puff out”. Interestingly, these quasi-particle granules encode the same physics as Bose-enhanced scattering in the quantum kinetic Boltzmann description, a connection we make concrete in an upcoming work. This connection also motivates the broader question of whether there exist gravitational observables that could reveal information about the quantum state of dark matter. Looking ahead, I plan to pursue this question drawing on insights and tools from my work characterizing the quantum nature of inflationary perturbations. 

<div class="row justify-content-center mt-5">
  <div class="col-sm-6">{% include figure.liquid path="assets/img/dynamical_friction.png" class="img-fluid rounded" %}</div>
</div>
<div class="caption"><b>Figure 8.</b> A schematic of dynamical friction in a scenario with both primordial black holes and particle dark matter. In such a scenario, primordial black holes are expected to host dense dark matter spikes. A star in a binary system with such a black hole experiences dynamical friction as it traverses this background. The resulting energy loss would lead to anomalously fast orbital decay rates for the stellar companion (a possible explanation for those observed in two nearby black hole low-mass X-ray binaries).</div>


#### Selected Work

<div class="publications">
{% bibliography --query @*[key=Bhalla:2025orw] --group_by none %}
{% bibliography --query @*[key=Ireland:2024lye] --group_by none %}
</div>
