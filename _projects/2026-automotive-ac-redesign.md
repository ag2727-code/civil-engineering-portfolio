---
layout: project
title: Automotive Air-Conditioning System Redesign
description: Exploring how changing refrigerants affects the performance of a car's air-conditioning system.
technologies:
  - Thermodynamics
  - Microsoft Excel
  - Engineering Problem-Solving
  - Refrigeration Systems
featured: true   # change to true to always show this project on your home page
image: /assets/images/refrigeration-cycle.jpg
imagealt: Automotive Refrigeration Cycle Illustration
---

**Angela Grijalva || Cornell University**
**ENGRD 2210 - Thermodynamics | Fall 2026**

---
## 01. Project Overview

For this project, I was given the task of redesigning an automobile air-conditioning system by replacing its original refrigerant, R-134a, with R-1234yf. The challenge is to make this change while maintaining the same cooling capacity and operating temperatures.

The main goal is to understand how changing one part of an engineering system can affect the performance of the entire system. Although both refrigerants are expected to provide the same amount of cooling, they have different thermodynamic properties that may affect how much energy the system requires and how its components operate.

Throughout this project, I will use property tables, thermodynamic equations, and engineering calculations to compare the two refrigerants and determine what adjustments may be necessary for the redesigned system.

## 02. Design Requirements

Before beginning my calculations, I needed to establish the conditions that both systems must operate under. Keeping these conditions the same allows me to make a fair comparison and better understand which changes are caused specifically by the refrigerant.

| Parameter | Specified Value |
|---|---|
| Evaporator cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor isentropic efficiency | 75% |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Expansion valve process | Isenthalpic |

### System Assumptions

To simplify the analysis, the following assumptions were provided:

- The system operates under steady-state conditions.
- Pressure losses throughout the system are negligible.
- Saturated vapor enters the compressor.
- Saturated liquid leaves the condenser.
- Enthalpy remains constant across the expansion valve.
- Changes in kinetic and potential energy are negligible.

## 03. Understanding the System

Before analyzing the two refrigerants, it is important to understand how an automobile air-conditioning system actually works.

The system operates through a vapor-compression refrigeration cycle, which continuously circulates refrigerant through four main components.

- **Compressor:** Increases the pressure and temperature of the refrigerant. It requires energy to operate, making it an important component when evaluating the overall efficiency of the system.
- **Condenser:** Allows the refrigerant to release heat to the surrounding environment. As heat is removed, the refrigerant changes from a vapor into a liquid.
- **Expansion valve:** Reduces the pressure of the refrigerant before it enters the evaporator. During this process, the enthalpy of the refrigerant remains constant.
- **Evaporator:** Absorbs heat from inside the vehicle, which provides the cooling effect that passengers experience.

### Refrigeration Cycle Diagram

![Automotive Refrigeration Cycle]({{ "/assets/images/refrigeration-cycle.jpg" | relative_url }})

*Figure 1. My illustration of the automotive vapor-compression refrigeration cycle.*

I created this diagram to help visualize how the refrigerant moves through the four main components of the air-conditioning system. I used red to represent the high-pressure side and blue to represent the low-pressure side, making it easier to distinguish between the two. The numbered states will serve as reference points throughout my calculations as I analyze the properties of R-1234yf and compare its performance with R-134a.

## 04. Original System: R-134a

The original air-conditioning system uses R-134a as its refrigerant. My professor provided the operating conditions and calculated performance values for this system, which I will use as a starting point for my analysis.

Having an established baseline makes it easier to identify how the system changes when R-1234yf is introduced.

| Performance Parameter | R-134a |
|---|---:|
| Evaporator pressure (bar abs.) | 3.626 |
| Condenser pressure (bar abs.) | 13.189 |
| Refrigeration effect (kJ/kg) | 129.20 |
| Refrigerant mass flow rate (kg/s) | 0.05031 |
| Compressor discharge enthalpy (kJ/kg) | 286.22 |
| Compressor power (kW) | 1.79 |
| Cooling COP | 3.63 |
| Condenser heat rejection (kW) | 8.29 |
| Compressor inlet volume flow (m³/h) | 10.19 |
| Compressor pressure ratio | 3.64 |

## 05. Determining the New Operating Pressures

### Part A: Pressure Analysis

The first step in redesigning the system is determining the operating pressures of R-1234yf. Even though the evaporator and condenser temperatures remain the same, the pressures may change because each refrigerant has its own relationship between temperature and saturation pressure. Using the provided R-1234yf property tables, I will determine the evaporator pressure 5 degrees Celsius. These values will then be used to calculate the compressor pressure ratio and compare it with the original system.

![Part A Handwritten Calculations]({{ "/assets/images/part-a-calculations.jpg" | relative_url }})

*Figure 2. My handwritten calculations for determining and comparing the operating pressures of R-134a and R-1234yf.*

### Evaporator Pressure

Using the R-1234yf saturated-temperature table, I located the saturation pressure corresponding to 5°C. States 1 and 4 have the same pressure because they are both located on the low-pressure side of the refrigeration cycle.

### Condenser Pressure

I followed the same process for the condenser by locating the saturation pressure corresponding to 50°C. States 2 and 3 are located on the high-pressure side of the cycle. Both temperatures were directly listed in the provided property table, so interpolation was not necessary.

### Compressor Pressure Ratio

To determine how much the compressor increases the pressure of the refrigerant, I used the following equation and substituted the values.

### Observations

From this comparison, I found that R-1234yf operates at a slightly higher evaporator pressure and a slightly lower condenser pressure than R-134a. This results in a lower compressor pressure ratio. Although the differences in pressure are relatively small, they show that changing the refrigerant can affect the operating conditions of the system, even when the temperatures remain unchanged. Further calculations are needed to determine how these changes affect compressor power and overall cooling efficiency.

## 06. Thermodynamic State Analysis

### Part B: Refrigerant Properties

After determining the operating pressures, the next step was to find the thermodynamic properties of R-1234yf at each stage of the refrigeration cycle. Understanding how the refrigerant changes as it moves through the system is important for determining how much energy the compressor requires and how efficiently the system provides cooling. Using the provided property tables, I determined the enthalpy, entropy, specific volume, and vapor quality where needed.

![Part B Handwritten Calculations]({{ "/assets/images/part-b-calculations.jpg" | relative_url }})
*Figure 3. My handwritten calculations for determining the thermodynamic properties at each state of the refrigeration cycle.*

### State 1: Compressor Inlet

Since the refrigerant enters the compressor as saturated vapor at 5°C, I used the saturated-temperature property table to find its enthalpy, entropy, and specific volume. These properties serve as the starting point for analyzing the compression process and determining the system's performance.

### State 2s: Ideal Compressor Outlet

To understand how the compressor would operate under ideal conditions, I assumed that entropy remained constant throughout compression. I compared the inlet entropy with the saturation properties at the condenser pressure to identify the refrigerant's phase and determine its ideal discharge enthalpy.

### State 2: Actual Compressor Outlet

Since the compressor is not perfectly efficient, I accounted for its 75% isentropic efficiency to determine the actual discharge enthalpy. I then compared the result with the saturated vapor enthalpy to identify the phase of the refrigerant leaving the compressor.

### State 3: Condenser Outlet

At this stage, the refrigerant has released heat through the condenser and become a saturated liquid. Using the property table at 50°C, I determined its enthalpy, which was also needed to analyze the refrigerant as it passes through the expansion valve.

### State 4: Expansion Valve Outlet

As the refrigerant passes through the expansion valve, its pressure decreases while its enthalpy remains constant. I used this relationship to determine the vapor quality and find how much of the refrigerant exists as liquid and vapor before entering the evaporator.

### Thermodynamic State Summary

| State | Pressure (bar abs.) | Temperature / Phase | Enthalpy (kJ/kg) |
|---|---:|---|---:|
| 1 | 3.73075 | 5°C, Saturated vapor | 366.52 |
| 2s | 13.023 | 50°C, Liquid-vapor mixture | 388.59 |
| 2 | 13.023 | Superheated vapor | 395.94 |
| 3 | 13.023 | 50°C, Saturated liquid | 269.85 |
| 4 | 3.73075 | 5°C, Liquid-vapor mixture | 269.85 |

### Additional Thermodynamic Properties

| Property | Value |
|---|---:|
| Compressor inlet entropy | 1.5987 kJ/(kg·K) |
| Isentropic outlet entropy | 1.5987 kJ/(kg·K) |
| Compressor inlet specific volume | 0.048235 m³/kg |
| Expansion valve outlet quality | 0.39585 |
| Isentropic outlet quality | 0.97222 |

### Observations

One interesting finding from this analysis was the difference between ideal and actual compression. The ideal compressor outlet resulted in a liquid-vapor mixture, while accounting for the compressor's 75% efficiency resulted in superheated vapor. This helped me understand the importance of considering real operating conditions when analyzing a refrigeration system. With these properties established, I can now evaluate the energy requirements and cooling efficiency of the redesigned system.

## 07. System Performance Analysis

### Part C: Performance Calculations

After determining the thermodynamic properties at each state, I used these values to evaluate the overall performance of the redesigned refrigeration system. The goal was to understand how much refrigerant is needed to maintain the required cooling capacity, how much power the compressor consumes, and how efficiently the system operates.

![Part C Handwritten Calculations]({{ "/assets/images/part-c-calculations.png" | relative_url }})
*Figure 4. My handwritten calculations for evaluating the performance of the R-1234yf refrigeration system.*

### Refrigeration Effect

To determine how much heat the refrigerant absorbs as it passes through the evaporator, I calculated the difference in enthalpy between the evaporator inlet and outlet. This value represents the amount of cooling provided per kilogram of refrigerant.

### Refrigerant Mass Flow Rate

Using the refrigeration effect and the required cooling capacity of 6.50 kW, I determined how much refrigerant must circulate through the system each second to meet the cooling demand.

### Compressor Power

I used the refrigerant mass flow rate and the change in enthalpy across the compressor to determine the amount of power required to operate the compressor under the given conditions.

### Cooling Coefficient of Performance (COP)

To evaluate the system's cooling efficiency, I compared the cooling capacity with the compressor power. The resulting COP indicates how much cooling the system provides for each unit of energy supplied to the compressor.

### Condenser Heat Rejection

I calculated the total amount of heat released through the condenser by accounting for both the heat absorbed by the evaporator and the energy supplied by the compressor.

### Compressor Inlet Volumetric Flow Rate

Using the mass flow rate and specific volume at the compressor inlet, I determined the volume of refrigerant entering the compressor per unit of time. I also converted the result into cubic meters per hour to make it easier to compare with the original R-134a system.

### System Performance Summary

| Performance Parameter | R-1234yf |
|---|---:|
| Refrigeration effect (kJ/kg) | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.06724 |
| Compressor power (kW) | 1.9784 |
| Cooling COP | 3.2855 |
| Condenser heat rejection (kW) | 8.4784 |
| Compressor inlet volumetric flow rate (m³/s) | 0.0032433 |
| Compressor inlet volumetric flow rate (m³/h) | 11.6758 |

### Observations

Through these calculations, I was able to see how the thermodynamic properties determined in Part B directly influence the performance of the refrigeration system. The redesigned system requires approximately 1.98 kW of compressor power to provide 6.50 kW of cooling, resulting in a COP of approximately 3.29. These results will help me determine whether replacing R-134a with R-1234yf would require changes to the existing system and how the conversion would affect its overall efficiency.

## 08. Comparing the Two Refrigerants
### Part D: Comparative Analysis

After completing the performance calculations for R-1234yf, I compared my results with the original R-134a system. I wanted to understand how changing the refrigerant would affect the overall performance of the system and what adjustments would be necessary to maintain the same cooling capacity.

![Part D Handwritten Calculations - Page 1]({{ "/assets/images/part-d-calculations-1.png" | relative_url }})
*Figure 5. My calculations comparing refrigerant flow rates, compressor displacement, and compressor power.*

![Part D Handwritten Calculations - Page 2]({{ "/assets/images/part-d-calculations-2.png" | relative_url }})
*Figure 6. My calculations comparing cooling efficiency, condenser heat rejection, and operating pressures.*

### Change in Refrigerant Mass Flow Rate

I compared the mass flow rates of both refrigerants to determine how much additional refrigerant would need to circulate through the system. Since R-1234yf absorbs less heat per kilogram, a higher mass flow rate is necessary to maintain the same cooling capacity.

### Change in Compressor Inlet Volumetric Flow Rate

I calculated the percentage difference in volumetric flow rates to determine how much additional refrigerant volume would need to enter the compressor.

### Required Change in Compressor Displacement

Assuming that compressor speed and volumetric efficiency remain constant, I used the volumetric flow rates to determine the required change in compressor displacement. My results showed that the compressor would need approximately 14.58% greater displacement.

### Change in Compressor Power

By comparing the compressor power requirements, I found that the redesigned system requires more energy to provide the same amount of cooling as the original system.

### Change in Cooling COP

I compared the cooling coefficients of performance to evaluate the efficiency of both systems. The decrease in COP showed that R-1234yf requires more compressor power to achieve the same cooling capacity under the given operating conditions.

### Change in Condenser Heat Rejection

I compared the amount of heat released through the condenser in both systems. The increase in compressor power resulted in a slightly higher heat-rejection requirement.

### Changes in Operating Pressures

Although the operating temperatures remained the same, the two refrigerants operated at different pressures. I calculated both the percentage and absolute pressure differences to better understand how the conversion would affect the system.

### Refrigerant Performance Comparison

| Performance Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator temperature (°C) | 5 | 5 | 0% |
| Condenser temperature (°C) | 50 | 50 | 0% |
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | -1.26% |
| Compressor pressure ratio | 3.64 | 3.491 | -4.09% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | -9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Volumetric flow rate (m³/h) | 10.19 | 11.6758 | +14.58% |
| Relative compressor displacement | 1.0000 | 1.1458 | +14.58% |

### Engineering Evaluation

Based on my results, replacing R-134a with R-1234yf would require more than simply switching refrigerants. The compressor would need a greater displacement to accommodate the increased volumetric flow rate, assuming its speed and volumetric efficiency remain unchanged.

The expansion valve would also need to be evaluated and potentially adjusted to accommodate the higher mass flow rate. Additionally, the condenser would need to be assessed to ensure that it could handle the increased heat-rejection requirement.

### Observations

What stood out to me most during this comparison was how changing the refrigerant affected nearly every part of the system. Although both systems were designed to provide the same cooling capacity, the differences in refrigerant properties resulted in changes in energy consumption, efficiency, and component requirements. This helped me understand the importance of considering the entire system when making engineering design decisions.

## 09. Engineering Recommendations

One of the most interesting aspects of this project was understanding why replacing a refrigerant is not necessarily as simple as removing one substance and replacing it with another. Based on my calculations, several components of the original system would need to be evaluated to ensure that the redesigned system continues to meet its original cooling requirements.

### Compressor Displacement

My calculations showed that the compressor would require approximately 14.58% greater displacement to accommodate the increased volumetric flow rate, assuming that compressor speed and volumetric efficiency remain unchanged. I would recommend evaluating whether the existing compressor could meet these requirements or whether a larger compressor would be necessary. The 10.53% increase in compressor power would also need to be considered.

### Expansion Valve Considerations

Since R-1234yf requires approximately 33.65% more refrigerant mass flow, the existing expansion valve may not be suitable for the redesigned system without adjustments. I would recommend evaluating its ability to regulate refrigerant flow under the new operating conditions. Proper sizing and calibration would be important for maintaining the required cooling capacity.

### Overall System Considerations

The condenser would also need to be evaluated because the redesigned system requires approximately 2.27% more heat rejection. Although this increase is relatively small, it is important to make sure that the existing condenser can maintain the required operating temperature. Another important consideration is the balance between environmental impact and energy efficiency. R-1234yf has a significantly lower global warming potential than R-134a, but my calculations showed a 9.49% decrease in cooling efficiency under the specified operating conditions. Additionally, because R-1234yf is mildly flammable, material compatibility and appropriate safety standards would need to be considered before implementing the conversion. Overall, I would recommend evaluating the system as a whole rather than treating the refrigerant replacement as an isolated change.

## 10. Conclusion and Personal Reflection

The goal of this project was to determine how replacing R-134a with R-1234yf would affect an automotive air-conditioning system while maintaining its original cooling capacity of 6.50 kW. Through my analysis, I found that although both refrigerants can provide the same cooling capacity under the modeled conditions, their differences in thermodynamic properties affect the overall performance of the system. R-1234yf requires a higher mass flow rate, greater compressor displacement, and additional compressor power while providing a lower cooling coefficient of performance. What stood out to me most throughout this project was how changing one aspect of an engineering system could affect so many other components. Working through each part allowed me to better understand refrigeration cycles and apply concepts from class to a practical engineering problem. This project also helped me strengthen my ability to interpret thermodynamic property tables, organize technical calculations, analyze results, and make recommendations based on my findings. As an engineering student hoping to pursue civil engineering and eventually work in construction management, I recognize the importance of understanding how different components of a system work together. Although this project focused on thermodynamics, the process of evaluating design alternatives, considering practical limitations, and balancing efficiency with sustainability is something I can carry into my future engineering coursework and career.

## 11. References

- Cornell University, MAE/ENGRD 2210, Automobile Air-Conditioning System Project.
- R-1234yf Thermodynamic Property Tables, provided course materials.
- MAE/ENGRD 2210 course textbook.
- Table organized and visual format with help from ChatGPT (OpenAI, 2026)
