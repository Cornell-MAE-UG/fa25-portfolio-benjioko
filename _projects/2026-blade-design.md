
---
layout: project
title: BEYJ Wind-Turbine Blade Design
description: Design, simulation, and experimental testing of a three-blade wind-turbine rotor for MAE 4272.
technologies: [SolidWorks, ANSYS, MATLAB, LabVIEW, Wind Tunnel]
image: /assets/images/fluids_ht_final/group_photo.jpeg
project_type: coursework
published: true
---

## Project Overview

Designed and tested a three-blade wind-turbine rotor to maximize energy extraction under specified wind conditions and mechanical constraints. Our team developed a 7-inch-radius rotor using the NACA 2410 airfoil, with a design operating point of 4.686 m/s and 1,762 RPM. The project involved aerodynamic blade sizing, structural validation, manufacturing, and experimental performance evaluation.

## Design & Engineering Process

We selected the NACA 2410 airfoil based on its lift-to-drag characteristics and developed a tapered, twisted blade geometry using an ideal-rotor model. The resulting blade featured a chord taper from 41.5 mm at the root to 8.3 mm at the tip, with a corresponding twist distribution. We evaluated structural integrity using MATLAB beam analysis and ANSYS static structural simulation. The ANSYS model predicted a maximum von Mises stress of 5.16 MPa, corresponding to a safety factor of 10.7 against the material's flexural strength.


![Blade geometry showing the tapered planform and twist distribution](/assets/images/fluids_ht_final/fig1.png)

*Figure 1. Final blade geometry showing chord taper and spanwise twist distribution.*

![ANSYS von Mises stress analysis of the wind-turbine blade](/assets/images/fluids_ht_final/fig2.png)

*Figure 2. ANSYS static structural analysis predicting a maximum von Mises stress of 5.16 MPa.*

## Testing & Results

We manufactured the blades and evaluated rotor performance in the MAE 4272 wind tunnel across multiple wind speeds. Using Pitot-static pressure measurements, rotational speed sensing, and a magnetic-particle brake, we analyzed shaft power, torque, tip-speed ratio, and power coefficient.

![Wind turbine rotor mounted in the MAE 4272 wind tunnel](/assets/images/fluids_ht_final/fig3.jpeg)

*Figure 3. Experimental setup showing the wind-turbine rotor mounted in the MAE 4272 wind tunnel.*

At the design wind speed of approximately 4.66 m/s, the rotor produced 0.79 W compared to the predicted 3.4 W, stalling before reaching its intended operating speed. While the blades satisfied structural and torque constraints, testing exposed limitations in the aerodynamic model, particularly its neglect of induction effects and its use of airfoil data at a higher Reynolds number than the actual operating conditions.

![Experimental wind turbine performance curves showing shaft power and power coefficient](/assets/images/fluids_ht_final/fig4.png)

*Figure 4. Experimental rotor performance across wind speeds, showing shaft power versus rotational speed and power coefficient versus tip-speed ratio.*
