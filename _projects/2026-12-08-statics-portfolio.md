---
layout: project
title: Pedestrian Bridge Truss Design & Structural Analysis
description: Full statics and mechanics of materials design of a 12-meter Aluminum 6061-T6 Pratt pedestrian truss bridge.
technologies:
  - Statics & Truss Analysis
  - Mechanics of Materials
  - Excel / Google Sheets
featured: true
image: /assets/images/Screenshot.png
imagealt: Overview and structural elevation of the 12-meter pedestrian truss bridge design
---

![Full overview of the 12-meter pedestrian truss bridge design]({{ '/assets/images/Screenshot.png' | relative_url }})

## Bridge Criteria & Design Constraints
To begin the design process, I established the required geometric, loading, and safety constraints for the pedestrian bridge, including the 12 m span, 2.0 m width, height bounds, total vertical pedestrian load, minimum factor of safety of 2.0, and maximum allowable midspan deflection of 25 mm.

![Bridge design criteria and specifications]({{ '/assets/images/criteria-final.png' | relative_url }})

## Initial Load Analysis (Without Self-Weight)
Before selecting final member dimensions, I performed an initial static equilibrium and method-of-joints analysis to determine the internal axial forces across all truss joints and members under the applied pedestrian load without self-weight.

![Initial load analysis calculations part 1]({{ '/assets/images/Load-analysis-1.png' | relative_url }})

![Initial load analysis calculations part 2]({{ '/assets/images/Load-analysis-2.png' | relative_url }})

## Material Selection & Cross-Section Sizing
To minimize structural mass while maintaining high yield strength and stiffness, I selected **Aluminum 6061-T6** hollow circular tubing and tested candidate outer diameters and wall thicknesses to satisfy stress and slenderness requirements.

![Aluminum 6061-T6 material properties and cross-section dimensions]({{ '/assets/images/Cross-section.png' | relative_url }})

## Self-Weight Verification
Once the member cross-sections were sized, I calculated the distributed self-weight of the structural beams and deck assembly to verify how dead load increases the nodal forces on the truss.

![Self-weight calculations for the truss members]({{ '/assets/images/self-weight.png' | relative_url }})

## Global Free-Body Diagram (FBD)
Incorporating both the pedestrian live load and the verified structural self-weight, I constructed the global free-body diagram of the bridge to solve for the pin and roller support reactions.

![Global free-body diagram showing applied loads and support reactions]({{ '/assets/images/FBD.png' | relative_url }})

## Final Force Analysis (Method of Joints)
Using the updated nodal loads and support reactions, I carried out the final method-of-joints force analysis to find the exact tension and compression forces in every member of the bridge.

![Final member force calculations using method of joints]({{ '/assets/images/Forces.png' | relative_url }})

## Verification via Method of Sections
To independently verify the accuracy of the method-of-joints results, I cut a section through the truss and solved for key member forces using the method of sections, relying on structural symmetry to confirm the mirrored forces across the opposite half of the bridge.

![Method of sections verification calculations]({{ '/assets/images/method-sections.png' | relative_url }})

## Stress, Buckling & Truss Deflection Checks
Every tension member was checked against axial yielding, while every compression member was evaluated for Euler and Johnson column buckling. I also applied the virtual work (unit-load) method to verify that total midspan vertical deflection remained well below the 25 mm limit.

![Axial stress, buckling, and virtual work deflection calculations]({{ '/assets/images/buckling.png' | relative_url }})

## Member Summary, Deflection & Structural Weight Totals
To evaluate the entire bridge system at once, I compiled a comprehensive member-by-member table tracking internal forces, axial stresses, virtual unit loads, and individual factors of safety, summing the contributions to obtain total midspan deflection and total structural weight.

![Member forces, stress, factor of safety, and deflection summary chart]({{ '/assets/images/comparison.png' | relative_url }})

![Total structural weight and system summary table]({{ '/assets/images/weight.png' | relative_url }})

## Design Iterations Comparison
My initial design iteration used structural steel, which easily met strength and deflection limits but resulted in an excessively heavy structure. Switching to Aluminum 6061-T6 and refining the hollow circular tube cross-sections significantly reduced the total mass while keeping every member safely above the required factor of safety.

![Comparison of design iterations from steel to Aluminum 6061-T6]({{ '/assets/images/final.png' | relative_url }})

## Final Bridge Design
The final optimized structure is a 6-panel Pratt truss fabricated from Aluminum 6061-T6 hollow circular tubes that satisfies all geometric, strength, buckling, deflection, and weight criteria.

![Final engineered pedestrian bridge truss design]({{ '/assets/images/final-design.png' | relative_url }})

## Engineering Recommendations
<!-- WRITE YOUR ENGINEERING RECOMMENDATIONS PARAGRAPH BELOW THIS LINE -->
[Replace this bracketed text with your engineering recommendations, trade-offs, and AI disclosure if required.]
