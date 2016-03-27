## Welcome to the ME218bSpaceWalker wiki!
###Module Breakdown
    MasterSM.c
        GamePlaySM.c
            DrivingSM.c
               AlignBeacon.c
                  Lidar.c
               RPMControl.c
               GoToPollingStation.c
               CaptureStation.c
                  HallSensor.c         
           ShootingSM.c
               AlignBeacon.c
               GoToShootingStation.c
               RPMControl.c
               PWMServo.c
               PWMShooter.c
           MotorService.c
       TOPPAC.c
           PACSM.c
              SendByte.c
###Service Intro
* Lidar.c read data from the LiDAR
* AlignBeacon.c read data from the IR sensor
* HallSensor.c read data from 3 hall sensors
* MotorService.c PWM controls 2 DC motors
* RPMControl.c PI controller with 2 encoders
* PWMServo.c controls the ball feeder (servomotor)
* PWMShooter.c controls the shooter DC motor
###State Diagrams
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/5573160.png?750)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/470232.png?1457242683)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/1412413.png?692)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/1457242668.png)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/194331.png?672)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/8074924.png?703)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/9893266.png?609)
![](http://team-space-walk.weebly.com/uploads/7/4/1/0/74105163/7702811.png?606)