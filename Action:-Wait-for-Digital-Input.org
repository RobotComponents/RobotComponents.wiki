** Description

[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Code-Generation][Code Generation]]:  This component defines an instruction to wait for the signal of a Digital Input from the robot controller in RAPID main code generation.

** Input Parameter

*DI Name:* Defines the name of the digital input based on a string value.

*State:* Defines the state of the digital input that should be waited for.

** Output Parameter

*Wait DI:* Contains the instruction to wait for the signal of a defined digital input from the robot controller as an Action for RAPID main code generation.

** Usage

*[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Code-Generation][Code Generation]]:* Plug the Digital Output output of this component into the Actions input of a [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/RAPID-Generator][RAPID Generator]] component to add a single instruction that waits for the signal of a defined digital input from the robot controller in the RAPID main code.