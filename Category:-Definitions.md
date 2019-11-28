## Description

Definition components are used to define robots and robot tools for [Code Generation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Code-Generation) and [Simulation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Simulation).

## Functionality

[ABB_IRB-1200-7-0.7](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/ABB_IRB-1200-7-0.7) or any other 
[Robot Info](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Info) components are needed for different components from [Code Generation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Code-Generation) and [Simulation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Simulation) such as [RAPID Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/RAPID-Generator) or [Inverse Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Inverse-Kinematics) and [Forward Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Forward-Kinematics). If a specific robot tool is required it can be defined by using the [Robot Tool From Data](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Tool-From-Data) or  [Robot Tool From Planes](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Tool-From-Planes) component from this category. The Robot Tool output must then be plugged into the [ABB_IRB-1200-7-0.7](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/ABB_IRB-1200-7-0.7) or any other [Robot Info](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Info) component which is used for [Code Generation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Code-Generation) and [Simulation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Simulation). It will be automatically registered in the RAPID base code of any [RAPID Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/RAPID-Generator) component 

## Components

**[ABB_IRB-1200-7-0.7](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/ABB_IRB-1200-7-0.7), 
[Robot Info](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Info), 
[Robot Tool From Data](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Tool-From-Data), 
[Robot Tool From Planes](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Tool-From-Planes)**

## Usage

**[Robot Info](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Info):** Defines a robot which is needed for [Code Generation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Code-Generation) and [Simulation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Simulation)

**[ABB_IRB-1200-7-0.7](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/ABB_IRB-1200-7-0.7):** An ABB IRB 1200-7/7.0 [Robot Info](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Info) preset component.

**[Robot Tool From Data](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Tool-From-Data):** Defines a robot tool based on translation and rotation values.

**[Robot Tool From Planes](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Robot-Tool-From-Planes):** Generates a robot tool based on attachment and effector planes. 

