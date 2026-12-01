+++
date = '2026-05-02T12:00:00+02:00'
draft = false
title = "Mechatronic Elevator Safety System"
linkTitle = "Elevator Safety System"
kicker = "Mechatronics · Team project · Led a team of five"
lead = "A working elevator model with two independent safety brakes and a hydraulic buffer, built to catch a falling cabin. Designed, calculated, built and drop-tested by our team of five, which I led."
tags = [
    "Mechatronics",
    "Machine design",
    "Control",
]
+++

<div class="facts">
  <div><span>Course</span>Project – Mechatronic System Design (ZP8), FME BUT</div>
  <div><span>Team</span>5 students · my role: team leader</div>
  <div><span>Process</span>PDR → CDR → build → drop tests → FAR</div>
  <div><span>Result</span>Cabin caught safely in every drop test</div>
</div>

What happens when the rope of an elevator snaps? This project answers that question with real hardware. The task was to design a safety system that protects a test cabin of **2.5 ± 0.5 kg** in free fall on a vertical track longer than **130 cm**, at a nominal speed of **0.2 m/s**, with a deceleration of at most **2 g** during braking. We followed the same stages as an industrial development project: a Preliminary Design Review, a Critical Design Review, manufacturing, experimental verification and a Final Acceptance Review.

<figure class="narrow">
  <img src="/267993_ZPC_25/images/elevator/photo_overall.jpg" alt="The finished elevator model">
  <figcaption><b>Fig. 1</b> — The finished elevator, ready for drop tests</figcaption>
</figure>

## Two independent ways to stop a cabin

The system is built on **redundancy**: two completely independent safety branches, backed up by a hydraulic buffer at the bottom of the shaft.

- **Active (mechatronic) brake:** an accelerometer on the cabin detects free fall, and servos pull steel cables that brake the cabin. A **PID controller** adjusts the braking so that the deceleration stays within the limit.
- **Passive (mechanical) brake:** a centrifugal speed governor, the same principle real elevators have used for over a century, triggers wedge safety gears when the cabin overspeeds. A solenoid allows the passive brake to be activated on command.
- **Hydraulic buffer:** the last line of defence at the bottom of the shaft.

During development we added a backup activation channel: a second accelerometer independently monitors the cabin, and if the active branch does not react in time, it triggers the passive brake on its own. All live parts are covered and earthed, the gearbox is guarded from both sides, and the solenoids have their own cooling because the manufacturer allows only about two minutes of continuous switching.

<figure>
  <img src="/267993_ZPC_25/images/elevator/render_passive_levers.jpg" alt="Levers of the passive braking system">
  <figcaption><b>Fig. 2</b> — Levers of the passive braking system (CAD render)</figcaption>
</figure>

<div class="gallery g2">
  <figure><img src="/267993_ZPC_25/images/elevator/render_wedges.jpg" alt="Wedge seating and cable guides"><figcaption>Wedge seating and cable guides</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/render_cabin.jpg" alt="Cabin"><figcaption>Cabin</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/render_drive.jpg" alt="Drive and electronics board"><figcaption>Drive and electronics board</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/render_governor.jpg" alt="Centrifugal governor"><figcaption>Centrifugal governor</figcaption></figure>
</div>

## From CAD to hardware

The load-bearing frame is made of aluminium profiles, and most functional parts are 3D-printed from PETG or laser-cut from PMMA. Below is the real assembly built from the model above.

<div class="gallery">
  <figure><img src="/267993_ZPC_25/images/elevator/photo_bottom.jpg" alt="Bottom part of the elevator"><figcaption>Bottom part with the cabin</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/photo_levers.jpg" alt="Passive brake levers"><figcaption>Passive brake levers</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/photo_cabin.jpg" alt="Cabin"><figcaption>Cabin</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/photo_electronics.jpg" alt="Drive and electronics"><figcaption>Drive and electronics</figcaption></figure>
  <figure><img src="/267993_ZPC_25/images/elevator/photo_governor.jpg" alt="Centrifugal governor"><figcaption>Centrifugal governor</figcaption></figure>
</div>

## Assembly drawing of the cabin

The cabin with both braking mechanisms is documented in a full assembly drawing with sections, details and a bill of materials of 38 items.

<figure>
  <img src="/267993_ZPC_25/images/elevator/drawing_cabin.jpg" alt="Assembly drawing of the cabin">
  <figcaption><b>Fig. 3</b> — Assembly drawing 05-B-300-KABINA-2026 · <a href="/267993_ZPC_25/docs/05-B-300-KABINA-2026.pdf" target="_blank" rel="noopener">open the full PDF ↗</a></figcaption>
</figure>

## Calculations

### Centrifugal governor and activation speed

The governor works as a contest between two effects. The centrifugal force on the governor arm grows with the square of the angular velocity and tries to swing the arm outwards; a spring holds it back. Treating the arm as a homogeneous rod and integrating the moment of the elementary centrifugal forces dF = ω² r dm along its length gives the equilibrium of moments about the pivot B:

<div class="equation">ρ ω² S<sub>0</sub> · (L<sub>1</sub>² − L<sub>2</sub>²) / 2 · |r<sub>B</sub>| · sin(α + φ) = k L<sub>2</sub>² sin φ</div>

The left side is the moment of the centrifugal forces and the right side is the moment of the spring. The spring stiffness follows from

<div class="equation">k = G d⁴ / (8 D³ n<sub>a</sub>) ≈ 0.93 N/mm</div>

for d = 0.6 mm, D = 8.2 mm, n<sub>a</sub> = 8 and G = 80 GPa. Solving the equilibrium for the speed at which the arm breaks free gives **n = 5.6 s⁻¹**, which with a 12 mm pulley corresponds to an **activation speed of 0.211 m/s**.

### Braking distance

For both brakes we assumed the worst case: the rope breaks while the cabin is standing, and the cabin accelerates under gravity. The total braking distance is the sum of three parts: the distance until the cabin reaches the activation speed, the distance travelled during the reaction time of the system, and the braking distance itself (uniform deceleration of 1.8 g).

<div class="equation">s = s<sub>1</sub> + s<sub>2</sub> + s<sub>3</sub></div>

The result is a maximum braking distance of **112.6 mm for the active brake** and **6 mm for the passive wedge brake**.

### Wedge brake

The wedge brake was designed for a maximum deceleration of 2.8 g and a 4 kg cabin, with a wedge angle of 20° and an experimentally measured friction coefficient of f = 0.3217 between the braking materials.

<div class="equation">N = T / f &nbsp;&nbsp;·&nbsp;&nbsp; F<sub>wedge</sub> = N · tan(α<sub>k</sub>) · i / 2</div>

<div class="table-wrap">
<table>
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Normal force on the wedge N</td><td>29.88 N</td></tr>
  <tr><td>Force needed to stop the cabin F<sub>wedge</sub></td><td>43.58 N</td></tr>
  <tr><td>Required lever arm of the wedge brake r<sub>2</sub></td><td>126.27 mm</td></tr>
</table>
</div>

We also checked self-locking: the friction angle arctan(0.3217) ≈ 17.8° is smaller than the 20° wedge angle, so the wedge does not self-lock. That is intentional, because a self-locking safety brake would behave unpredictably.

## Drop tests: theory vs. experiment

We measured the deceleration with an accelerometer on the cabin in four crash scenarios and compared the results with the calculations.

<div class="table-wrap">
<table>
  <tr><th>Parameter</th><th>Theory</th><th>Experiment</th><th>Difference</th></tr>
  <tr><td>Fall from rest – deceleration</td><td>1.8 g</td><td>1.7 g</td><td>−0.1 g</td></tr>
  <tr><td>Fall while moving up – deceleration</td><td>1.8 g</td><td>2.5 g</td><td>+0.7 g</td></tr>
  <tr><td>Fall while moving down – deceleration</td><td>1.8 g</td><td>3.7 g</td><td>+1.9 g</td></tr>
  <tr><td>Fall onto the hydraulic buffer – peak</td><td>2.3 g</td><td>6.26 g</td><td>+3.96 g</td></tr>
  <tr><td>Cabin speed</td><td>0.162 m/s</td><td>0.151 m/s</td><td>−0.011 m/s</td></tr>
  <tr><td>Losses in the linear guides</td><td>—</td><td>9.19 N</td><td>—</td></tr>
  <tr><td>Cabin mass</td><td>&lt; 3 kg</td><td>3.25 kg</td><td>+0.25 kg</td></tr>
</table>
</div>

**The cabin was caught safely in every test.** The fall from rest matched the model almost perfectly, and the cabin speed differed from the calculation by only 0.011 m/s. Falls from motion and the impact on the buffer produced higher decelerations than predicted, and finding out why was the most valuable part of the project:

- **Geometric non-linearity:** the model ignored the changing angle of the servo brake discs. As the disc rotates, the effective lever arm of the braking cable changes non-linearly, which in reality increased the braking force considerably.
- **Rigid-body assumption:** the model treated all parts as perfectly rigid, but the 3D-printed PETG parts flexed under load.
- **Unmodelled resistances:** friction in the carriages and losses in the secondary belt drive, later measured at 9.19 N.
- **The buffer:** the non-linear resistance of the viscous fluid in a narrow gap stopped the cabin too hard. A dynamic CFD simulation or an adjustable relief valve would solve this.
- **Measurement chain:** the accelerometer registered the free fall with a slight delay, and the release mechanism sent a small shock wave through the structure at the start of each fall.

The PID-controlled active brake proved remarkably robust: it still braked reliably after we **added an extra 4 kg** to the cabin, and the drive handled normal travel with an additional 2.5 kg. The structure survived much harsher conditions and a higher mass than it was designed for.

## What I learned

- **Catalogue sensors have physical limits.** The MPU-6050 accelerometer saturated during impacts at its default range and sent clipped data to the controller; we had to reconfigure its registers. Every piece of hardware should be load-tested before it goes into a control loop.
- **Risk management works when it is honest.** Software integration risks were estimated accurately, but our risk matrix missed the brittle fracture of a laser-cut plastic lever under a dynamic shock, which broke the moment the governor locked. We redesigned the part and raised the safety factor for dynamic loads.
- **Leading people is engineering too:** planning the work and time of five people, and connecting the electrical design with the mechanical one in a large assembly.
- Faster and better topology optimisation and presentation renders in Autodesk Inventor.
