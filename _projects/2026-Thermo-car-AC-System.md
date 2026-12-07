---
layout: project
title: Automobile Air-Conditioning System
description: Redesign of existing AC system
technologies:
featured: false   # change to true to always show this project on your home page
image: #TODO: GET NEW IMAGE #◦
imagealt: DESCRIBE NEW IMATE
---



## R-1234yf refrigerant cycle pressure calculations

State 1 & 2: Saturated gas at 5 degrees Celcius (Celcius) 
$P1 = P4 = Psat(5◦C) = 3.73 bar absolute (bar)$
State 2 & 3: Saturated liquid at 50 Celcius
$P1 = P4 = Psat(5◦C) = 13.02 bar$

## Thermodynamic states (All values at table accuracy or approximated to 2 decimal places, cells blank where unnecessary for calculations)

|State|Pressure (bar)|Temperature(degrees Celcius)|Enthalpy (~0.01 kJ/kg)|Entropy (kJ/kgK)|Specific volume(m^3/kg)|Quality (to 5 sig. figs)|Phase|
|---|---|---|---|---|---|---|
|1|3.73|5|366.52|1.5989|0.0482|-|Gas, sat.|
|2s|13.02|49.98|388.59|1.5989|-|-|Mix, sat.|
|2|13.02|53.12|395.94|-|-|-|Gas, superheated|
|3|13.02|50|269.85|-|-|-|Liquid, sat.|
|4|3.73|5|269.85|-|-|0.39585|Mix, sat.|

State 1:
Temperature: Given  
Pressure: from table directly  
Enthalpy: from table directly  
Specific volume: from table directly  
Entropy: from table directly  
State: Given  
State 3:  
Temperature: Given  
Pressure: from table directly  
Enthalpy: from table directly  
State: Given  
State 2s:  
Entropy: Assuming isentropic compression: same as s1  
Pressure: given isobaric condensation: same as p3  
h<sub>2s</sub>:  
First, found values of gaseous and liquid entropy (s<sub>g</sub> and s<sub>f</sub> respectively) by interpolation on mixture table 
$s_f = s_f(13 bar)*(13.02 bar-13 bar)/(13.2 bar-13 bar)+s_f(13.2 bar)*(1-(13.02 bar-13 bar)/(13.2 bar-13 bar)) = (1.2309 kJ/kgK)(0.9)+(1.2338 kJ/kgK)(0.1) = 1.23119 kJ/kgK$
All values thus far were found on the liquid-vapor mixture table for R-1234yf.  
At this point, values are calculated from  