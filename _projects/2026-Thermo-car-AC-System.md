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

2. Thermodynamic states
|State|Pressure (bar)|Temperature(degrees Celcius)/Phase|Enthalpy (kJ)|Entropy (kJ/K) (if necessary)|Specific volume(m^3/kg) (if necessary)|
|---|---|---|---|---|---|
|1|3.73|Saturated gas|
|2|
|3|
|4|
        State 1:
                h1: 366.52 kJ/kg
                s1: 1.5989 kJ/kgK
                v1: 0.0482 m^3/kg
        State 3:
                h3: 269.85
        All values thus far were found on the liquid-vapor mixture table for R-1234yf.
        At this point, values are calculated from