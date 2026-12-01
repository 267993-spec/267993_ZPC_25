+++
date = '2026-12-01T20:00:00+01:00'
draft = false
title = "Biotribology of a 3D-Printed Partial Talus Implant"
linkTitle = "Bachelor's Thesis"
kicker = "Research · Bachelor's thesis · In progress"
lead = "Which implant surface is kindest to the cartilage it rubs against? I am designing and running the experiments that should answer this for a new type of custom ankle implant."
menu = "main"
weight = 15
tags = [
    "Biotribology",
    "Research",
    "Computer vision",
]
+++

<div class="facts">
  <div><span>Supervisor</span>prof. Ing. Martin Vrbka, Ph.D.</div>
  <div><span>Institute</span>Institute of Machine and Industrial Design, FME BUT</div>
  <div><span>Status</span>Methodology designed · project defence 10 Dec 2026</div>
  <div><span>Goal</span>Experimental comparison of 7 surfaces · journal paper</div>
</div>

## Why this matters

After a serious ankle injury, typically on a motorbike, a bicycle or a scooter, the talus bone can lose its blood supply and slowly die. This condition is called avascular necrosis. The standard treatment is to fuse the talus with the tibia: the pain goes away, but the ankle loses its mobility for good.

A new alternative replaces the entire talus with a **custom implant 3D-printed from metal** (Ti6Al4V or CoCrMo). The joint keeps moving, but the implant now slides directly against the living cartilage of the tibia. The method is so new that patients have been followed for at most two years, and there is very little data on what the implant surface does to that cartilage over time.

<figure class="narrow">
  <img src="/267993_ZPC_25/images/thesis/problem.jpg" alt="Partial talus implant articulating against the tibial cartilage">
  <figcaption><b>Fig. 1</b> — The tribological pair: a metal talus implant (bottom) sliding against tibial cartilage lubricated by synovial fluid</figcaption>
</figure>

**The problem:** there is no solid basis for choosing the material and coating of the articulating surface so that it protects the cartilage. **Why it matters:** a better surface can extend the life of the implant and postpone the fusion that patients are trying to avoid.

## What we know, and what is missing

From the literature I worked through four questions:

- **Why do these implants fail?** It cannot be said yet: only case reports and small cohorts with follow-up of two years or less.
- **What materials are used?** Additively manufactured Ti6Al4V, sometimes with a UHMWPE layer; the coatings considered are DLC (best mechanical properties) and TiN.
- **What are the conditions in the ankle during walking?** Contact pressures of about 2–4.5 MPa (locally 3.7–4.5 MPa), sliding speeds of 36 ± 14 mm/s and motion of 5–10 mm.
- **Which surface is kindest to cartilage?** CFR-PEEK wears cartilage the most, titanium performs about as well as UHMWPE, and SPMK-g-PEEK and DLC look promising, but none of this has been verified for the talus.

The gap is clear: **nobody has compared candidate surfaces under identical conditions for a partial ankle implant.** My thesis is built around three research questions:

1. How does the coefficient of friction against cartilage differ between the tested material–coating combinations?
2. How does cartilage wear differ, and how does the surface topography change for selected variants?
3. What effect will the surface treatment have on the lifetime of the implant?

## Objective and success criteria

The goal is to **design a methodology and experimentally compare friction and cartilage wear for seven material–coating combinations, then identify the most suitable one.** I set the success criteria before starting the experiments:

- **K1 Friction:** steady-state coefficient of friction for all variants V1–V7 under identical, physiologically derived conditions.
- **K2 Wear:** area of cartilage damage measured by computer vision and verified by manual segmentation, plus topography of the best and worst variant.
- **K3 Statistics:** differences in friction and damage evaluated at a significance level of α = 0.05.

## Test matrix

Seven variants, each tested four times, give **28 tribological tests**; the two extreme variants are then run for up to 24 hours.

<div class="table-wrap">
<table>
  <tr><th>Substrate</th><th>Uncoated</th><th>DLC</th><th>TiN</th><th>SPMK-g</th></tr>
  <tr><td><b>Ti6Al4V</b> (AM)</td><td>V1</td><td>V3</td><td>V4</td><td>—</td></tr>
  <tr><td><b>CoCrMo</b> (AM)</td><td>V2</td><td>V5</td><td>—</td><td>—</td></tr>
  <tr><td><b>PEEK</b> (CM/AM)</td><td>V6</td><td>—</td><td>—</td><td>V7</td></tr>
</table>
</div>

SPMK-g-PEEK is particularly interesting: a hydrophilic polymer brush grafted onto PEEK binds water and may help the cartilage rehydrate, much like the natural lubrication of a healthy joint.

## Experimental setup: pin-on-plate

A cartilage pin is pressed against a plate of the tested material and slides back and forth in a lubricant on an **Anton Paar TRB3 tribometer**. Each test follows the same protocol: 10 minutes of loading, 10 minutes of relaxation, a 6-hour tribological test, recovery, and photography of the cartilage.

<figure>
  <svg viewBox="0 0 640 250" role="img" aria-label="Pin-on-plate test schematic" style="width:100%;height:auto;background:#fff;border-radius:12px;border:1px solid var(--border)">
    <defs><marker id="ar" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 z" fill="#c2410c"/></marker>
      <marker id="ab" markerWidth="10" markerHeight="10" refX="5" refY="5" orient="auto-start-reverse"><path d="M0,1 L9,5 L0,9 z" fill="#334155"/></marker></defs>
    <line x1="320" y1="18" x2="320" y2="62" stroke="#c2410c" stroke-width="3" marker-end="url(#ar)"/>
    <text x="332" y="38" font-family="Inter,Arial" font-size="15" fill="#c2410c" font-style="italic">F<tspan font-size="11" dy="4">N</tspan></text>
    <rect x="240" y="66" width="160" height="40" rx="4" fill="#e2e8f0" stroke="#334155"/>
    <text x="410" y="82" font-family="Inter,Arial" font-size="13" fill="#334155">3D-printed holder</text>
    <path d="M262,106 L378,106 L372,128 Q320,160 268,128 Z" fill="#fcd9bd" stroke="#9a3412"/>
    <text x="320" y="124" text-anchor="middle" font-family="Inter,Arial" font-size="13" fill="#7c2d12">cartilage pin</text>
    <rect x="60" y="138" width="520" height="12" fill="#bfdbfe" opacity=".7"/>
    <text x="64" y="134" font-family="Inter,Arial" font-size="12" fill="#1d4ed8">lubricant, room temperature</text>
    <rect x="60" y="150" width="520" height="26" fill="#cbd5e1" stroke="#334155"/>
    <text x="320" y="168" text-anchor="middle" font-family="Inter,Arial" font-size="13" fill="#0f172a">tested material with surface treatment (plate)</text>
    <line x1="80" y1="205" x2="560" y2="205" stroke="#334155" stroke-width="2" marker-start="url(#ab)" marker-end="url(#ab)"/>
    <text x="320" y="232" text-anchor="middle" font-family="Inter,Arial" font-size="13" fill="#334155">reciprocating motion: stroke 10 mm · f ≈ 1.6 Hz · v<tspan font-size="10" dy="3">max</tspan><tspan dy="-3"> = 0.05 m/s</tspan></text>
  </svg>
  <figcaption><b>Fig. 2</b> — Pin-on-plate arrangement (own schematic)</figcaption>
</figure>

**Sliding speed.** From gait analysis I took the interval of maximum contact pressure during the stance phase, which gives a peak sliding velocity of about **0.05 m/s**. Assuming harmonic motion, v = π · f · s, a 10 mm stroke requires a frequency of about 1.6 Hz.

**Contact pressure.** The target is **3.5–4 MPa**, the local maxima reported during standing and walking rather than the average. The catch is that literature pressures apply to the conformal cartilage-on-cartilage contact of a real joint, while a pin on a flat plate creates a different contact. I therefore control the tests by a constant normal force and calibrate it with **Fujifilm Prescale** pressure-sensitive film: the pin is pressed against a hydrogel through the film, and the colour intensity of the imprint gives the contact pressure.

<figure>
  <div class="pair">
    <img src="/267993_ZPC_25/images/thesis/pin_setup.jpg" alt="Cartilage pin pressed on hydrogel with Prescale film">
    <span>→</span>
    <img src="/267993_ZPC_25/images/thesis/prescale.jpg" alt="Imprint on Fujifilm Prescale film">
  </div>
  <figcaption><b>Fig. 3</b> — Calibrating the load: cartilage pin on hydrogel with Prescale film (left) and the resulting pressure imprint (right)</figcaption>
</figure>

**Sample preparation.** Pins of bovine cartilage (Ø ≈ 10 mm) are punched out, stored in PBS at −20 °C so that a stock is ready in advance, thawed gently by rotation in air at 38 °C, and clamped in a 3D-printed holder.

## Measuring wear with computer vision

Measuring cartilage damage by eye is slow and subjective. I am therefore developing a **Python computer-vision pipeline** that works on photos taken under identical lighting, magnification, orientation and distance. It detects scratches and areas of changed surface and turns them into a single number: the damaged area. Every result is checked against manual segmentation of the same images, and the surface topography of the extreme variants is measured on a Keyence microscope.

<figure>
  <div class="trio">
    <img src="/267993_ZPC_25/images/thesis/cv_before.jpg" alt="Cartilage before the test">
    <img src="/267993_ZPC_25/images/thesis/cv_scratches.jpg" alt="Detected scratches">
    <img src="/267993_ZPC_25/images/thesis/cv_surface.jpg" alt="Detected surface change">
  </div>
  <figcaption><b>Fig. 4</b> — Cartilage before the test (left); after the test with detected scratches in red (middle) and detected change of the surface in yellow (right)</figcaption>
</figure>

## Plan and risks

<div class="table-wrap">
<table>
  <tr><th>Period</th><th>Work package</th></tr>
  <tr><td>Nov 2026</td><td>Design and finalisation of the methodology (project submitted 6 Dec)</td></tr>
  <tr><td>Nov–Dec 2026</td><td>Tools and pilot tests</td></tr>
  <tr><td>Dec 2026 – Jan 2027</td><td>Characterisation of samples (Sa, Sq, Sz, contact angle)</td></tr>
  <tr><td>Jan–Feb 2027</td><td>Main experimental series (≈ 28 h of tribometer time per week)</td></tr>
  <tr><td>Feb 2027</td><td>Evaluation and additional measurements</td></tr>
  <tr><td>Feb–Mar 2027</td><td>Processing the results, consultations</td></tr>
  <tr><td>Mar–May 2027</td><td>Finalising the thesis and the journal article</td></tr>
</table>
</div>

The experiments need about **225 hours** of tribometer time. I identified three main risks in advance, each with a fallback: variability of the cartilage (unified preparation and records of origin), inaccurate optical evaluation (standardised photography and manual checks), and the 60 N force limit of the tribometer, which might not be enough for 3.5–4 MPa (an early pilot test, and a smaller contact or a justified lower pressure if needed).

The project is a direct continuation of the experimental work of the BioTribology Research Group, and its results should give surgeons and implant designers the first like-for-like comparison of surfaces for partial talus replacement.
