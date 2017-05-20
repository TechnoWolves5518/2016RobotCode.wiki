A subsystem represents a specific part of the robot’s full functionality. All of the logic and direct calls to WPILIB are handled in the subsystem. A subsystem can have multiple commands associated with them via require(), but only one command of a subsystem can be enabled at a time. The issuing of commands is handled by a running Scheduler instance. Default commands are automatically scheduled if set using *setDefaultCommand()*.

# ArmLifter # 
#### (unused since 2nd competition of season) ####

This subsystem deals with the mechanism of lifting the robot entirely off the ground using a high bar for a leverage. *ArmLifter* consists of two DART Linear Actuators with CIMs and potentiometers. The CIMs on the actuators are controlled by two Victor/Victor SP Speed Controllers. This subsystem was not in use after the second district championship. The commands *MoveArms* (default), *LowerArms* (unused), and *RaiseArms* (unused) are associated with *ArmLifter*.

# DriveTrain #

The purpose of this subsystem is to provide the robot with maneuverability using the four gearboxes attached to six pneumatic tires. The gearboxes are powered by the four Victor SP Speed Controllers and CIM motors. WPILIB’s *arcadeDrive()* was supplied with two axis (left and right thumbsticks of an Xbox One controller) for driving and turning inputs. *DriveTrain* schedules the *FineWheelCtrl* command by default. The other commands include *WheelCtrl* (unused), *InvertWheelCtrl* (unused), *DriveFixed*, *DriveDefense*, and *Rotate* (unused).