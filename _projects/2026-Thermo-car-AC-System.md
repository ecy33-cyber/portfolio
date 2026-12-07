---
layout: project
title: Automobile Air-Conditioning System
description: Redesign of existing AC system
technologies:
featured: false   # change to true to always show this project on your home page
image: #TODO: GET NEW IMAGE #◦
imagealt: DESCRIBE NEW IMATE
---



1. R-1234yf refrigerant cycle pressure calculations

        State 1: Saturated gas at 5 degrees Celcius (Celcius) 
                $P1 = P4 = Psat(5◦C) = 3.73 bar absolute (bar)$
        State 3: Saturated liquid at 50 Celcius
                Pressure: 13.02 bar, found on saturated mixture table.
        State 2: Superheated gas
                Pressure: 13.02 bar, known because coolant lines and condenser are approximately isobaric, so the pressure is equal at states 2 and 3.
        State 4: Saturated mixture
                Pressure: 3.73 bar, known because coolant lines and evaporator are approximately isobaric, so the pressure is equal at states 1 and 4.

2. Thermodynamic states (All values at table accuracy or approximated to 2 decimal places, cells blank where unnecessary for calculations)

|State|Pressure (bar)|Temperature(degrees Celcius)|Enthalpy (~0.01 kJ/kg)|Entropy (kJ/kgK)|Specific volume(m^3/kg)|Quality (to 5 sig. figs)|Phase|
|---|---|---|---|---|---|---|
|1|3.73|5|366.52|1.5989|0.0482||Gas, sat.|
|2s|13.02|49.98|388.59|1.5989|||Mix, sat.|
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
        All values thus far were found on the liquid-vapor mixture table for R-1234yf.
        At this point, values are calculated from