# Visicut driver for GRBL
This fork of Liblasercut is indented to develop a pure GRBL Driver for Visicut (https://github.com/t-oster/VisiCut) in the GrblLaser branch (https://github.com/labsud/LibLaserCut/tree/GrblLaser/src/com/t_oster/liblasercut/drivers ).
It will be destroyed as soon as a grbl driver will be integrated in LiLaserCut main repo & release.

## GRBL
Grbl (https://github.com/grbl/grbl) is  an open source, embedded, high performance g-code-parser and CNC milling controller written in optimized C that will run on a straight Arduino ( https://github.com/grbl/grbl/wiki )
The relatively recent addition of PWM control for spindle speed, has opened a new field of experimentation : DIY Laser cutters.

## Machine configuration for tests
* At least 2 motors should be configured on X/Y
* Z motor is optional and could be used for focus.
* At least 2 homing switches have to be installed in the upper left corner.
* Homing cycle must be customized accordingly to numbers of motors & homing switches in GRBL's config.h

**Homing for 3 stiches (X, Y, Z)**

`#define HOMING_CYCLE_0 (1<<Z_AXIS)                // REQUIRED: First move Z to clear workspace.`

`#define HOMING_CYCLE_1 ((1<<X_AXIS)|(1<<Y_AXIS))  // OPTIONAL: Then move X,Y at the same time.`

**Homing for only 2 switches X & Y**

`#define HOMING_CYCLE_0 (((1<<X_AXIS)|(1<<Y_AXIS)) )   // REQUIRED: Then move X,Y at the same time.`

`//#define HOMING_CYCLE_1   // OPTIONAL: `

* Orginin must be 0,0 after homing (in config.h) 

`#define HOMING_FORCE_SET_ORIGIN`

* PWM control must be activated 

`#define VARIABLE_SPINDLE`

* Choosen laser must be PWM controllable. 0V for no laser...
* PWM command must be connected to Arduino Pin 11 (see : https://github.com/grbl/grbl/wiki/Connecting-Grbl figures)
* MANDATORY : A pull down must be installed on Pin11 to avoid laser On during Reset!!!!!!

For GRBL detailled instruction see GRBL's wiki or in french see my guide http://www.civade.com/post/2014/01/02/Arduino-et-GRBL-l-incontournable-solution-pour-piloter-une-petite-CNC 

**Warning.. Follow security instructions about lasers... googles, protectons, etc... User a closed cabinet and design the machine with security considerations... (safety switches when opening cover, etc..). **
