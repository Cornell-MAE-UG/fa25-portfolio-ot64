---
layout: project
title: MAE 4272 Wind Turbine Blade
description: A summary of our custom wind turbine blade.
technologies: [Google Docs]
image: /assets/images/blade-geometry.png
---

# Wind Turbine Blade Design

*MAE 4272 Fluids & Heat Transfer Laboratory | Team of three with Claire Pillar and Anna Fulbright*

## Project Overview

Our team was asked to design, 3D print, and test a small wind turbine blade that produces as much mechanical power as possible at a wind speed of 5 m/s. The blade had to fit within a 6 in radius and a 2 in depth, spin at or below 2,000 rpm, and stay under the torque (3.5 N-cm) and bending stress (35 MPa) limits of our test hardware. The challenge was balancing power against those limits: a larger blade captures more wind, but it also creates more torque and structural load.

![Final blade design in CAD]({{"/assets/images/final-blade-cad.png" | relative_url }}){: width="300px"}
*Figure 1. Final blade design (0.126 m long, tapered and twisted).*

## Design Process

We chose a NACA 4412 airfoil for its high lift at low speeds. Using a computational model, we set a tip-speed ratio of 6 and a 9° angle of attack, which is where the airfoil has its best lift-to-drag ratio, and calculated how much the blade should twist along its length (about 40° at the root to 1.5° at the tip) so that every section meets the wind at that angle. The same model estimated torque and bending stress. Our first design exceeded the torque limit, so we added taper and shortened the blade from 15 cm to 12.6 cm. We then built the final geometry in CAD and 3D printed it in Accura 25.

## Testing Summary

We tested the blade in the lab at two fan settings, about 4.7 m/s and 6 m/s. A magnetic particle brake applied increasing load while we recorded torque and rotation rate, and we used those measurements to calculate power (torque × angular speed) and build power curves. We compared our blade against a benchmark blade from the class. At 4.7 m/s, our blade peaked at 0.27 W, about 25% below the benchmark's 0.361 W. At 6 m/s, power rose to 1.08 W, which supported our hypothesis that higher wind speed produces more power. The highest torque we measured was 0.70 N-cm, about one fifth of the brake's limit, so every constraint was met. Our model overpredicted power by roughly a factor of 20, which taught us to validate models against measurements early.

![Printed blades]({{ "/assets/images/blade-photos.png" | relative_url }}){: width="400px"}
*Figure 2. Our 3D printed blade*

![Power curves]({{ "/assets/images/power-curve.png" | relative_url }}){: width="500px"}
*Figure 3. Power versus rotation rate for our design and the benchmark blade at about 4.7 m/s.*

## My Contribution

I defined the project objectives, constraints, and hypothesis, and I analyzed our test data to compare predicted and measured performance. I also wrote the results discussion and reflection, including how we would improve a second iteration. I helped test our blade during the designated testing period and wrote the preliminary experimental protocol.