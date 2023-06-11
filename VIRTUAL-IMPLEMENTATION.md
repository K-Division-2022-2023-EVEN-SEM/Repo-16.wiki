## 6.0 PRESENT SUBSYSTEM
|SUBSYSTEM |NAME|
|--------- |-------  |   
|1.        |Knee unit  |
|2.        |Elbow unit|
|3.        | Upper arm unit |   
|4. |Indication|
The knee unit is involved in walking and is associated with lower part of the robot whereas elbow unit and upper arm unit are involved in pull ups and chest streching and is associated with upper part. Indication unit helps in knowing whether the robot is performing exercise or not.
## 6.1 3D MODEL
Thinkercad Version of model


This is a 3D model of motor subsystem ,the robots main body.The upper body and the lower body are controlled with the gear attached to servo motors.The upper body houses another servo which controls the movement of the arms.

PARTS

ARM
![arm](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/71cf39db-cdd4-4173-9f15-681f37139bc8)

BODY WITH HEAD
![body with head](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/3ad7a540-ad3f-4f36-8dff-8b0ee514e84d)

LEGS
![legs](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/1857fc42-b6ee-4d15-a457-776c76eb902b)

SHAFT HOLE
![shaft hole](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/b18f06e0-05fa-4a81-a764-23bbd23e52e5)

RESTING POSITION
![resting position](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/0e50e96d-d9bb-4733-8aa7-604487d9b0e6)

ARDHANAUKASANA
![ardhanaukasana](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/cce95c74-0db0-478f-b30d-4cf87f845ad5)

PURNANAUKASANA
![puna](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/72d3a498-5ddc-4852-9f5e-42cf345b79d2)

INDICATION
![indication](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/cf90e764-8e02-4e56-805d-50024ad25647)

When the robot is performing Ardhanaukasana, YELLOW-led bulb lights up.
When the robot is performing Purnanaukasana, BLUE led bulb lights up.
When the robot senses any disturbance near it while the bot is working, RED-led lights up.
Else, the lights remain off.

## CONTROL

![control](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/e608b557-a27e-4806-a5a8-c148582f4e3c)

This system takes the input for the type of yoga asana, Ardhanaukasana or Purnanaukasana
It senses if there is a disturbance near the bot while it is operating. RED led lights up if there is any, and the bot's movement stops.
 
## 6.2 CIRCUIT DIAGRAM

## MOTION
![motion](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/8784fad3-3663-45e9-80d9-599651e50c5f)

## INDICATION
![2](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/bf6d9ef9-0106-4928-9275-0f9e8287d7dc)

## CONTROL
![3](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/da899089-679f-49a5-8509-ce9b163137b4)

## COMPLETE CIRCUIT
![CC](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/a33d773f-8a2d-409f-b83b-042632fbc9df)



![4](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/159e127a-4988-412f-92f9-8352c070ad28)

NOTE: In the circuit above, the sensor shown is PIR sensor, but is labelled as IR sensor.
Why? The software did not incoperate IR sensor, but this project needs one. A PIR sensor is used in it's place as it has the same pins.

## 6.3 CIRCUIT STIMULATIONS


## 6.4 FLOW CHARTS

## INDICATION
![FC](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/bd1fa82a-c03e-4a90-b93d-7c65065897e7)

## MOTION
![FC2](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/27538c76-7d3a-44e8-a5ca-2c68dff2217a)

## CONTROL
![fc 3](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/c42f187d-5fd9-436a-ab5f-e370526bf083)

## COMPLETE FLOW CHART
![complete fc](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/9e1ddc06-2a8a-4667-9a8a-f50ef5c2605b)

## 6.4 BILL OF MATERIALS
## MOTION
|PART NAME |MATERIAL WITH WHICH THE PART IS MADE | SPECIFICATION OF THE PART | QUANTITY REQUIRED |FABRICATION | MASS|
|----------|-------------------------------------|---------------------------|-------------------|----------|-----|
|Breadboard | plastic                             | -                         |1                  | connections|   |
|servo motor |plastic                             | Tower pro SG90            |3                  | _           |9g|
|Adaptor |_|_| 1|_|
|Body |Foam sheet |Light weight|_|cutting| |
|Gear|plastic|x+25T|6|lazer cutting or 3 D printing| |
|shaft | nylon/steel|light weight|3| | 5g|
## INDICATION
|PART NAME |MATERIAL WITH WHICH THE PART IS MADE | SPECIFICATION OF THE PART | QUANTITY REQUIRED |FABRICATION | MASS|
|----------|-------------------------------------|---------------------------|-------------------|----------|-----|
|Indicator |Led light | | 3| |
## CONTROL
|PART NAME |MATERIAL WITH WHICH THE PART IS MADE | SPECIFICATION OF THE PART | QUANTITY REQUIRED |FABRICATION | MASS|
|----------|-------------------------------------|---------------------------|-------------------|----------|-----|
|Button | _ | push botton | 2| |
|speaker| | |1|_|
|sensing unit|IR sensor|_|1| |
## TOTAL

|PART NAME |MATERIAL WITH WHICH THE PART IS MADE | SPECIFICATION OF THE PART | QUANTITY REQUIRED |FABRICATION | MASS|
|----------|-------------------------------------|---------------------------|-------------------|----------|-----|
|Bread board|plastic| | 2| |
|servo motor|plastic gears|Tower pro SG90|3| |
|complete body|Foam sheet| | |cutting|
|gear|plastic|36T+25T|4+2|Laser cutting /3 D printing|
|Shaft|nylon/steel|light weight|3| |
|Button | | push button|2| |
|speaker|Aluminium ,plastic,magnet|3W|1| |
|IR sensor|pyroelectric material| |1| |
|Arduino| |AT mega 2560|1| |
|Jumper wires| | | | |
|Nuts|metal| | | |
|Bolts|Metal| | | |
|washer| Metal/plastic| | | |

## 6.5 3D MODEL

## Complete model
![comp mod](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/3e85ce8f-7520-4bf4-b69b-31ff5c463989)
## 6.6 MOTOR SIZING

The volume of foam board for:

Upper body (body + head + arms) = 201 cm^3
Lower body = 110 cm^3
density of foam board = 0.08 g/cm^3

Mass of foam board required for :

Upper body = 16.08 g
lower body = 8.8 g
(As the upper body has the greater mass, the calculation of the servo motor for the upper body is considered and is as follows)

Mass of :

servo motor = 9 g
the shaft = 4.2 g
gear = 6 g
Total (body) = 35.28 g
Coefficient of friction between gears = 0.3
Factor of safety = 1.5
(force/tension) F = m * g = 345.7 * 10^-3 kg/m^3
(torque) T = 0.08 kg*cm

Therefore a Tower Pro SG-90 servo will be used.

Reference Link:
[Foam density](https://www.google.com/search?q=density+of+foam+board+for+modelling&ei=dGi7Yv2PCfKN4-EPkdGc8AY&ved=0ahUKEwj9mdn0gdH4AhXyxjgGHZEoB24Q4dUDCA4&uact=5&oq=density+of+foam+board+for+modelling&gs_lcp=Cgdnd3Mtd2l6EAMyBwghEAoQoAEyBwghEAoQoAEyBwghEAoQoAEyBwghEAoQoAE6BwgAEEcQsAM6BQghEKABOggIIRAeEBYQHToKCCEQHhAPEBYQHToECCEQFUoECEEYAEoECEYYAFCuAViTGmDYG2gBcAF4AIABxgGIAfsQkgEEMC4xM5gBAKABAcgBCMABAQ&sclient=gws-wiz)

## 6.7 POWER SPECIFICATION
Servo motor Operating Voltage = 5V
Stall current = 650 mA
Number of motors used = 3
Factor of safety = 1.2
Power required = (3 * 650mA * 1.2) @ 5V

Total power required = 3 A @ 5V
Power required for speaker: 5 W