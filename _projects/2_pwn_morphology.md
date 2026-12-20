---
layout: page
title: Multi-Wavelength Morphology & Particle Transport
description: Projected Radio, X-ray, and TeV gamma-ray emission maps and energy-dependent lepton transport in evolving PWNe.
img: assets/img/research/anim_flux_xray.gif
importance: 2
category: modeling
related_publications: true
---

The apparent size and morphology of a pulsar wind nebula vary dramatically with photon energy. Freshly accelerated multi-TeV electrons lose energy rapidly via synchrotron radiation and remain concentrated near the pulsar wind termination shock, producing compact X-ray nebulae, whereas longer-lived GeV–TeV electrons fill a much larger volume and generate extended radio and inverse-Compton TeV emission {% cite kim2024j1849 park2026ctb87 %}.

### Projected Multi-Wavelength Emission Maps

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/anim_flux_radio.gif" title="Projected Radio emission map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/anim_flux_xray.gif" title="Projected X-ray emission map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/anim_flux_tev.gif" title="Projected TeV gamma-ray emission map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Time evolution of projected 2D surface brightness maps from our 1D PWN model in the <b>Radio</b> (left), <b>X-ray</b> (middle), and <b>TeV gamma-ray</b> (right) bands. Cyan and dashed yellow circles indicate the PWN boundary and SNR forward shock, respectively.
</div>

### Energy-Dependent Relativistic Lepton Transport

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_particles_gt1TeV.gif" title="Spatial distribution of E > 1 TeV electrons" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/anim_particles_lt100GeV.gif" title="Spatial distribution of E < 100 GeV electrons" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Simulated spatial distribution of relativistic leptons with $$E > 1\ \mathrm{TeV}$$ (left) versus $$E < 100\ \mathrm{GeV}$$ (right), showing the stark contrast between rapid radiative cooling of high-energy electrons and broad transport of lower-energy particles.
</div>

### PWN–SNR Structure & Reverberation

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/pwn_schematic.png" title="Schematic structure of a PWN inside an SNR" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/research/R_pwn.gif" title="PWN dynamical expansion and reverberation animation" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Left:</b> Schematic cross-section of a young composite PWN–SNR system showing the central pulsar, termination shock, PWN, unshocked cold ejecta, reverse shock, contact discontinuity, and SNR forward shock. <b>Right:</b> Dynamical evolution of the SNR forward shock, reverse shock, PWN boundary, and termination shock through the reverberation phase, leaving observable spectral and morphological signatures such as those studied in CTB 87 {% cite park2026ctb87 %}.
</div>
