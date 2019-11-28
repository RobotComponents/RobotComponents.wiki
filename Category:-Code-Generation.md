## Description

Code Generation components are used to generate the RAPID main and base Code for a virtual or real ABB IRC5 robot controller.

## Functionality

All Action components can be plugged into the Code Generator component which generates the RAPID main and base code for the ABB IRC5 robot controller. The RAPID main and base code can be copied manually to the controller or uploaded and run by using the [Remote Connection](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Remote-Connection) component from [Category: Controller Utility](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Controller-Utility).

## Components

**[Action: Set Robot Tool](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Set-Robot-Tool), 
[Action: Target](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Target), 
[Action: Movement](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Movement), 
[Action: Speed Data](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Speed-Data),
[Action: Timer](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Timer), 
[Action: Digital Output](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Digital-Output), 
[Action: Wait for Digital Input](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Wait-for-Digital-Input),
[Action: Auto Axis Configuration](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Auto-Axis-Configuration),
[Action: Code Line](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-CodeLine), 
[Action: Comment](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Comment), 
[RAPID Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/RAPID-Generator)**

## Usage

**[Action: Set Robot Tool](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Set-Robot-Tool):** Defines an instruction to change the current robot tool of the ABB robot for RAPID base code generation.

**[Action: Target](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Target):** Defines a target for an [Action: Movement](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Movement) or [Inverse Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Inverse-Kinematics) component.

**[Action: Movement](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Movement):** Defines a linear or nonlinear movement instruction for simulation and RAPID main code generation.

**[Action: Speed Data](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Speed-Data):** Defines a speed data for an [Action: Movement](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Movement).

**[Action: Timer](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Timer):** Defines an instruction to wait a given amount of time between two other robot instructions in RAPID main code generation.

**[Action: Digital Output](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Digital-Output):** Defines an instruction to change the state of a digital output of the robot controller for RAPID main code generation.

**[Action: Wait for Digital Input](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Wait-for-Digital-Input):** Defines an instruction to wait for the signal of a Digital Input from the robot controller in RAPID main code generation.

**[Action: Auto Axis Configuration](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Auto-Axis-Configuration):** Defines an instruction to set the axis configuration of the robot automatically for RAPID main code generation.

**[Action: Code Line](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-CodeLine):** Defines manually an instruction for RAPID main code generation.

**[Action: Comment](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Comment):** Defines a comment for RAPID main code generation.

**[RAPID Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/RAPID-Generator):** Generates the RAPID main and base code for the ABB IRC5 robot controller from a list of Actions.

