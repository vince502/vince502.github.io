---
layout: post
title: "From build to physics with MCAgent"
categories: [projects]
permalink: /mcagent/from-build-to-physics/
---

I often find myself going back to the same figure in a paper with a new Monte Carlo sample. When the simulation disagrees with the data, I want to know how much of the discrepancy I can account for by changing the generator, its version, or some of the physics settings. Sometimes I need a separate build just to make one of these comparisons. Setting up the software can get quite involved, especially when I’m working on several processes at once.

## Simulating heavy-quark production

One example I’ve been working on is the production of a prompt J/ψ inside a jet. We can reconstruct the J/ψ from the two muons it decays into. I’m interested in how much of the jet’s transverse momentum the J/ψ carries. I’ll call that fraction *z*.

<figure style="margin: 1.5rem auto; max-width: 48rem;">
  <a href="{{ '/assets/images/heavy-quark-factorization.svg' | relative_url }}">
    <img src="{{ '/assets/images/heavy-quark-factorization.svg' | relative_url }}" width="880" height="590" style="display: block; width: 100%; height: auto;" alt="Two gluons scatter back to back. Opposite the recoil jet, the green cone shows a charm quark and antiquark forming a J/ψ that decays to two oppositely charged muons, along with a radiated gluon." />
  </a>
  <figcaption>One possible history of a J/ψ in a jet, shown schematically. Two gluons carrying fractions <i>x</i>₁ and <i>x</i>₂ of the proton momenta scatter back to back in the transverse plane. In the green cone, a charm quark and antiquark form a J/ψ, which decays to μ⁺μ⁻. Only one gluon emission is shown.</figcaption>
</figure>

In this example, the charm pair comes from a gluon splitting in the parton shower. In other events, the pair can be produced directly in the hard scattering. To study how these choices affect the prediction for *z*, I need to know which part of the simulation to vary.

<ol>
  <li><strong>Incoming partons.</strong> <a href="https://www.lhapdf.org/index.html">LHAPDF</a> gives me access to parton distribution functions (PDFs), which describe how the proton’s momentum is distributed among quarks and gluons at a given scale.</li>
  <li><strong>Hard scattering.</strong> I can use <a href="https://arxiv.org/abs/1405.0301">MadGraph5_aMC@NLO</a> to calculate the matrix elements. Together with the PDFs, they determine the rate and kinematics of the hard scattering.</li>
  <li><strong>Parton shower and hadronization.</strong> <a href="https://arxiv.org/abs/2203.11601">PYTHIA 8.3</a> or Herwig 7 can simulate further radiation and the formation of hadrons.</li>
  <li><strong>Decays.</strong> I can let the generator handle the decays or use <a href="https://doi.org/10.1016/S0168-9002(01)00089-4">EvtGen</a> for selected heavy hadrons.</li>
  <li><strong>Analysis.</strong> With Rivet, I can apply the same event selection and binning to samples from different generators.</li>
</ol>

For many processes, PYTHIA can also generate the hard scattering. Which programs I use depends on what I want to compare.

Two generators may differ in the precision of their calculations or the way they implement an approximation. In the case of hadronization, we’re also limited by our understanding of how quarks and gluons form hadrons. A tune that describes one measurement well can miss another. Sometimes the agreement varies considerably even within the phase space of a single measurement. [Monte Carlo event-generator review](https://arxiv.org/abs/2605.16036)

By varying the settings, I can check how much my conclusions depend on the model and where tuning might improve the agreement with data. After a software update, I repeat the comparison to see whether a prediction I’ve been using has changed.

## Running a study with MCAgent

I wrote MCAgent so I could leave the software setup to an AI agent and ask it to calculate a particular observable with the resources available on our lab server.

I usually start by giving the agent a figure from a paper. I ask it to work out the collision settings, event selection, binning and normalization. I also ask explicitly for a Docker build, a generator card, a Rivet analysis and a small pilot run.

The pilot gives me a chance to check the settings and see how many events actually end up in the bins I’m interested in. From there I can ask for a larger run, specifying either the number of events or the precision I want, along with limits on CPU, memory, running time and disk space. One way I save disk space is to have Rivet read the events through a named pipe as the generator produces them. I can keep the histograms without ever writing the full event sample to disk.

I’ve put the build recipes, generator and decay cards, adapters and example analyses in the [MCAgent repository on GitHub](https://github.com/vince502/MCAgent). Each run can record the software, settings, random seed and requested output. Keeping the generator and analysis separate lets me reuse the same build for several variations. When there’s room on the server, I can run several jobs independently with different random seeds.

For the J/ψ study, I compared the simulated *z* distribution with the CMS measurement in proton–proton collisions at 5.02 TeV.

Recent versions of PYTHIA come with several tunes and a choice of physics models. For this comparison I used PYTHIA 8.313 with OniaShower and analyzed the events with Rivet. OniaShower uses nonrelativistic quantum chromodynamics (NRQCD) to simulate quarkonium production during the parton shower, as described by [Cooke et al. (2024)](https://doi.org/10.1140/epjc/s10052-024-12760-3).

For jets with transverse momentum between 30 and 40 GeV, my PYTHIA sample with OniaShower misses the overall shape of the *z* distribution shown in [CMS Figure 4](https://cms-results.web.cern.ch/cms-results/public-results/publications/HIN-19-007/index.html#Figure_004).

<figure style="margin: 1.5rem auto; max-width: 44rem;">
  <a href="{{ '/assets/images/jpsi-pythia-8313.png' | relative_url }}">
    <img src="{{ '/assets/images/jpsi-pythia-8313.png' | relative_url }}" style="display: block; width: 100%; height: auto;" alt="The PYTHIA 8.313 OniaShower curve rises towards z = 1, while the CMS points peak near 0.6 and then fall." />
  </a>
  <figcaption>Prompt J/ψ in jets at 5.02 TeV. The PYTHIA 8.313 distribution is normalized over 0.22 &lt; <i>z</i> &lt; 1. The bars and shaded boxes show the statistical and systematic uncertainties on the CMS data.</figcaption>
</figure>

Both the unweighted and weighted *z* distributions generated with Herwig 7 differ markedly in shape from the CMS data.

<figure style="margin: 1.5rem 0;">
  <a href="{{ '/assets/images/jpsi-herwig-snapshots.png' | relative_url }}">
    <img src="{{ '/assets/images/jpsi-herwig-snapshots.png' | relative_url }}" loading="lazy" style="display: block; width: 100%; height: auto;" alt="Unweighted (left) and weighted (right) Herwig 7 distributions compared with CMS data." />
  </a>
  <figcaption>Herwig 7 predictions without event weights (left) and with event weights (right). The comparison is qualitative because the normalization ranges differ and the samples span two collision energies. <a href="https://doi.org/10.17182/hepdata.95234.v1/t1">CMS data on HEPData</a></figcaption>
</figure>

<details>
  <summary>Read the CMS paper</summary>
  <p>CMS Collaboration, <cite>Fragmentation of jets containing a prompt J/ψ meson in PbPb and pp collisions at 5.02 TeV</cite>, Physics Letters B 825, 136842 (2022). <a href="https://doi.org/10.1016/j.physletb.2021.136842">Journal article</a> · <a href="https://arxiv.org/pdf/2106.13235">Open PDF</a></p>
  <iframe src="https://arxiv.org/pdf/2106.13235" title="Full CMS paper on prompt J/ψ in jets" loading="lazy" referrerpolicy="no-referrer" style="display: block; width: 100%; height: 70vh; min-height: 22rem; border: 0;"></iframe>
</details>

<details>
  <summary>Read the OniaShower paper</summary>
  <p>Naomi Cooke, Philip Ilten, Leif Lönnblad and Stephen Mrenna, <cite>Non-relativistic quantum chromodynamics in parton showers</cite>, The European Physical Journal C (2024). <a href="https://doi.org/10.1140/epjc/s10052-024-12760-3">Journal article</a> · <a href="https://arxiv.org/pdf/2312.05203">Open PDF</a></p>
  <iframe src="https://arxiv.org/pdf/2312.05203" title="Full paper by Cooke et al. on quarkonium production in parton showers" loading="lazy" referrerpolicy="no-referrer" style="display: block; width: 100%; height: 70vh; min-height: 22rem; border: 0;"></iframe>
</details>

I’d like to know how much of the disagreement with the CMS data we can resolve by tuning the generator. We still have an incomplete understanding of how quarkonium forms and how its production is related to the surrounding parton shower. It’s hard to tell from the *z* distribution alone which part of the model we should change.

We can use existing measurements to constrain the model parameters and quantify how well a single tune describes several observables at once. Independent measurements differential in several variables would give us a more stringent test of the same tune. For instance, after tuning to the inclusive *z* distribution, I’d keep the parameters fixed and check how well we predict its shape in different bins of jet transverse momentum and rapidity.

Each time we try a new tune, we have to generate and analyze another Monte Carlo sample. On the experimental side, a new measurement takes time both for the analysis itself and for the review within the collaboration.

For a given comparison, I’d like to specify which parameters are relevant to the physics and over what range it makes sense to vary them. MCAgent could then automate the generation and analysis over this smaller region of parameter space within a fixed computing budget. I plan to add checks on the generator settings and event weights, record each step and track how often the agent finishes a study within budget.

We could then use Bayesian inference to see which ranges of parameters are consistent with the data and where even the best tunes fall short. This could also help us decide what to measure next. If two tunes describe the available data equally well, I’d like to know where their predictions differ by more than the uncertainty we expect to achieve experimentally. That’s a comparison I’d want to make before committing to a new analysis.

I started working on MCAgent at a hackathon with a friend of mine who’s an AI engineer. I was getting ready to graduate and my friend had other commitments, so we never got around to publishing it at the time.

I’ve been using [MCAgent]({{ '/mcagent/' | relative_url }}) in my own research, and I’m finally sharing it here.

Thanks for reading.
