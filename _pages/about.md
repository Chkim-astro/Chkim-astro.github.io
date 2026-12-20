---
layout: about
title: about
permalink: /
subtitle: Ph.D. Candidate in High-Energy Astrophysics · <a href='https://astro.chungbuk.ac.kr/' target='_blank'>Chungbuk National University</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Department of Astronomy and Space Science</p>
    <p>Chungbuk National University</p>
    <p>Cheongju, South Korea</p>
    <p><a href="mailto:chkim3867@chungbuk.ac.kr">chkim3867@chungbuk.ac.kr</a></p>
    <p><a href="mailto:chan814391@gmail.com">chan814391@gmail.com</a></p>

selected_papers: false
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false

latest_posts:
  enabled: false
---

I am a Ph.D. candidate in the Department of Astronomy and Space Science at **Chungbuk National University** (South Korea), specializing in **High-Energy Astrophysics**.

My research focuses on understanding particle acceleration, relativistic outflows, and broadband nonthermal emission in extreme Galactic environments — particularly **Pulsar Wind Nebulae (PWNe)** and **Supernova Remnants (SNRs)**. I combine broadband X-ray observations (*Chandra*, *XMM-Newton*, *NuSTAR*, *NICER*, and *Swift*) with **time-dependent multi-zone broadband SED and spatial evolution modeling** of PWNe to connect X-ray observations with TeV/PeV gamma-ray measurements (H.E.S.S., HAWC, Tibet ASγ, and LHAASO).

<div style="clear: both;"></div>

---

## Research

### PWN–SNR Structure & Reverberation

<div class="row justify-content-sm-center mt-3">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/pwn_schematic.png" title="Schematic structure of a PWN inside an SNR" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/research/R_pwn.gif" title="PWN dynamical expansion and reverberation animation" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Left:</b> Schematic cross-section of a young composite PWN–SNR system showing the central pulsar, termination shock, PWN, unshocked cold ejecta, reverse shock, contact discontinuity, and SNR forward shock. <b>Right:</b> Dynamical evolution of the SNR forward shock, reverse shock, PWN boundary, and termination shock through the reverberation phase.
</div>

### Time-Dependent Multi-Zone PWN Modeling (G54.1+0.3)

To simultaneously reproduce the broadband spectral energy distribution (SED) and spatially resolved multi-wavelength profiles of pulsar wind nebulae, I develop a time-dependent 1D PWN evolution model that couples shock dynamics, radial magnetic-field and flow profiles, and energy-dependent relativistic lepton transport.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_sed_los.gif" title="Time-dependent broadband SED evolution" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_radius_evolution.gif" title="PWN and SNR shock radius evolution" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Left:</b> Time evolution of the line-of-sight integrated broadband SED (synchrotron and inverse Compton components) compared with multi-wavelength observations from radio to TeV/PeV energies. <b>Right:</b> Expansion history of the SNR forward shock, reverse shock, and PWN boundary radius over 2.8 kyr.
</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_flux_radio.gif" title="Projected Radio emission map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_flux_xray.gif" title="Projected X-ray emission map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_flux_tev.gif" title="Projected TeV gamma-ray emission map" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Projected 2D surface brightness maps in the <b>Radio</b> (left), <b>X-ray</b> (middle), and <b>TeV gamma-ray</b> (right) bands. Cyan and dashed yellow circles mark the PWN boundary and SNR forward shock, respectively.
</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_sbp_xray.gif" title="Radial X-ray surface brightness profile" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_gamma_xray.gif" title="Radial X-ray photon index profile" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    <b>Left:</b> Model X-ray surface brightness profile compared with observational data. <b>Right:</b> Radial X-ray photon index $$\Gamma(r)$$ illustrating progressive synchrotron cooling with distance from the pulsar.
</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_particles_gt1TeV.gif" title="Spatial distribution of E > 1 TeV electrons" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_particles_lt100GeV.gif" title="Spatial distribution of E < 100 GeV electrons" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Spatial distribution of relativistic leptons with $$E > 1\ \mathrm{TeV}$$ (left) versus $$E < 100\ \mathrm{GeV}$$ (right), illustrating rapid radiative burn-off of multi-TeV particles near the center compared to broad transport of lower-energy particles.
</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_profile_B.gif" title="Radial magnetic field profile B(r)" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_profile_V.gif" title="Radial bulk flow velocity profile V(r)" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Time-evolving radial profiles of the magnetic field strength $$B(r)$$ (left) and bulk flow velocity $$V(r)$$ (right) across the PWN and surrounding SNR ejecta.
</div>

<div class="row justify-content-sm-center mt-3">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/research/anim_compare_1d_white.gif" title="Normalized 1D multi-wavelength surface brightness profiles" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Comparison of normalized 1D projected surface brightness profiles across radio, X-ray, and TeV gamma-ray bands.
</div>

---

## Publications

Full publication records are also available on [ORCID](https://orcid.org/0000-0003-0226-9524) and [NASA ADS](https://ui.adsabs.harvard.edu/search/q=orcid%3A0000-0003-0226-9524&sort=date%20desc%2C%20bibcode%20desc).

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

---

## Talks & Awards

### Oral Presentations

- **2026 UTokyo PeVatron Workshop** — *April 21–22, 2026*
- **2026 KAS Spring Meeting** (Korean Astronomical Society) — *April 8–10, 2026*
- **PWN Workshop at Columbia University** (Virtual) — *July 28–29, 2025*
- **2023 KAS Fall Meeting** (Korean Astronomical Society) — *October 18–20, 2023*
- **2021 KAS Fall Meeting** (Korean Astronomical Society) — *October 13–15, 2021*

### Poster Presentations

- **2025 HEAD Meeting** (AAS High Energy Astrophysics Division) — *October 12–17, 2025*
- **2024 AAS Summer Meeting** (American Astronomical Society) — *June 9–13, 2024*

### Honors, Fellowships & Grants

- **Presidential Science Scholarship for Graduate Students** (대학원 대통령 과학 장학금) — *2025 – Present*
- **Ph.D. Candidate Research Grant** (박사과정생연구장려금), National Research Foundation of Korea (NRF) — *2025 – Present*
- **Altwell Mincho Scholarship** (앨트웰 민초 장학금) — *2016 – 2021*
