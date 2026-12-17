---
layout: default
title: "MCAgent – AI-Assisted Monte Carlo Event Generation for Nuclear/Particle Physics"
permalink: /mcagent/
project: MCAgent
repository: https://github.com/vince502/MCAgent
description: "Use Docker, HepMC and Rivet to compare particle collision simulations with published measurements. Explore a prompt J/ψ in jets example from CMS."
image: /assets/images/jpsi-pythia-8313.png
---
# MCAgent

**AI-assisted Monte Carlo event generation for nuclear and particle physics**

I built MCAgent to answer a recurring question in my research. When a simulation disagrees with a measurement, how much does the prediction change if I switch the generator or its version? Each comparison used to mean another round of compiling dependencies and keeping track of build settings.

MCAgent gives a coding agent the recipes and examples to prepare a simulation from a paper. You choose the measurement, review a small pilot run and decide how much computing time to spend on the full sample.

[Source code on GitHub]({{ page.repository }}) · [Study examples]({{ page.repository }}/tree/main/projects) · [Technical guide]({{ page.repository }}/blob/main/AGENTS.md)

## How much of a jet’s momentum does a J/ψ carry?

CMS measured prompt J/ψ mesons in jets with transverse momentum between 30 and 40 GeV in proton–proton collisions at 5.02 TeV. For each jet, divide the transverse momentum of the J/ψ by that of the jet. The resulting fraction, *z*, is 0.5 when the J/ψ carries half the jet’s transverse momentum.

I generated events with PYTHIA 8.313 using OniaShower and analyzed them with Rivet. To compare the shapes, I normalized the simulated distribution over 0.22 < *z* < 1.

<figure class="project-plot">
  <a href="{{ page.image | relative_url }}"><img src="{{ page.image | relative_url }}" alt="The CMS data peak near z = 0.6 and drop in the last two bins. The PYTHIA prediction rises toward z = 1." /></a>
  <figcaption>PYTHIA puts a larger share of jets in the highest <i>z</i> bin than CMS observed. The bars and boxes show statistical and systematic uncertainties on the data.</figcaption>
</figure>

Could event weights explain the difference for another generator? I checked the Herwig 7 distributions both ways.

<figure class="project-plot">
  <a href="{{ '/assets/images/jpsi-herwig-snapshots.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/images/jpsi-herwig-snapshots.png' | relative_url }}" alt="Unweighted and weighted Herwig 7 distributions both differ in shape from the CMS points." /></a>
  <figcaption>Herwig 7 without weights (left) and with weights (right). Treat this comparison as qualitative because the samples span two collision energies and the normalization ranges differ.</figcaption>
</figure>

[Read the full analysis]({{ site.baseurl }}{% post_url 2026-12-14-mcagent-from-build-to-physics %}) · [CMS paper](https://doi.org/10.1016/j.physletb.2021.136842) · [Download the CMS data](https://doi.org/10.17182/hepdata.95234.v1/t1)

## Generators and reproducible builds

The [Docker recipes]({{ page.repository }}/tree/main/docker/generators) include PYTHIA 8.313 and MadGraph5_aMC@NLO 2.9.21. The Herwig recipe pins a source revision. The [generator catalog]({{ page.repository }}/blob/main/common/instructions/generator_streaming_catalog.json) also covers EPOS4, EPOS4HQ and selected POWHEG workflows. Check the recipe and adapter for your process before choosing a version.

Docker Compose runs the generator and analysis in a defined software environment. To repeat a comparison, keep the image identifiers, generator card, random seed and Rivet analysis alongside the histograms.

## Streaming events to Rivet

A generator or adapter writes each collision as a HepMC record to a named pipe. Rivet reads the records as they arrive, so you can fill histograms without storing the full event sample. Before scaling up, compare a small stream against ordinary file output. Check the event weights, particle relationships and the distribution you intend to publish.

## Run a pilot

Install Docker with the Compose plugin and a coding agent CLI. Clone the repository and open your agent in its root directory.

```sh
git clone https://github.com/vince502/MCAgent.git
cd MCAgent
```

For the example above, start with this request.

> Read Figure 4 of CMS HIN-19-007 (arXiv:2106.13235). Identify the pp selection, binning and normalization for prompt J/ψ in jets. Prepare the Docker images, Compose services, PYTHIA 8.313 OniaShower card and Rivet analysis. Stream 1,000 events through a HepMC pipe to Rivet. Stop and report the seed, configuration, selected counts, histograms and estimated cost of a full run.

Check how many jets passed the cuts. A thousand generated events may yield very few selected jets. Review the cuts and weights before requesting a larger sample with explicit CPU, memory, disk and time limits.

## Citing MCAgent

Link to the [MCAgent repository]({{ page.repository }}) and identify the exact revision with `git rev-parse HEAD`. Cite the generators and analysis tools you used separately. For the comparison above, credit the [CMS measurement](https://doi.org/10.1016/j.physletb.2021.136842) and its [HEPData table](https://doi.org/10.17182/hepdata.95234.v1/t1).
