## 6.0 PRESENT SUBSYSTEM
|SUBSYSTEM| NAME|
|--|---------| 
|1.|Knee unit|
|2.|Elbow unit|
|3.| shoulder unit|   
|4.|Indication|
The knee unit is involved in walking and is associated with lower part of the robot whereas elbow unit and shoulder unit are involved in pull ups and chest streching and is associated with upper part. Indication unit helps in knowing whether the robot is performing exercise or not.

## 6.2  2D sketch's
HAND
![Autodesk Inventor Professional 2021 6_18_2023 12_51_43 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/728ce4d8-1854-48aa-be52-88bb17a6f67e)

LEG
![Autodesk Inventor Professional 2021 6_11_2023 8_21_32 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/c7951403-161f-4eab-91cc-f4fc5de97294)


MOTOR'S

![Autodesk Inventor Professional 2021 6_11_2023 8_23_02 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/fd17221d-5f9b-4246-94fe-9b00953182f4)
![Autodesk Inventor Professional 2021 6_16_2023 4_39_54 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/7ac16a16-dc2f-45f7-b94e-09ef12366ccb)


BODY
![Autodesk Inventor Professional 2021 6_18_2023 12_50_35 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/759c48e2-d8e4-41f2-88ca-e24c5bc6cfef)

DUMBLE
![Autodesk Inventor Professional 2021 6_18_2023 12_52_07 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/8d388856-84af-4752-b6a1-cd8854033d6d)

WAIST AND HAND JOINT PIN
![Autodesk Inventor Professional 2021 6_18_2023 12_51_11 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/1b3c291f-c55a-49de-ad53-8b9de289a8b0)

3D MODEL
![Autodesk Inventor Professional 2021 6_18_2023 12_50_48 PM (2)](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254223/b1245064-821a-46b7-bb85-bc2a5f37978e)


## 6.3 FLOW CHART
SHOULDER UNIT
![flow chart](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254173/0e5a2348-ff35-4e58-b0ab-c85ebb9a6867)
## 6.4 CIRCUIT DIAGRAM
 CIRCUIT DIAGRAM OF THE WHOLE ASSEMBLY
![image](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254187/d9f075ac-7571-4021-aea2-a7be68e693a6)
CIRCUIT DIAGRAM OF THE HANDS UNIT
![image](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254187/0331d8a0-c008-49f9-857f-0ddf9d5b0104)
CIRCUIT DIAGRAM OF WAIST UNIT
![image](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254187/211c862e-d0b3-41b4-8f19-fb53790a81a4)
CIRCUIT DIAGRAM OF LEGS UNIT
![image](https://github.com/K-Division-2022-2023-EVEN-SEM/Repo-16/assets/131254187/20e07e8b-1e47-4fd8-a627-cee7f2391643)
## 6.4 Bill of Material
sl.no| components| Name of consumable| Specification| Qty| Fabrication|
---|---|--|--|--|--|
## 6.5 MOTOR SIZING
volume of upper body=volume of dumbbell + volume of arms+ volume of main body
volume=8cm^3+8cm^3+20cm^3+10cm^3+10cm^3=56cm^3
Density of acrylic sheet=1.18g/cm^3

  Motor 1(shoulder unit)
  mass=mass of acrylic sheet
   mass=volume * Density
   mass=20*1.18g/cm^3
   mass=23.6g
  Force=23.6 * 9.8N
  T= F*r*FOS
    =0.23*0.02*1.5 Nm
   T=6.9*10^-3 kg-cm

 Motor 2(elbow unit)
volume=5cm^3+8cm^3=13cm^3
mass=volume * Density
mass=13*1.18
mass=15.54g
Force=15.54*9.8N
T=F*r*FOS
=0.015*0.34*1.5 Nm
T=0.00765Nm
=7.65*10^-3 kg-cm

Motor 3(wrist unit)
volume=8 cm^3
Mass=volume * Density
Mass=8*1.18
Mass=9.44g
Force=9.44*9.8N
T=F*r*FOS
=0.092*0.25*1.5 Nm
=0.0345Nm
T=3.45*10^-3 kg-cm
 ##CONCLUSION
The three motors used are in symmetry on both sides of body.As other parts including head and lower part of body is stationary. And based on the above calculations we conclude to select Tower pro Servo MG 995 model and Tower pro SG-90 of actuator as it is the motor having next highest torque available in market with a torque 10kg-cm operating at 4.8 to 7.2 voltage.
For motors at shoulder unit and elbow unit we use Tower pro Servo MG 995 actuator
For motor at wrist unit we use Tower pro servo SG-90 actuator
## 6.6 Adaptor selection
|SI NO| component |voltage requried |current drawn|
 | -- | -- | -- | --|
|1 | Servo motor SG90 | 2 | 30V(5) | 4680mA|
|2 | Servo motor MG995 | 4 | 30V(5) | 4680mA
|3 | Arduino | 1 | 5V | 48mA|
For Servo Motor SG 90

I = load current * quantity * safety factor

I=650mA x 2 x 1.2

I=1560mA

I=1.56A

Required current adaptor: 5A

Required voltage adaptor: 5V

For Servo Motor MG 995

I = load current * quantity * factor of safety

I=650mA x 6 x 1.2

I=4680mA

I=4.68A

Required current adaptor: 

Required voltage adaptor: 

For Servo Motor MG 995

I = load current * quantity * factor of safety

I=650mA x  x 1.2

I=

I=

Required current adaptor: 

Required voltage adaptor: 

Because of same voltage drawn both the servo motor

the required current is A hence  A adapter is available

CHOSEN ADAPTER :  