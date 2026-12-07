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

|State|Pressure (bar)|Temperature (degrees Celcius)|Enthalpy (kJ/kg)|Entropy (kJ/kgK)|Specific volume (m^3/kg)|Quality|Phase|
|---|---|---|---|---|---|---|
|1|3.73|5|366.52|1.5989|0.0482|-|Gas, sat.|
|2s|13.02|49.98|388.59|1.5989|-|0.972197|Mix, sat.|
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
Finding h<sub>2s</sub>:  
First, found values of gaseous and liquid entropy (s<sub>g</sub> and s<sub>f</sub> respectively) by interpolation on mixture table  

$`s_f = s_f(13 bar)*(13.02 bar-13 bar)/(13.2 bar-13 bar)+s_f(13.2 bar)*(1-(13.02 bar-13 bar)/(13.2 bar-13 bar)) = (1.2309 kJ/kgK)(0.9)+(1.2338 kJ/kgK)(0.1) = 1.23119 kJ/kgK`$ 
$`s_g = s_g(13 bar)*(0.9)/(13.2 bar-13 bar)+s_g(13.2 bar)*(0.1) = (1.6092 kJ/kgK)(0.9)+(1.6093 kJ/kgK)(0.1) = 1.60921 kJ/kgK`$  
Similarly, found values for h and determined T<sub>2s</sub>:  
$`h_f = (269.73 kJ/kg)(0.9)+(270.7084 kJ/kg)(0.1) = 269.8327 kJ/kg`$  
$`h_g = (391.9461 kJ/kg)(0.9)+(392.2233 kJ/kg)(0.1) = 391.9738 kJ/kg`$  
$`T = (49.92◦C)*(0.9)+(50.56)*(0.1) = 49.98◦C`$  
Determined quality of mixture using entropy:  
$`x_2s = (s_2s - s_f)/(s_g - s_f) = 0.972197`$  
Used quality to determine h<sub>2s</sub>:  
$`h_2s = (h_g)*(x_2s)+(h_f)(1-x_2s) = 391.9738 kJ/kg * 0.972197 + 269.8327 kJ/kg * 0.027803 = 388.578  kJ/kg`$
