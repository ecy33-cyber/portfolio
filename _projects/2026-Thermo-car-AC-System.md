---
layout: project
title: Automobile Air-Conditioning System
description: Redesign of existing AC system
technologies:
featured: false   # change to true to always show this project on your home page
image: #TODO: GET NEW IMAGE #◦C
imagealt: DESCRIBE NEW IMATE
---



## R-1234yf refrigerant cycle pressure calculations (Part A)
![Pressure calculations]({{ "/assets/images/Thermo final project part A.png" | relative_url }}){: banner width=100%}


## Thermodynamic states calculation
![]({{ "assets/images/Thermo final project Part B1.png" | relative_url }}){: banner width=100%}  
![]({{ "assets/images/Thermo final project part B2.png" | relative_url }}){: banner width=100%}  
![]({{ "assets/images/Thermo final project part B3.png" | relative_url }}){: banner width=100%}

### Table of thermodynamic states


|State|Pressure (bar)|Temperature (degrees Celcius)|Enthalpy (kJ/kg)|Entropy (kJ/kgK)|Specific volume (m^3/kg)|Quality|Phase|
|---|---|---|---|---|---|---|
|1|3.73|5|366.52|1.5989|0.0482|-|Gas, sat.|
|2s|13.02|49.98|388.59|1.5989|-|0.972197|Mix, sat.|
|2|13.02|53.12|395.94|-|-|-|Gas, superheated|
|3|13.02|50|269.85|-|-|-|Liquid, sat.|
|4|3.73|5|269.85|-|-|0.39585|Mix, sat.|

Important note on State 2:\
After calculating the enthalpy to determine T<sub>2</sub>, I looked at the superheated gas tables, and realized that, based on the enthalpy, T<sub>2</sub> would fall between 50◦C and 55◦C. At P<sub>2</sub>, however, it was impossible to linearly interpolate between 13 bar and 14 bar, due to the fact that T<sub>sat</sub> at 14 bar is 53.06◦C, and did not record enthalpy values at 50◦C. As such, because P<sub>2</sub> = 13.02, I thought it reasonable to approximate P<sub>2</sub> to 13 bar for this calculation, likely lowering the predicted temperature slightly.
