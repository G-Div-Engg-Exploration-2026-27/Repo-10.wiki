# Pertinent Information Gathering

## 1. Types of battle bots

| Type | How it works | Strengths | Weaknesses | Example |
|------|--------------|-----------|------------|---------|
| **Wedge / rammer** | Low ramp or heavy pusher gets under the opponent and shoves it | Simple, tough, deflects attacks | Low damage on its own; modern rules often require an active weapon | <img width="400" height="281" alt="image" src="https://github.com/user-attachments/assets/66e5b401-b041-4783-a28f-28ce5da1a5c4" /> |
| **Horizontal spinner** | Bar or disc spins about a vertical axis, usually at the front or low on the body | Wide reach, huge impacts | Gyroscopic and recoil forces; can be hard to steer | <img width="474" height="307" alt="image" src="https://github.com/user-attachments/assets/542ad152-e30e-4742-92cc-d8dfb6ae4892" /> |
| **Undercutter** | A horizontal spinner mounted very low, almost scraping the floor | Cuts under wedges, hits low armour | Weapon exposed to the floor | <img width="1024" height="400" alt="image" src="https://github.com/user-attachments/assets/de3c64a6-3106-42c7-9abb-d2f12bc42ff0" /> |
| **Vertical spinner** | Disc or bar spins about a horizontal axis and throws opponents or rips armour | Most successful weapon on BattleBots; can launch opponents | Gyro effects when turning; needs a wedge to get the weapon in | <img width="350" height="253" alt="image" src="https://github.com/user-attachments/assets/eb991c36-bb06-443a-9f2a-56ca4d9e8414" /> |
| **Drum spinner** | Thick, short toothed cylinder on a horizontal axis | Spins up fast, hits almost every time | Less reach, heavy, drum-vs-drum is ineffective | <img width="1140" height="302" alt="image" src="https://github.com/user-attachments/assets/7e837f84-018b-473e-9a1e-6c978f454f7d" /> |
| **Eggbeater** | Open rectangular frame instead of a solid drum | High moment of inertia per kg | Less aerodynamic, best in light classes | <img width="474" height="265" alt="image" src="https://github.com/user-attachments/assets/c9a21e36-743b-41cc-89a2-77bb3c1dea4c" /> |
| **Full-body spinner** | The whole shell or ring spins | Very high stored energy, invertible | Slow spin-up, hard to control | <img width="1024" height="300" alt="image" src="https://github.com/user-attachments/assets/c93e3fc6-026e-4d01-b5ae-f54f1f7e5a95" /> |
| **Flipper** | Hinged plate driven by a pneumatic piston throws the opponent | Can toss opponents out of the arena or onto their back | Limited shots (gas supply) | <<img width="752" height="309" alt="image" src="https://github.com/user-attachments/assets/f38c82ca-5f39-4819-bfc9-e431513d9854" /> |
| **Lifter / clamper** | Powered arm lifts or grabs the opponent | Controls the fight, pushes into hazards | Low damage | <img width="387" height="227" alt="image" src="https://github.com/user-attachments/assets/d3e2d0e5-c789-44c7-a9b8-1535eadc5ae5" /> |
| **Hammer / axe** | Arm swings a hammer or axe onto the top of the opponent | Hits the weakest surface (the top) | Needs accurate driving | <img width="700" height="307" alt="image" src="https://github.com/user-attachments/assets/114a15a0-5165-40c9-91a5-ef62708caa0a" /> |
| **Crusher** | Hydraulic arms pierce or squeeze | Piercing damage | Complex, slow | <img width="640" height="300" alt="image" src="https://github.com/user-attachments/assets/6632c06e-1b87-4b70-8dbb-93ddc2fc50bf" /> |
| **Thwackbot / melty-brain** | Whole robot spins, swinging a weapon arm | Simple, durable | Needs special electronics to steer | <img width="474" height="302" alt="image" src="https://github.com/user-attachments/assets/4e264368-4e82-45df-8255-72f4eb455a6c" /> |

Sources: [[Robot combat - weapon types (Wikipedia)](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat), [[Common Robot Types (NHRL wiki)](https://wiki.nhrl.io/wiki/index.php/Common_Robot_Types)](https://wiki.nhrl.io/wiki/index.php/Common_Robot_Types), [[Types of Combat Bots (GrabCAD)](https://grabcad.com/tutorials/types-of-combat-bots)](https://grabcad.com/tutorials/types-of-combat-bots), [[How to build a combat robot (STEM.org.uk)](https://stem.org.uk/system/files/elibrary-resources/2019/07/How%20to%20build%20a%20combat%20robot%20V1.2.pdf)](https://stem.org.uk/system/files/elibrary-resources/2019/07/How%20to%20build%20a%20combat%20robot%20V1.2.pdf)

---

## 2. Basic components

| Sl. No. | Components or Parts used: Electronics | Components or Parts used: Mechanical | Mechanism / working Principle Identified | Links |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Brushless drive motors or brushed DC gear motors, with a motor controller (ESC or H-bridge) | Wheels, gearbox, axles, bearings, chassis | Differential (tank) drive: each side driven separately; speed and direction set by ESC | [Duke combat robotics wiki](https://combatrobotics.wiki.duke.edu/index.php/Making_your_first_combat_robot) |
| 2 | Brushless weapon motor (outrunner) and a high-current weapon ESC | Weapon blade/drum/bar, belt or direct hub, weapon shaft and bearings | Motor stores energy in a spinning mass (kinetic energy = ½ I ω²); on impact the energy is transferred to the opponent | [Wikipedia: Robot combat](https://en.wikipedia.org/wiki/Robot_combat) |
| 3 | 2.4 GHz transmitter, receiver with failsafe, optional mixer board | Antenna mount, receiver mounting | Radio control with frequency hopping; mixer turns two sticks into left/right drive; failsafe stops robot on signal loss | [Run Amok radio guide](https://runamok.tech/RunAmok/radio_func.html) |
| 4 | LiPo battery pack (3S-6S), battery monitor/alarm | Battery tray, strap or foam retention | Lithium polymer cells give high current for short bursts; the battery must be protected and secured | [STEM.org.uk guide](https://stem.org.uk/system/files/elibrary-resources/2019/07/How%20to%20build%20a%20combat%20robot%20V1.2.pdf) |
| 5 | Master power switch / removable link, wiring, power distribution board or PCB (with a 5 V BEC for the receiver) | Switch cut-out in armour, access hatch | A physical kill switch cuts all power; a PCB or harness distributes battery power to ESCs | [Student combat robot safety requirements (Lafayette)](https://sites.lafayette.edu/enginyte-for-responders/?p=376) |
| 6 | Optional: gyro for stabilisation, voltage telemetry | Self-righting arm or wedge, flipper | Self-righting or flipper arms push against the floor to turn the robot upright or flip an opponent | [Wikipedia: SRiMech](https://en.wikipedia.org/wiki/Robot_combat) |
| 7 | Optional: pneumatic solenoid valve (flippers only) | Pneumatic piston, CO2/N2 tank, hinged flipper plate | Compressed gas pushes a plate or arm upward quickly, throwing the opponent. Check each event's rules before using pressure systems | [Wikipedia: Flipper](https://en.wikipedia.org/wiki/Robot_combat) |
| 8 | None (passive) | Armour, wedge, UHMW or polycarbonate panels, fasteners | Armour absorbs or deflects the opponent's weapon; wedge sends hits upward and gets under the opponent | [Online Metals armour guide](https://www.onlinemetals.com/en/combat-robotics-weapons-and-armor) |

---

## 3. Materials used

| Material | Used for | Notes |
|----------|----------|-------|
| **Aluminium 6061** | Frames, chassis plates | Common, weldable, cheap, but soft as armour |
| **Aluminium 7075 / 2024** | Stiffer frames, bottom plates | Higher strength; 7075 is harder to machine and can crack instead of bending |
| **AR500 steel** | Weapons, armour | Hard and tough; the most common weapon/armour material for heavy classes |
| **S7 tool steel** | Weapon teeth, impact parts | Excellent impact resistance, more expensive |
| **Titanium Grade 5** | Armour in low-hit areas, weight savings | Lighter than steel and stronger than aluminium; expensive and hard to machine |
| **Chromoly (4130) steel** | Armour, cleats, mounting plates | Used when aluminium is too soft and steel is too heavy |
| **UHMW polyethylene** | Ablative armour, skid pads, wheels covers | Tough and abrasion resistant; absorbs impacts |
| **Polycarbonate (Lexan)** | Light armour, electronics covers, arena walls | Impact resistant, transparent |
| **3D-printed TPU / PLA / nylon** | Body shells and armour in ant/beetle classes | Cheap and repairable; plastic classes exist for antweights |
| **Carbon fibre** | Light structures | Strong for its weight; can shatter |

Armour design is a trade-off between hardness, toughness and weight: for example, thick aluminium can deform or be carved into without being pierced, while hardened steel resists cutting but is heavy and brittle.

Sources: [[Online Metals: BattleBots materials](https://www.onlinemetals.com/en/battlebots-choosing-right-material)](https://www.onlinemetals.com/en/battlebots-choosing-right-material), [[Online Metals: Weapons & Armor](https://www.onlinemetals.com/en/combat-robotics-weapons-and-armor)](https://www.onlinemetals.com/en/combat-robotics-weapons-and-armor), [[iRobotics 30 lb materials wiki](https://irobotics.illinois.edu/w/index.php/30lb_Combat:_Materials)](https://irobotics.illinois.edu/w/index.php/30lb_Combat:_Materials), [[GrabCAD: Choosing the right materials](https://cad.grabcad.com/tutorials/choosing-the-right-materials)](https://cad.grabcad.com/tutorials/choosing-the-right-materials), [[SparkFun: How to build a combat robot](https://news.sparkfun.com/2763)](https://news.sparkfun.com/2763)

---

## 4. Existing products in the market and their specifications

| Sl. No. | Product | Category | Specifications | Price | Picture | Link |
|:---:|:---|:---|:---|:---|:---|:---|
| 1 | **FingerTech "Viper" Combat Robot Kit V2** | Complete Antweight / Beetleweight Kit | Polycarbonate combat armor; stamped 6061-T6 aluminum chassis; two tinyESC speed controllers (5V BEC); dual Silver Spark gearmotors; supports 2S/3S LiPo packs; expandable via vertical/horizontal spinner and lifter add-ons | ~$163.70 USD | <img width="900" height="300" alt="FingerTech Viper" src="https://github.com/user-attachments/assets/5df38afb-b437-4231-99d2-20e28448804e" /> | [FingerTech Robotics Store](https://www.fingertechrobotics.com/proddetail.php?prod=ft-viper-robot) |
| 2 | **BotKits "D2" Beetleweight Combat Robot Kit** | 3lb Beetleweight Combat Kit | Billet 6061-T6 aluminum frame panels; titanium front wedge; 4x custom planetary gear motors with S7 tool-steel output shafts; carbon fiber motor braces; dragster wheels & tires; 3S/4S LiPo compatible | ~$374.95 USD | <img width="900" height="300" alt="BotKits D2" src="https://github.com/user-attachments/assets/d8d6a269-74c4-4cd4-befd-f7d9fdabed9b" /> | [BotKits Official Product Page](https://www.botkits.com/products/d2-combat-robot) |
| 3 | **HEXBUG BattleBots Rivals: Bite Force** | R/C Toy Replica | Vertical spinner with independently hinged wedgelets; dual-wheel differential drive; drives upside down; snap-off armor panels simulating battle damage | ~$39.99 USD | <img width="900" height="300" alt="HEXBUG Bite Force" src="https://github.com/user-attachments/assets/106802fe-95d0-4371-85b4-54f5095b5b69" /> | [Hexbug BattleBots Wiki Profile](https://www.hexbug.com/hexbug-battlebots-remote-control-biteforce.html#additional) |
| 4 | **Repeat Robotics "Scalar" Antweight Kit** | 1lb Antweight Combat Kit | Pre-assembled 3D printed TPU/carbon-fiber structure; high-kv brushless drive motors; custom dual ESCs; compact 4S LiPo power arrangement; radio-ready setup | ~$249.00 USD | <img width="900" height="300" alt="Repeat Scalar" src="https://github.com/user-attachments/assets/f7cb86b9-0955-44a5-8863-c7da3c491766" /> | [ItGresa Scalar Kit Page](https://repeat-robotics.com/collections/scalar-robot-kit/products/scalar-robot-kit-bundle-1lb-horizontal-spinner-1) |
| 5 | **JCR "SSP 2.0 Pro" Lifter Combat Kit** | 1lb Antweight Servo Lifter Kit | Servo-actuated 4-bar active lifting wedge; 3D printed high-impact unibody chassis; precision micro metal-geared drive motors; built-in transmitter/receiver bundle options | ~$285.99 USD | <img width="900" height="300" alt="JCR SSP 2.0 Pro" src="https://github.com/user-attachments/assets/b2ec52ac-3e2a-450e-b299-001d7437c08d" /> | [ItGresa SSP 2.0 Pro Store](https://itgresa.com/product/ssp-2-0-pro-brushless-beetleweight-combat-robot-kit/) |