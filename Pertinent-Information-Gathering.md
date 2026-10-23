# Pertinent Information Gathering

## 1. Types of battle bots

| Type | How it works | Strengths | Weaknesses | Example |
|------|--------------|-----------|------------|---------|
| **Wedge / rammer** | Low ramp or heavy pusher gets under the opponent and shoves it | Simple, tough, deflects attacks | Low damage on its own; modern rules often require an active weapon | Roadblock, Original Sin |
| **Horizontal spinner** | Bar or disc spins about a vertical axis, usually at the front or low on the body | Wide reach, huge impacts | Gyroscopic and recoil forces; can be hard to steer | Tombstone, Hypno-Disc |
| **Undercutter** | A horizontal spinner mounted very low, almost scraping the floor | Cuts under wedges, hits low armour | Weapon exposed to the floor | (common in light classes) |
| **Vertical spinner** | Disc or bar spins about a horizontal axis and throws opponents or rips armour | Most successful weapon on BattleBots; can launch opponents | Gyro effects when turning; needs a wedge to get the weapon in | Bite Force, Nightmare |
| **Drum spinner** | Thick, short toothed cylinder on a horizontal axis | Spins up fast, hits almost every time | Less reach, heavy, drum-vs-drum is ineffective | Minotaur |
| **Eggbeater** | Open rectangular frame instead of a solid drum | High moment of inertia per kg | Less aerodynamic, best in light classes | Lynx |
| **Full-body spinner** | The whole shell or ring spins | Very high stored energy, invertible | Slow spin-up, hard to control | Typhoon 2, The Ringmaster |
| **Flipper** | Hinged plate driven by a pneumatic piston throws the opponent | Can toss opponents out of the arena or onto their back | Limited shots (gas supply) | Chaos 2 |
| **Lifter / clamper** | Powered arm lifts or grabs the opponent | Controls the fight, pushes into hazards | Low damage | Biohazard, Diesector |
| **Hammer / axe** | Arm swings a hammer or axe onto the top of the opponent | Hits the weakest surface (the top) | Needs accurate driving | Beta, Thor |
| **Crusher** | Hydraulic arms pierce or squeeze | Piercing damage | Complex, slow | Razer |
| **Thwackbot / melty-brain** | Whole robot spins, swinging a weapon arm | Simple, durable | Needs special electronics to steer | Herr Gepoünden, Nuts 2 |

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

## 4. Examples of battle bots

| Robot | Weapon type | Notes | Picture | Link |
|-------|-------------|-------|---------|------|
| **Tombstone** | Horizontal bar spinner | Two-wheel-drive box-shaped robot with a 65-75 lb spinning bar; BattleBots 2016 champion and 2015 runner-up. | `images/tombstone.jpg` | [[Ultimate Robot Archive](https://ultimate-robot-archive.fandom.com/wiki/Tombstone_(Heavyweight))](https://ultimate-robot-archive.fandom.com/wiki/Tombstone_(Heavyweight)) |
| **Bite Force** | Vertical spinner with wedges | BattleBots champion in 2015 (grabbing arm), 2018 and 2019 (vertical spinner). Can drive upside down. | `images/bite-force.jpg` | [[BattleBots Wiki](https://battlebots.fandom.com/wiki/Bite_Force/HEXBUG)](https://battlebots.fandom.com/wiki/Bite_Force/HEXBUG) |
| **Minotaur** | Drum spinner | Designed by Brazilian Team RioBotz; BattleBots 2018 runner-up. | `images/minotaur.jpg` | [[Wikipedia: Robot combat](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat) |
| **Witch Doctor** | Vertical "drisc" | Two-toothed drisc weapon; runner-up in 2019 and 2022. | `images/witch-doctor.jpg` | [[Wikipedia: BattleBots](https://en.wikipedia.org/wiki/BattleBots)](https://en.wikipedia.org/wiki/BattleBots) |
| **Chaos 2** | Rear-hinged CO2 flipper | Robot Wars champion in Series 3 and 4; could throw robots out of the arena. | `images/chaos-2.jpg` | [[Wikipedia: Chaos 2](https://en.wikipedia.org/wiki/Chaos_2)](https://en.wikipedia.org/wiki/Chaos_2) |
| **Razer** | Vertical crusher | Robot Wars Series 5 champion; first vertical crusher. | `images/razer.jpg` | [[Wikipedia: Razer](https://en.wikipedia.org/wiki/Razer_(robot))](https://en.wikipedia.org/wiki/Razer_(robot)) |
| **SawBlaze** | Hammer saw + dustpan | BattleBots 2023 champion. | `images/sawblaze.jpg` | [[Wikipedia: Robot combat](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat) |
| **Typhoon 2** | Shell spinner | Robot Wars Series 7 champion. | `images/typhoon-2.jpg` | [[Wikipedia: Typhoon 2](https://en.wikipedia.org/wiki/Typhoon_2)](https://en.wikipedia.org/wiki/Typhoon_2) |

## 5. Existing products in the market and their specifications

| Sl. No. | Product | Category | Specifications | Price | Picture | Link |
|---------|---------|----------|----------------|-------|---------|------|
| 1 | **FingerTech "Viper" Combat Robot Kit V2** | Complete beginner robot kit | Polycarbonate combat armour; two tinyESC speed controllers that also supply 5 V to the radio; transmitter and receiver **not** included; a fail-safe device such as the tinyMixer may be needed for competition | $154.99 | `images/products/viper-kit.jpg` | [[RobotShop](https://robotshop.com/en/fingertech-viper-combat-robot-kit-v2.html)](https://robotshop.com/en/fingertech-viper-combat-robot-kit-v2.html) |
| 2 | **FingerTech tinyMixer** | Mixer / fail-safe | Mixed (single-stick) or no-mix (tank) mode; invert function to drive upside down; radio fail-safe so the robot stops if signal is lost | $16.22 | `images/products/tinymixer.jpg` | [[Palm Beach Bots](https://palmbeachbots.com/products/fingertech-tinymixer)](https://palmbeachbots.com/products/fingertech-tinymixer) |
| 3 | **Turnigy T6A / FlySky CT6B 6-channel radio** | Transmitter + receiver | 2.4 GHz AFHDS protocol; 3 programmable mixes; mixing pre-programmed on channels 1 and 2 for single-stick driving; outputs go to "off" on signal loss | not listed | `images/products/t6a.jpg` | [[Palm Beach Bots](https://palmbeachbots.com/products/t6a-2-4ghz-6-channel-transmitter)](https://palmbeachbots.com/products/t6a-2-4ghz-6-channel-transmitter) |
| 4 | **RadioLink T8FB 8-channel radio with R8EF receiver** | Transmitter + receiver | 2.4 GHz, 8 channels; recommended with the Viper kit | $66.54 | `images/products/t8fb.jpg` | [[RobotShop](https://robotshop.com/en/fingertech-viper-combat-robot-kit-v2.html)](https://robotshop.com/en/fingertech-viper-combat-robot-kit-v2.html) |
| 5 | **RadioLink RC6GS V3 + R7FG** | Transmitter + receiver | 7 programmable channels, dual-motor mixing, up to 600 m stable control distance; 32-bit ARM Cortex M0 receiver; battery voltage telemetry up to 14S | not listed | `images/products/rc6gs.jpg` | [[RobotShop](https://www.robotshop.com/products/radiolink-24ghz-rc6gs-transmitter-r7fg-receiver)](https://www.robotshop.com/products/radiolink-24ghz-rc6gs-transmitter-r7fg-receiver) |
| 6 | **DumboRC X4 + X6F** | Transmitter + receiver | 4 channels, 2.4 GHz FHSS, 3 ms response, fail-safe, low-voltage alarm, mixed mode; control distance up to about 500 m (listings state 400-500 m) | $71.98 | `images/products/dumborc.jpg` | [[Newegg Business](https://www.neweggbusiness.com/p/9B-382-00E2-000F2)](https://www.neweggbusiness.com/p/9B-382-00E2-000F2) |
| 7 | **Generic 2207 2450 KV brushless motor** | Weapon/drive motor (antweight) | Used in a 2 lb antweight student design | $18 | `images/products/2207-motor.jpg` | [[UIUC ECE 445 proposal](https://courses.grainger.illinois.edu/ece445/getfile.asp?id=25367)](https://courses.grainger.illinois.edu/ece445/getfile.asp?id=25367) |
| 8 | **Generic 35 A brushless ESC** | Speed controller | Matched to the 2207 motor in the same design | $22 | `images/products/35a-esc.jpg` | [[UIUC ECE 445 proposal](https://courses.grainger.illinois.edu/ece445/getfile.asp?id=25367)](https://courses.grainger.illinois.edu/ece445/getfile.asp?id=25367) |
| 9 | **Prop Drive v2 4248 650 KV outrunner** | Weapon motor (larger robots) | Max current 70 A, max voltage 19 V, about 1295 W, 5 mm shaft; suits an 80 A ESC and a 4S-5S LiPo | not listed | `images/products/4248-motor.jpg` | [[Lafayette student project](https://sites.lafayette.edu/enginyte-for-responders/?p=376)](https://sites.lafayette.edu/enginyte-for-responders/?p=376) |
| 10 | **Tattu 4S 850 mAh 75C LiPo** | Battery | 14.8 V nominal, about 63.75 A peak; used in a 1 lb antweight design | not listed | `images/products/tattu-4s.jpg` | [[UIUC ECE 445 report](https://courses.physics.illinois.edu/ece445/getfile.asp?id=24767)](https://courses.physics.illinois.edu/ece445/getfile.asp?id=24767) |
| 11 | **Turnigy 5000 mAh 3S 30C LiPo** | Battery | 11.1 V, 5000 mAh; used in a 30 lb capstone robot | not listed | `images/products/turnigy-3s.jpg` | [[LSU capstone poster](https://lapop.lsu.edu/eng/mie/undergraduate/mechanicalengineering/capstone/2017Posters/P_17.pdf)](https://lapop.lsu.edu/eng/mie/undergraduate/mechanicalengineering/capstone/2017Posters/P_17.pdf) |
| 12 | **HEXBUG BattleBots Rivals: Bite Force** | R/C toy replica | Vertical spinner with independently hinged wedgelets; drives upside down; removable parts simulate damage | not listed | `images/products/hexbug-bite-force.jpg` | [[BattleBots Wiki](https://battlebots.fandom.com/wiki/Bite_Force/HEXBUG)](https://battlebots.fandom.com/wiki/Bite_Force/HEXBUG) |
