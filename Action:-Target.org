** Description

[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Code-Generation][Code Generation]]: This component is used to define a target for a robot [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Action:-Movement][Action: Movement]] in simulation and RAPID main code generation.


** Input Parameter

*Name*: Defines the name of the target based on a string value. Each target name should be unique. The first letter shouldn't be a number. Don't use special characters. 

*Plane*: Defines the target plane of the target based on one or a list of planes. Note: You can use a [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Flip-Plane-X][Flip Plane X]] or [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Flip-Plane-Y][Flip Plane Y]] component to flip the plane.

*Axis Configuration*: Defines the axis configuration of the robot to reach the defined target plane based on an integer value. The range is 0 to 7. Read more on that topic here: [[http://developercenter.robotstudio.com/BlobProxy/manuals/RapidIFDTechRefManual/doc498.html][Robot Configuration Data]].

** Output Parameter

*Target*: Contains the defined target information as an Action for RAPID main code generation.

** Usage

*[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Simulation][Simulation]]:* Plug the Target output of this component into the Target input of the [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Inverse-Kinematics][Inverse Kinematics]] component to get the robots axis values for the defined target. 

*[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Code-Generation][Code Generation]]:* Plug the Target output of this component into the Target input of the [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Action:-Movement][Action: Movement]] component to define a robot movement.
