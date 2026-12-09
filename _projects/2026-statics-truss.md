---
layout: project
title: Bridge Truss Design
description: Bridge Design Proposal
technologies:
featured: false   # change to true to always show this project on your home page
image: #TODO: GET/MAKE A RELATED IMAGE
imagealt: #TODO: DESCRIBE IMAGE ABOVE
---

For Statics and Mechanics of Solids (ENGRD 2020), we were asked to propose a bridge design for a footpath. This design had several requirements the most important being:  
1. Support a load of 30 kN distributed evenly  
2. Be supported by 2 trusses, no more than 3 meters tall
3. Have a maximum deflection of no more than 25 millimeters

My plan was as follows:
1. Use Unit-load method to determine maximum displacement of a single joint which is likely to have greatest displacement relative to constraint in terms of cross section and elasticity.
2. Use stress equation to determine stress for a given material, in terms of cross section and density
My first thought was to design a simple single truss in the center of the bridge. However, after researching bridge design and discussing with peers, I decided that this solution was inadequate and unnecessarily difficult to determine a reasonable design for. The reason for this was the varying lengths, weights, areas, and possibly materials of the members. A more simple solution was simply to hold all members of identical shape. As such, I determined my members to be of equal lengths, cross-sectional areas, and materials, to make calculations more simple. Duplicating the truss on both sides divides the load, so each truss need only support 15 kN of load.  
![Fig 1.]({{ "assets/images/Truss diagram.png" | relative_url }}){: banner width=100%}  
After determining Fig 1. to be the most reasonable design, I began using the unit-load method to determine the vertical displacement of joint C which I reasoned would have the most displacement, as it was the furthest from either reaction force horizontally. I began by calculating the unit loads in members with a joint to the left of C, because the truss design and loading are symmetrical about joint C, so the members to the right of C would behave identically to the ones on the left.  
![Fig 2.]({{ "assets/images/truss Unit load diagram.png" | relative_url }}){: banner width=100%}  

Calculations:  
![]({{ "assets/images/Calculations for unit load.png" | relative_url }}){: banner width=100%}  

![Updated Unit-load diagram]({{ "assets/images/Calculations for unit load.png" | relative_url }}){: banner width=100%}  

Next, I calculated the loads in all members due to the distributed 30 kN load on the ground level and the weight of the beams themselves. This was the most difficult part of the process, and likely where mistakes were introduced, which I address later.  
Load calculations:  
![]({{ "assets/images/load calculations 1.png" | relative_url }}){: banner width=100%}
![]({{ "assets/images/Load calcuations 2.png" | relative_url }}){: banner width=100%}  
The next step after calculating the actual load was to calculate the deflection of point C. To do this, I submitted these values to a table in Desmos. As the equation for displacement is the sum of the tensions under the unit load multiplied by the actual loads on the members, divided by the modulus of elasticity and the cross-sectional area, I calculated the load due to pedestrian traffic on the bridge (P1) multiplied it by the unit loads (u1). Because the component of the load dependent on weight would change with the area and material (and therefore elasticity) I chose to separately sum and multiply these values (w1) by u1. Because all the unit values and actual loads could be represented by fractions and square roots, I suspected that, though Desmos only calculates these values with decimals, these values would be numbers easily represented by numbers and square roots. To do this, I used Microsoft Copilot to sum over the columns P1u1 of this table, as well as w1u1 to get a simpler answer. 
These are the prompts I used and answers I received:  
![Table provided to the AI]({{ "assets/images/Table for displacements.png" | relative_url }}){: banner width=100%}
![Table provided to the AI]({{ "assets/images/AI 1.png" | relative_url }}){: banner width=100%}
![Table provided to the AI]({{ "assets/images/AI 2.png" | relative_url }}){: banner width=100%}
![Table provided to the AI]({{ "assets/images/AI 3.png" | relative_url }}){: banner width=100%}
![Table provided to the AI]({{ "assets/images/AI 4.png" | relative_url }}){: banner width=100%}  

After recieving these responses, I have verified that they are correct to at least 0.5 by checking with Desmos as well:  
![Desmos's sums for each of the columns]({{ "assets/images/Load calcuations 2.png" | relative_url }}){: banner width=100%}  
Given the magnitude of later apparent mistakes, I do not believe that this difference was significant. As such, I used them for my displacement equation. For my stress equation, I chose to use member GH for my calculation, as it passed directly over the load point and clearly scaled most dramatically with increased weight. This may have been an error to assume so, as at lower weights, it might be that the load from pedestrians is more significant, and therefore, some less heavy materials may actually fail under less load than expected, but I did not consider this at the time.  
![Last Calculations]({{ "assets/images/Truss 4.png" | relative_url }}){: banner width=100%}  
These final equations calculating for cross-sectional area (A) are the ones I used to try to find appropriate materials. However, I ran into a problem instantly, which was that when I tested values of materials from appendix C into these equations, I calculated both negative areas and areas on the order of 10^-8. After reasoning that the area might have been negative because compression is written as negative tension, I spent some time trying to check my equations with Copilot, to determine if I had made any mistake, and iterated on the prompts a few times to verify several steps. I did not change my equations based on these checks. One suggestion, however, ended up being relevant, that I was not properly accounting for units. The prompts and responses ended up being extremely long and difficult to directly cite here. Suffice it to say that the ONLY change in my final equations was to properly account for the input units. The final version of these equations still do not seem correct to me, I believe that they are still an order of magnitude off at least. For example, when using the details for Douglas Fir found in the textbook, these are the equations and outputs, when used with A = area required to meet the displacement requirement, a_c the area for the members to meet the compressive allowable stress, and a_t as the area for the members to meet the tensile allowable stress. As is, it appears that Douglas fir works as a reasonable material, with only an area of 103 mm^2 necessary for the beam design. As I did not account for bending, I believe an S shape beam would be best, as it has a high depth to area ratio, and would be more resistant to bending. Unfortunately, due to whatever mistake in my equations, there is no beam of similar area, so the smallest possible beam would theoretically serve.  
![Final equations for area in Desmos with Douglas Fir values]({{ "assets/images/final equations.png" | relative_url }}){: banner width=100%}  
In conclusion: I am disappointed in my inability to solve this problem.