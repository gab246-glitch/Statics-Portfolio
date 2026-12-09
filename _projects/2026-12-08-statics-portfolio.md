---
layout: project
title: Pedestrian Bridge Truss Design & Structural Analysis
description: Full statics and mechanics of materials design of a 12-meter 6061-T6 Aluminum Alloy pedestrian truss bridge.
technologies:
  - Statics & Truss Analysis
  - Mechanics of Materials
  - Excel / Google Sheets
featured: true
image: /assets/images/Screenshot.png
imagealt: Overview and structural elevation of the 12-meter pedestrian truss bridge design
---


## Bridge Criteria & Design Constraints
To begin the design process, I must take in all necessary design requirements, including geometric limitations, loading factors, minimum factor of safety, allowable deflection amount, conditions, and allowable structural configurations. 

![Bridge design criteria and specifications]({{ '/assets/images/criteria-final.png' | relative_url }})

## Initial Load Analysis (Without Self-Weight)
Before selecting the final dimensions, I analyzed static equilibrium to determine the forces throughout the bridge structure before applying self weight.  

![Initial load analysis calculations part 1]({{ '/assets/images/Load-analysis-1.png' | relative_url }})

![Initial load analysis calculations part 2]({{ '/assets/images/Load-analysis-2.png' | relative_url }})

## Material Selection & Cross-Section Sizing
To minimize overall mass while maintaining the factor of safety, I selected **6061-T6 Aluminum Alloy** with hollow circular cross sections and tested various diameters and wall thickness to satisfy all criteria.

![Aluminum 6061-T6 material properties and cross-section dimensions]({{ '/assets/images/Cross-section.png' | relative_url }})

## Self-Weight Verification
With my finalized dimensions, I calculated the distributed self weight within each beam and updated the loads. 

![Self-weight calculations for the truss members]({{ '/assets/images/self-weight.png' | relative_url }})

## Global Free-Body Diagram (FBD)
Including the live loads and the structural self-weight, I constructed the final global free-body diagram of the bridge to solve for the pin and roller support reactions.

![Global free-body diagram showing applied loads and support reactions]({{ '/assets/images/FBD.png' | relative_url }})

## Final Force Analysis (Method of Joints)
With the completed loads and support reactions, I carried out the final method of joints force analysis to find the exact tension and compression forces within each member of the bridge. 

![Final member force calculations using method of joints]({{ '/assets/images/Forces.png' | relative_url }})

## Verification via Method of Sections
To double check the method of joints process, I cut a section through the bridge and then took the moment about joint E to solve for key force members and confirm the previous results were correct. Then, I relied on symmetry to determine the mirrored forces on the other side of the bridge. 

![Method of sections verification calculations]({{ '/assets/images/method-sections.png' | relative_url }})

## Stress, Buckling & Truss Deflection Checks
I checked the governing tension and compression members against axial yielding, and assessed that the critical compression member was evaluated for Euler column buckling to show that the minimum factor of safety of 2.0 was enforced across the entire structure. 

![Axial stress, buckling, and virtual work deflection calculations]({{ '/assets/images/buckling.png' | relative_url }})

## Member Summary, Deflection & Structural Weight Totals
To evaluate the entire bridge structure as a whole, I put all of my calculations of internal forces, axial stresses, virtual unit loads, and individual factors of safety into one table to help with summing the contributions to obtain the total midspan deflection and then calculate the total structural weight. Then, applying the virtual work method ensured that the maximum midspan vertical deflection remained below the 25mm limit. 

![Member forces, stress, factor of safety, and deflection summary chart]({{ '/assets/images/comparison.png' | relative_url }})

![Total structural weight and system summary table]({{ '/assets/images/weight.png' | relative_url }})

## Design Iterations Comparison
My initial design iteration used structural steel, which ended up passing all criteria, but added an excess of unnecessary weight. Switching to a lighter material like 6061-T6 Aluminum Alloy offered much less weight but still passed the needed factor of safety after refining the hollow circular tube cross-sections. 

![Comparison of design iterations from steel to Aluminum 6061-T6]({{ '/assets/images/final.png' | relative_url }})

## Final Bridge Design
The final optimized structure is a 15 member Warren Truss made out of 6061-T6 Aluminum Alloy with a hollow circular cross-section to satisfy all criteria.

![Final engineered pedestrian bridge truss design]({{ '/assets/images/final-design.png' | relative_url }})

## Engineering Recommendations
<!-- WRITE YOUR ENGINEERING RECOMMENDATIONS PARAGRAPH BELOW THIS LINE -->
1. Add non-slip decking and handrails:
   The bridge is made for pedestrian use and its current aluminum material offers little grip during Ithaca’s hectic weather patterns. 
2. Leave spare room at the roller support for thermal expansion/compression:
   Aluminum commonly expands at higher temperatures and compresses at lower temperatures, so offering a smooth plate for movement at the roller support would allow the bridge to expand and contract without adding additional stress.
3. Additional lateral stability:
   While I checked the vertical loads of the bridge, I also needed to account for horizontal loads such as wind. Additional wind bracing between the trusses would provide extra support to prevent the bridge from twisting or swaying sideways. 

