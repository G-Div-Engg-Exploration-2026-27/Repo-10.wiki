## **4.1 FUNCTIONS IDENTIFICATION (USER VS. DESIGNER PERSPECTIVE)**

| Sl. No. | Functions from User Perspective | Functions from Designer Perspective |
| :---: | :--- | :--- |
| **1** | Drive the bot remotely from a safe distance | Receive 2.4 GHz RC signals and convert them into motor commands |
| **2** | Move and manoeuvre quickly around the arena | Convert electrical energy into wheel torque and traction |
| **3** | Control driving speed smoothly and precisely | Modulate drive-motor power using PWM speed controllers (ESCs) |
| **4** | Launch and flip opponent bots | Store and release energy through a flipper / lifting arm mechanism |
| **5** | Structurally damage opponent bots | Transfer impact energy to the opponent through a hardened weapon edge |
| **6** | Control attack speed independently of driving | Provide a separate weapon-motor channel and speed controller |
| **7** | Survive hard hits from opponents | Absorb and distribute impact loads through a strong, light armoured chassis |
| **8** | Keep internal parts safe during fights | Shield electronics and battery with armour plates and enclosures |
| **9** | Keep working if flipped over | Right the robot by rotating the flipper arm (self-righting) |
| **10** | Swap the battery quickly between rounds | Provide a hot-swappable battery tray with XT90 anti-spark connectors |
| **11** | Last a full 5-minute match | Store enough electrical energy (dual 4S LiPo, over 5 min at full draw) |
| **12** | Switch the bot off instantly in an emergency | Isolate the battery using a master kill switch / removable key plug |
| **13** | Stop safely if the radio signal is lost | Detect RF signal loss and lock outputs to zero PWM (failsafe) |
| **14** | Not overheat or catch fire | Dissipate heat with heatsinks and fans; protect circuits with fuses |
| **15** | Swap sub-systems within 15 minutes | Use modular mounts, quick-connect wiring looms and fast-swap shafts |
| **16** | Stay within the 8 kg weight class | Limit and budget total mass to under 8.0 kg using CAD mass tracking |
| **17** | Fit inside the arena size limits | Constrain overall geometry to a 40 x 40 x 40 cm envelope |
| **18** | Be affordable to build | Use standard RC parts and local fabrication to keep cost under Rs 15,000 |
| **19** | Help the driver with heading and stall protection | Read IMU and current sensors to give telemetry, auto-heading and stall cut-off |

---

## **4.2 FUNCTION TREE**

---

## **4.3 Morphological Chart**

| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Transmit and receive control signals | 2.4 GHz RC Tx / Rx | Bluetooth module (HC-05) | Wi-Fi link (ESP32) | 433 MHz RF / LoRa module |
| **2** | Provide locomotion (drive the bot) | 4-wheel drive (4 DC motors) | 2-wheel differential + casters | Tank tracks | Mecanum wheels |
| **3** | Launch / flip and damage the opponent | Pneumatic flipper (CO2 piston) | Spring-loaded catapult flipper | Motor-driven lifting arm | Linear actuator + wedge lifter |
| **4** | Supply and swap electrical power | Dual 4S LiPo 2200 mAh | Single 6S LiPo pack | Li-ion 18650 cell pack | NiMH AA cell pack |
| **5** | Right the bot when flipped over | Flipper arm self-righting | Invertible symmetric chassis | Servo-driven side paddle | Domed top shell |
| **6** | Cut power in an emergency (kill switch) | Removable key plug (XT90) | Heavy-duty rocker switch | RF-triggered relay cut-off | Emergency mushroom E-stop |
| **7** | Protect the bot (chassis and armour) | Aluminium 6061 plate frame | Polycarbonate (Lexan) panels | UHMW / HDPE plastic armour | Hardox / AR500 steel plate |

---

## **4.4 CONCEPT DESIGN**

| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Transmit and receive control signals | 2.4 GHz RC Tx / Rx | Bluetooth module (HC-05) | Wi-Fi link (ESP32) | 433 MHz RF / LoRa module |
| **2** | Provide locomotion (drive the bot) | 4-wheel drive (4 DC motors) | 2-wheel differential + casters | Tank tracks | Mecanum wheels |
| **3** | Launch / flip and damage the opponent | Pneumatic flipper (CO2 piston) | Spring-loaded catapult flipper | Motor-driven lifting arm | Linear actuator + wedge lifter |
| **4** | Supply and swap electrical power | Dual 4S LiPo 2200 mAh | Single 6S LiPo pack | Li-ion 18650 cell pack | NiMH AA cell pack |
| **5** | Right the bot when flipped over | Flipper arm self-righting | Invertible symmetric chassis | Servo-driven side paddle | Domed top shell |
| **6** | Cut power in an emergency (kill switch) | Removable key plug (XT90) | Heavy-duty rocker switch | RF-triggered relay cut-off | Emergency mushroom E-stop |
| **7** | Protect the bot (chassis and armour) | Aluminium 6061 plate frame | Polycarbonate (Lexan) panels | UHMW / HDPE plastic armour | Hardox / AR500 steel plate |