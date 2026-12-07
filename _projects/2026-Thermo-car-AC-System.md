---
layout: project
title: Automobile Air-Conditioning System
description: Redesign of existing AC system
technologies:
featured: false   # change to true to always show this project on your home page
image: assets/images/Cover photo.png
imagealt: A T-s diagram of a vapor-compression heat pump, and a model of the system.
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

## Performance Quantity calculations
![]({{ "assets/images/Thermo final project part C1.png" | relative_url }}){: banner width=100%}  
![]({{ "assets/images/Thermo final project part C2.png" | relative_url }}){: banner width=100%}  

|Quantity|R-134a|R-1234yf|
|---|---|---|
|Evaporator pressure (bar absolute)|3.626|3.73|
|Condenser pressure|13.189|13.02|
|refrigeration effect (kJ/kg)|129.2|96.67|
|mass flow rate (kg/s)|0.05031|0.06723|
|compressor discharge enthalpy (kJ/kg)|286.22|395.931|
|compressor power (kW)|1.79|1.98|
|Coefficient of Performance|3.63|3.29|
|condenser heat rejection (kW)|8.29|8.48|
|compressor inlet volume flow (m^3/h)|10.19|11.67|
|compressor pressure ratio|3.64|3.49|

## Changes to adapt system

![]({{ "assets/images/Thermo final project part D.png" | relative_url }}){: banner width=100%}  

Many things need to change to adapt this system to run on R-1234yf. The lower refrigeration effect means the system requires 33.65% more mass per second, and a 14.48% larger compressor displacement volume, as the coolant's volumetric flow rate increases by that amount as well, assuming volumetric efficiency and compressor speed stay constant. Meanwhile, the compressor power must increase by 0.19 kW, from 1.79 kW to 1.98 kW and our Coefficient of Performance decreases from 3.63 to 3.29. The heat rejected by the condenser increases, from 8.29 kW to 8.48 kW, and both the condenser and the evaporator pressures change: the condenser pressure decreases by 0.169 bar, while the evaporator pressure increases by 1.04 bar. Based on my calculations, the compressor and the expansion valve may need to be changed to accomodate this new coolant. The compressor needs increased power and volume to pump this coolant effectively, and the expansion valve must actually release a higher pressure gas than it does currently to maintain the heat pump cycle. Overall, changing to this new coolant seems to require a good deal of work for a less effective active fluid.
