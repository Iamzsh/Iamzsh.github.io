---
layout: personal
title: "Research"
permalink: /research/
body_class: page-research
elastic_demo: true
excerpt: "The mechanics of soft and living matter, from odd elasticity and tissue deformation to buckling on curved surfaces and elastic waves in metamaterials."
---

<div class="research-page">
  <header class="research-intro">
    <h1>Research</h1>
    <p>What determines the shape a material takes under load, and when does that shape become unstable? Continuum mechanics relates the deformation of living tissues and active solids to their geometry, the loads they bear, and the forces they generate internally.</p>
  </header>

  <section class="research-topic" aria-labelledby="active-title">
    <div class="research-topic__copy">
      <h2 id="active-title">Elasticity beyond equilibrium</h2>
      <p>Odd elasticity can make a square rotate under the same load that turns a passive square into a rectangle. How does activity change the shapes and instabilities that emerge at large deformations in two and three dimensions?</p>
    </div>
    <figure class="research-figure">
      <a class="research-figure__link" href="{{ '/images/research/odd-elasticity-response.png' | relative_url }}" aria-label="View the full-size passive and odd elasticity comparison">
        <img src="{{ '/images/research/odd-elasticity-response.png' | relative_url }}" width="1500" height="748" alt="Side-by-side bifurcation diagrams compare a passive square forming rectangular branches with an odd square that rotates and, for matched material parameters, forms parallelogram branches." decoding="async">
      </a>
      <figcaption>The same loading can produce different shapes in passive and odd elastic solids. <a href="https://arxiv.org/abs/2605.02476">Figure source</a>.</figcaption>
    </figure>
  </section>

  <section class="research-topic" aria-labelledby="tissues-title">
    <div class="research-topic__copy">
      <h2 id="tissues-title">How tissues deform</h2>
      <p>In a fruit fly embryo, the tissue that will form the hindgut changes from a ring to a keyhole shape. Simple models explore how this change depends on the tissue’s mechanical properties, forces from neighbouring tissues, and the geometry of the embryo. Related work examines how a hollow tissue such as a cyst responds to a local force.</p>
    </div>
    <figure class="research-figure">
      <a class="research-figure__link" href="{{ '/images/research/embryo-development-0-20min.png' | relative_url }}" aria-label="View the full-size embryo microscopy images at 0 and 20 minutes">
        <img src="{{ '/images/research/embryo-development-0-20min.png' | relative_url }}" width="1318" height="884" alt="Fluorescence microscopy of a Drosophila embryo at 0 min and 20 min, showing the red-labelled hindgut primordium changing from a ring to a keyhole shape against cyan-labelled nuclei." loading="lazy" decoding="async">
      </a>
      <figcaption>The <i>Drosophila</i> hindgut at 0 min and 20 min, as the keyhole shape emerges. Live-embryo microscopy; scale bar: 100 µm. <a href="https://doi.org/10.1073/pnas.2505160122">Image source</a>.</figcaption>
    </figure>
  </section>

  <section class="research-topic" aria-labelledby="geometry-title">
    <div class="research-topic__copy">
      <h2 id="geometry-title">Geometry and instability</h2>
      <p>An elastic line confined to a curved surface can deviate from a geodesic even before compression. Curvature, confinement, and thickness all affect when a structure buckles and what shape it takes. For models of rods, plates, and shells, a central question is when stretching and bending must be treated together.</p>
    </div>
    <figure class="research-figure">
      <a class="research-figure__link" href="{{ '/images/research/curved-surface-buckling.png' | relative_url }}" aria-label="View the full-size curved-surface buckling figure">
        <img src="{{ '/images/research/curved-surface-buckling.png' | relative_url }}" width="1500" height="835" alt="A straight elastic line buckles on a plane; on a curved surface, the relaxed line can already differ from a geodesic before compression." loading="lazy" decoding="async">
      </a>
      <figcaption>Curvature changes the shapes an elastic line can adopt. <a href="https://doi.org/10.1103/63py-ph5s">Figure source</a>.</figcaption>
    </figure>
  </section>

  <section class="research-topic" aria-labelledby="waves-title">
    <div class="research-topic__copy">
      <h2 id="waves-title">Elastic waves and metamaterials</h2>
      <p>Stretching a soft fibre can change the speed of elastic waves travelling through it. Earlier work on mechanical metamaterials explored how the arrangement of a lattice can steer waves along curved paths and control their polarisation.</p>
    </div>
    <figure class="research-figure">
      <a class="research-figure__link" href="{{ '/images/research/elastic-waveguiding.jpg' | relative_url }}" aria-label="View the full-size elastic waveguiding figure">
        <img src="{{ '/images/research/elastic-waveguiding.jpg' | relative_url }}" width="1626" height="535" alt="A wave scatters into the bulk at a curved boundary in an unstructured solid; a designed lattice guides it along the curve." loading="lazy" decoding="async">
      </a>
      <figcaption>A structured lattice guides elastic waves along a curved path. <a href="https://doi.org/10.1016/j.jmps.2023.105226">Figure source</a>.</figcaption>
    </figure>
  </section>

  <details class="research-demo" data-elastic-disclosure>
    <summary>A small experiment: deform an elastic sheet</summary>
    <div class="research-demo__content">
      <p>Click and drag a point to see how the surrounding sheet responds. Its outer edges are held fixed.</p>
      <div class="elastic-field" data-elastic-field>
        <canvas aria-label="Interactive linear elastic sheet with fixed outer edges. Use a pointer to drag a local patch; the surrounding grid shows the displacement field."></canvas>
      </div>
      <p class="elastic-field__caption">A simple linear-elastic model, with deformation kept small. The research figures above link to the corresponding papers.</p>
    </div>
  </details>
</div>
