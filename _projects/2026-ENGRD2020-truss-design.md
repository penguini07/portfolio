---
layout: project
title: Analysis of Functions
description: Class project with Graphs
technologies:
  - MATLAB
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

As part of a class project for ENGRD 2020 - Statics and Mechanics of Solids, I designed a hypothetical lightweight pedestrian bridge to span a narrow gorge. My goals with this design were to support pedestrians safely, maintaining a factor of safety >2, while minimizing the amount of material used in its construction through truss geometry and material selection.

I began by researching similar truss bridges to try to determine what typical materials and truss designs for a pedestrian bridge, and I arrived at a design featuring four square trusses with diagonal supports at 45°. I decided I wanted the areas in different colors depicted below to be different materials for consistency.

![Photo of initial sketch]({{ "/assets/images/truss 1.jpg" | relative_url }}){: .inline-image-l}

I chose to use aluminum 6061-t6 as the material for the trusses because I noticed some real world bridges used aluminum when designing with weight was a concern. Below I sketched the cross-sections of my materials in my initial iteration.

![Photo of cross section measurements]({{ "/assets/images/cross section 1.jpg" | relative_url }}){: .inline-image-l}

Then, I calculated forces in each member of the truss using the method of joints, and used those numbers to find the relevant stresses. I created a google sheet to use as a calculator, which also allowed me to determine the factor of safety for each load (I only did it for half of the truss due to symmetry)

![Photo of calcs 1]({{ "/assets/images/truss calcs 1.jpg" | relative_url }}){: .inline-image-l}
![Photo of calcs 2]({{ "/assets/images/truss calcs 2.jpg" | relative_url }}){: .inline-image-l}
![Photo of sheet]({{ "/assets/images/truss sheet old.jpg" | relative_url }}){: .inline-image-l}

Based on this data, I realized I could keep a factor of safety > 2 with a lot less material; depicted below are the new cross sections and the updated factors of safety, which were a lot closer to the design specification. I also calculated the total mass of materials required.

![Photo of calcs 1]({{ "/assets/images/truss cross section 2.jpg" | relative_url }}){: .inline-image-l}
![Photo of new work]({{ "/assets/images/truss sheet.jpg" | relative_url }}){: .inline-image-l}
