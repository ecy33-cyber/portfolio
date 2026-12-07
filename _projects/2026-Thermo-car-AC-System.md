---
layout: project
title: Automobile Air-Conditioning System
description: Redesign of existing AC system
technologies:
featured: false   # change to true to always show this project on your home page
image: #TODO: GET NEW IMAGE
imagealt: DESCRIBE NEW IMATE
---



1. R-1234yf refrigerant cycle pressure calculations

        State 1: Saturated gas at 5 degrees Celcius (Celcius) 
                Pressure: 3.73 bar absolute (bar), found on saturated mixture table for R-1234yf.
        State 3: Saturated liquid at 50 Celcius
                Pressure: 13.02 bar, found on saturated mixture table.
        State 2: Superheated gas
                Pressure: 13.02 bar, known because coolant lines and condenser are approximately isobaric, so the pressure is equal at states 2 and 3.
        State 4: Saturated mixture
                Pressure: 3.73 bar, known because coolant lines and evaporator are approximately isobaric, so the pressure is equal at states 1 and 4.

2. Thermodynamic states (All values at table accuracy or approximated to 2 decimal places, cells blank where unnecessary for calculations)

|State|Pressure (bar)|Temperature(degrees Celcius)/Phase|Enthalpy (~0.01 kJ/kg)|Entropy (kJ/kgK)|Specific volume(m^3/kg)|Quality (to 5 sig. figs)|State|
|---|---|---|---|---|---|---|
|1|3.73|5|366.52|1.5989|0.0482||Gas, sat.|
|2s|13.02|49.98|388.59|1.5989|||Mix, sat.|
|2|13.02|53.12|395.94||||Gas, superheated|
|3|13.02|50|269.85||||Liquid, sat.|
|4|3.73|5|269.85|||0.39585|Mix, sat.|

        State 1:
                h1: 366.52 kJ/kg
                H1: h1*
                s1: 1.5989 kJ/kgK
                v1: 0.0482 m^3/kg
        State 3:
                h3: 269.85
        All values thus far were found on the liquid-vapor mixture table for R-1234yf.
        At this point, values are calculated from