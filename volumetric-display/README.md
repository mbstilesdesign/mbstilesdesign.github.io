# Can sound help draw a three-dimensional image?

Morgan Stiles · Independent computational research · December 2026

![Four simulations of a moving horse using acoustic levitation, plasma points, a light sheet and an ultrasound-steered light sheet](Four-Display-Simulations.gif)

The top row estimates a camera view. The bottom row shows where light would fall. Its brightness is unknown. All four panels are simulations.

![Three poses from the computational horse model, colored by depth](horse.png)

A moving horse makes a demanding test for a volumetric display. Its legs cross, its silhouette changes, and the space beneath it should stay dark. How few light sources could draw that motion for several viewers at once?

[Read the working paper](Hologram-Research.pdf) · [Download the simulation data and code](https://raw.githubusercontent.com/mbstilesdesign/mbstilesdesign.github.io/main/volumetric-display/Hologram-Evidence.zip)

## What the simulations suggest

Ultrasound can change how light propagates in air. We modeled a small adjustment to the position of a light sheet in a hypothetical responsive medium. At 532 nm and 490 kHz the predicted shift is just 0.38 mm over half a meter. That modest shift could correct a meaningful alignment error.

We tested 81 grating settings at 101 alignment offsets. With all diffraction orders present, none kept unwanted signal below 5% across the entire sweep. With an ideal filter, 25 did. The best of those by minimum target signal retained at least 71.8% of the aligned reference signal.

The working paper examines 62,604 model evaluations, including controls, and 16 time-dependent fluid cases. It also examines the limits of particle displays and the possibility of a cooler, less expensive plasma source. The sphere simulations track a passive or replenished tracer. They establish no plasma safety or measured display performance.

## A question for optical engineers

Could a finite aperture separate these diffraction orders while preserving the sheet profile and useful brightness? I welcome counterexamples, corrections and independent replication.

To reproduce the results, extract the ZIP and follow its README. Start with counts.py, then run steering.py and orders.py with the supplied target data. The interactive comparison is in index.html.

ChatGPT assisted with analysis, programming and writing. This study awaits peer review and physical validation.
