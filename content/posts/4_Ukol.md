+++
date = '2025-09-22T20:24:11+02:00'
draft = false
title = '3D Scanning of a Printed Chair'
kicker = 'Project 04 · 3D scanning · Reverse engineering'
lead = 'Digitising a 3D-printed chair with a laser scanner and processing the mesh in GOM Inspect.'
tags = [
    "3D scanning",
    "Reverse engineering",
]
+++

For this assignment, I used a *Simscam* laser scanner to digitise a 3D-printed chair. I did not prepare the surface before scanning, as it was not very glossy and the scan worked reliably even without matting.

To ensure accurate alignment and registration of the scans, I stuck reference markers (dots) on the chair and placed control cubes (references) around the object. In the scanner software, I then set the resolution and exposure time: **a resolution of 1 mm** and **an exposure time of 1 ms**. These two values were key to achieving a good balance between capture quality and scanning speed.

After scanning, I exported the data in `.stl` format and opened it in *GOM Inspect* for further processing. In GOM, I carried out the following steps:

- removed the holes caused by the reference dots,
- edited and cleaned the mesh (reduced noise, filled in missing surfaces),
- checked the integrity of the mesh and optimised the triangles for accurate measurement.

Finally, in GOM Inspect I measured several key parameters: the **largest dimension** of the model, **an arbitrarily chosen dimension** (to check printing accuracy) and the **surface area**. These measurements confirmed the reliability of the digitisation and made it possible to compare the resulting STL file with the original CAD model and the actual print.

<figure>
  <img src="/267993_ZPC_25/images/Zidlepriprava.jpg" alt="Chair prepared for scanning">
  <figcaption><b>Fig. 1</b> — Chair prepared for scanning</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Rozliseni.jpg" alt="Resolution and exposure">
  <figcaption><b>Fig. 2</b> — Resolution and exposure settings</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Neupraveny.png" alt="Unprocessed model after scanning">
  <figcaption><b>Fig. 3</b> — Unprocessed model after scanning</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Upraveny.png" alt="Processed model">
  <figcaption><b>Fig. 4</b> — Model after cleaning</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Rozmery.png" alt="Dimensions and surface">
  <figcaption><b>Fig. 5</b> — Analysis of dimensions and surface area</figcaption>
</figure>

The whole process of scanning and post-processing helped me understand the principles of *reverse engineering* and the importance of accurate 3D capture for comparing physical objects with digital models. This assignment showed me how 3D printing and scanning can be combined for effective quality control and reverse modelling.
