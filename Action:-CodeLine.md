** Description

[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Code-Generation][Code Generation]]: This component defines manually an instruction for RAPID main code generation.

** Input Parameter

*Code:* Defines the content of the code line based on a string value. An introduction to RAPID Programming can be found here: [[http://www.oamk.fi/~eeroko/Opetus/Tuotantoautomaatio/Robotiikka/Introduction_to_RAPID_3HAC029364-001_rev-_en.pdf][Introduction to RAPID]] or in the [[https://library.e.abb.com/public/688894b98123f87bc1257cc50044e809/Technical%20reference%20manual_RAPID_3HAC16581-1_revJ_en.pdf][Technial Reference Manual]] of ABB Robotics.

** Output Parameter

*Code Line:* Contains the defined RAPID code robot instructions as an Action for code generation.

** Usage

*[[https://github.com/EDEK-UniKassel/RobotComponents/wiki/Category:-Code-Generation][Code Generation]]:* Plug the Code Line Output of this component into the Action Input of the [[https://github.com/EDEK-UniKassel/RobotComponents/wiki/RAPID-Generator][RAPID Generator]] component to generate a single code line in the RAPID main code. The RAPID main code contains the robot instructions such as target definitions, movement behavior etc. More on that topic can be found here: [[http://www.oamk.fi/~eeroko/Opetus/Tuotantoautomaatio/Robotiikka/Introduction_to_RAPID_3HAC029364-001_rev-_en.pdf][Introduction to RAPID]] or in the [[https://library.e.abb.com/public/688894b98123f87bc1257cc50044e809/Technical%20reference%20manual_RAPID_3HAC16581-1_revJ_en.pdf][Technial Reference Manual]] of ABB Robotics.
