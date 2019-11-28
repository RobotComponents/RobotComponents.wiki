## Description

Simulation components are used to visually approximate the movement behavior of the robot before running the RAPID main and base code on the robot controller.

## Functionality 

To simulate the robot movement path all Actions from [Category: Code Generation](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Code-Generation) can be simply plugged into the [Path Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Path-Generator) component which also generates corresponding axis values for every path position. Note that every Action except [Movement](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Movement) Actions will be ignored. The [Inverse Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Inverse-Kinematics) component can be used additionally to calculate the axis values for a specific [Target](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Target). To visualize the robot geometry inside of Rhino the [Forward Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Forward-Kinematics) component can be used by feeding in any axis values. 

## Components

**[Forward Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Forward-Kinematics), 
[Inverse Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Inverse-Kinematics), 
[Path Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Path-Generator)**

## Usage

**[Forward Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Forward-Kinematics):** Computes the position of the end-effector of a defined ABB robot based on a set of given axis values. It can be also used for visualizing the robot mesh inside of Rhino.

**[Inverse Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Inverse-Kinematics):** Computes the axis values for a defined ABB robot  based on an [Action: Target](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Action:-Target).

**[Path Generator](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Path-Generator):** Generates and displays the movement path for a defined ABB robot based on a list of [Actions](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Category:-Code-Generation). It can be also used for visually simulating and animating the robot movement inside of Rhino by using the [Forward Kinematics](https://github.com/EDEK-UniKassel/RobotComponentsSource/wiki/Forward-Kinematics) component.

