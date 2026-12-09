---
layout: project
title: ENGRD 2020 Truss Problem
description: Statics bridge design problem
featured: true   # change to true to always show this project on your home page
image: /assets/images/truss-1.png
imagealt: sketch of a truss bridge
---

As part of a class project for ENGRD 2020 - Statics and Mechanics of Solids, I designed a hypothetical lightweight pedestrian bridge to span a narrow gorge. My goals with this design were to support pedestrians safely, maintaining a factor of safety >2, while minimizing the amount of material used in its construction through truss geometry and material selection.

I began by researching similar truss bridges to try to determine what typical materials and truss designs for a pedestrian bridge, and I arrived at a design featuring four square trusses with diagonal supports at 45°. I decided I wanted the areas in different colors depicted below to be different materials for consistency.

![Photo of initial sketch](/portfolio/assets/images/truss-1.png)

I chose to use aluminum 6061-t6 as the material for the trusses because I noticed some real world bridges used aluminum when designing with weight was a concern. Below I sketched the cross-sections of my materials in my initial iteration.

![Photo of cross section measurements](/portfolio/assets/images/truss-cross-section-1.png)

Then, I calculated forces in each member of the truss using the method of joints, and used those numbers to find the relevant stresses. I created a google sheet to use as a calculator, which also allowed me to determine the factor of safety for each load (I only did it for half of the truss due to symmetry)

![Photo of calcs 1](/portfolio/assets/images/truss-calcs-1.png)

![Photo of calcs 2](/portfolio/assets/images/truss-calcs-2.png)

![Photo of sheet](/portfolio/assets/images/truss-sheet-old.png)

Based on this data, I realized I could keep a factor of safety > 2 with a lot less material; depicted below are the new cross sections and the updated factors of safety, which were a lot closer to the design specification. I also calculated the total mass of materials required.

![Photo of x section](/portfolio/assets/images/truss-cross-section-2.png)

![Photo of new work](/portfolio/assets/images/truss-sheet.png)

![Photo of new s](/portfolio/assets/images/truss-bridge-sketch.png)
