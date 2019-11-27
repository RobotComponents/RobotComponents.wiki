# Robot Components
Robot Components is a Plugin for intuitive Robot Programming for ABB robots inside of Rhinos Grasshopper.

The Plugin is a development from the Department of Digital and Experimental Design and Construction of the University of Kassel. Supervised by the head of the department Prof. Eversmann. The technical development is executed by student assistant Gabriel Rumpf and research associates Benedikt Wannemacher, Aart Harmen Deetman, Mohamed Dawod, Zuardin Akbar and Andrea Rossi.

RobotComponents uses the ABB PC SDK for real-time connection to ABB Robots, you can find the .dll used in this project here: http://developercenter.robotstudio.com/landing

## Categories

**[Code Generation](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Code-Generation):** These components are used to generate the RAPID main and base code for an ABB IRC5 robot controller which can be copied manually or uploaded and run by using [Controller Utility](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Controller-Utility) components. Furthermore, movement instructions can be simulated visually in Rhino by using [Simulation](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Simulation) components.

**[Controller Utility](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Controller-Utility):** These components are used to build up a real-time connection to an ABB IRC5 robot controller.

**[Simulation](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Simulation):** These components are used to visually approximate the movement behavior of the robot before running the RAPID main and base code on an ABB IRC5 robot controller.

**[Definitions](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Definitions):** These components are used to define robots and robot tools which are needed for [Code Generation](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Code-Generation) and [Simulation](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Simulation).

**[Utility](https://github.com/EDEK-UniKassel//RobotComponents/wiki/Category:-Utility):** These components support other component categories with extra functionality.

## Example Files

**[General Example](https://github.com/EDEK-UniKassel/RobotComponents/blob/master/ExampleFiles/General_Example_Robot_Components_v.0.04_011.zip):** An overview of all robot component categories and workflows.

**[Tool Creation and Mounting Example](https://github.com/EDEK-UniKassel/RobotComponents/blob/master/ExampleFiles/Tool_Mount_Example_Robot_Components_v.0.04_011.zip):** An overview of how to create and mount your tool to the robot.

**[Visual Guide for Tool Creation and Mounting](https://github.com/EDEK-UniKassel/RobotComponents/blob/master/ExampleFiles/Tool_Mount_Guide_Robot_Components_v.0.04.011.pdf):** A visual guide of how to create and mount your tool to the robot.

**[External Linear Axis Setup Guide](https://github.com/EDEK-UniKassel/RobotComponents/blob/master/ExampleFiles/External_Axis_Setup_Example_v.0.04.011.zip):** An overview of how to create an External Linear Axis.

**[Asynchronous Creation Guide](https://github.com/EDEK-UniKassel/RobotComponents/blob/master/ExampleFiles/Asynchronous_Creation_Examples_v0.004.011.zip):** An overview of how to create multiple [Action: Target](https://github.com/EDEK-UniKassel/RobotComponents/wiki/Action:-Target)s, [Action: Movement](https://github.com/EDEK-UniKassel/RobotComponents/wiki/Action:-Movement)s and
[Action: Speed Data](https://github.com/EDEK-UniKassel/RobotComponents/wiki/Action:-Speed-Data)s in a more convinient way.


## Known Issues
**Displaying Errors:** When using Robot Info Components the robot geometry might not be displayed correctly. To fix this, create a Rectangle around the robot geometry inside of Rhino that. Think of it as a bounding box. Move it then up above the robot geometry. This should fix the problem. You can lock the rectangle to avoid selecting it.