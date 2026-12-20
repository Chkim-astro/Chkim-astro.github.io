---
layout: page
title: Time-Dependent Multi-Zone PWN Modeling
description: Dynamical evolution, broadband SED, and spatially resolved X-ray modeling of young and evolved Pulsar Wind Nebulae.
img: assets/img/research/anim_sed_los.gif
importance: 1
category: modeling
related_publications: true
---

Pulsar wind nebulae (PWNe) are premier laboratories for studying relativistic shock acceleration, magnetic-field structure, and particle transport from radio through ultra-high-energy (PeV) gamma rays. While evolutionary one-zone (EOZ) models capture global spectral evolution and stationary multi-zone (MZ) models describe radial X-ray variations, reproducing both the broadband spectral energy distribution (SED) and spatially resolved profiles simultaneously requires a **time-dependent multi-zone framework** {% cite an2026gamma park2026ctb87 %}.

Below are animations from our time-dependent 1D PWN evolution model (applied to the young PWN **G54.1+0.3** up to $$t = 2.8\ \mathrm{kyr}$$), tracking shock dynamics, internal magnetic field and flow profiles, broadband emission, and radial X-ray observables.

### Broadband SED & Dynamical Radius Evolution

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/anim_sed_los.gif" title="Time-dependent broadband SED evolution" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/anim_radius_evolution.gif" title="PWN and SNR shock radius evolution" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Left:</b> Time evolution of the line-of-sight integrated broadband SED (synchrotron and inverse Compton components) compared with multi-wavelength observations from radio to TeV/PeV energies. <b>Right:</b> Expansion history of the SNR forward shock, reverse shock, and PWN boundary radius over 2.8 kyr.
</div>

### Spatially Resolved X-Ray Diagnostics

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_sbp_xray.gif" title="Radial X-ray surface brightness profile" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_gamma_xray.gif" title="Radial X-ray photon index profile" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Left:</b> Evolution of the model X-ray surface brightness profile compared with observational measurements. <b>Right:</b> Radial X-ray photon index $$\Gamma(r)$$ illustrating progressive synchrotron cooling as relativistic electrons are transported outward from the pulsar.
</div>

### Internal Radial Profiles & Multi-Band Comparison

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_profile_B.gif" title="Radial magnetic field profile B(r)" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_profile_V.gif" title="Radial bulk flow velocity profile V(r)" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Time-evolving radial profiles of the magnetic field strength $$B(r)$$ (left) and bulk flow velocity $$V(r)$$ (right) across the PWN and surrounding SNR ejecta.
</div>

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_compare_1d_white.gif" title="Normalized 1D multi-wavelength surface brightness profiles" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Comparison of normalized 1D projected surface brightness profiles across radio, X-ray, and TeV gamma-ray bands, highlighting the energy-dependent nebula size caused by synchrotron burn-off.
</div>
