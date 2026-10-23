### Welcome to the Repo-10 wiki!

# Information regarding Battle Bots (Combat Robots)

A battle bot (combat robot) is a remote-controlled, armed and armoured machine that fights another robot inside a protected arena. A robot loses when it is immobilised, whether from damage, from being pushed where it cannot drive, or from being removed from the arena. If neither robot is disabled before the time limit, judges decide the winner. Source: [https://en.wikipedia.org/wiki/Robot_combat](https://en.wikipedia.org/wiki/Robot_combat)

---

## 1. Origins of battle bots

| Year | Event |
|------|-------|
| 1987 | Denver Mad Scientists Society holds the first *Critter Crunch* robot fight at MileHiCon, one of the oldest robot combat events. |
| 1991 | "Robot Battles" starts at DragonCon in Atlanta. |
| 1994 | **Marc Thorpe**, a San Francisco special-effects designer who worked on Star Wars films, organises the first **Robot Wars** competition. Four annual events follow until 1997. |
| 1997-98 | A legal dispute between Thorpe and his sponsor ends with the Robot Wars name licensed to a UK producer. The British TV series *Robot Wars* runs from 1998 to 2004. |
| 1999 | The American builders left behind form **BattleBots** (founders Greg Munson and Trey Roski). The first event is held in Long Beach, California. |
| 2000-2002 | BattleBots airs for five seasons on Comedy Central. |
| 2015 onward | BattleBots returns on ABC (2015-16), then Discovery Channel (2018-2023). Robot Wars returns to UK TV in 2016. |

Sources: [[Robot combat (Wikipedia)](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat), [[BattleBots (Wikipedia)](https://en.wikipedia.org/wiki/BattleBots)](https://en.wikipedia.org/wiki/BattleBots), [[Marc Thorpe (Wikipedia)](https://en.wikipedia.org/wiki/Marc_Thorpe)](https://en.wikipedia.org/wiki/Marc_Thorpe), [[The History of Robot Combat - SERVO Magazine](https://www.servomagazine.com/magazine/article/the_history_of_robot_combat_from_humble_beginnings)](https://www.servomagazine.com/magazine/article/the_history_of_robot_combat_from_humble_beginnings)

---

## 2. Battle bot competitions

### International
- **BattleBots (USA)**: televised, 250 lb heavyweight class, 3-minute matches inside the 48 ft x 48 ft steel-and-polycarbonate "BattleBox", with arena hazards. Judges score damage, aggression and control.
- **Robot Wars (UK)**: televised, with "house robots" and arena traps. The UK Fighting Robots Association (FRA) governs events in the UK and Europe.
- **NHRL (National Havoc Robot League, USA)**: described by Wikipedia as the largest robot combat league in the world, hosting 3 lb, 12 lb and 30 lb classes.
- **SPARC** is the North American rules body used by many university clubs. **RoboGames** is another long-running multi-event competition.

### India
- **Robowars at Techfest, IIT Bombay**: India's largest robot combat competition. An 8 kg class was introduced in 2020, and the December 2025 edition had 8 kg, 15 kg and 30 kg categories.
- **Techkriti (IIT Kanpur)** also runs Robowars; its 2024 edition had 8 kg and 15 kg categories.
- Other IIT/NIT festivals run similar events. Always check each event's own rulebook for weight limits, voltage limits and weapon rules.

Sources: [[BattleBots (Wikipedia)](https://en.wikipedia.org/wiki/BattleBots)](https://en.wikipedia.org/wiki/BattleBots), [[Robot combat (Wikipedia)](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat), [[SJEC at Techfest 2020](https://sjec.ac.in/department/mechanical/activity/team-sjec-wins-championship-at-international-robowars-event-at-iit-bombay)](https://sjec.ac.in/department/mechanical/activity/team-sjec-wins-championship-at-international-robowars-event-at-iit-bombay), [[RCPIT at Techfest 2025](https://www.rcpit.ac.in/departmental_achievement/detail/212)](https://www.rcpit.ac.in/departmental_achievement/detail/212), [[KJSCE at Techkriti 2024](https://kjsce.somaiya.edu/en/view-announcement/585)](https://kjsce.somaiya.edu/en/view-announcement/585)

### Weight classes (SPARC / FRA)

| Class | SPARC limit | FRA limit |
|-------|-------------|-----------|
| Antweight | 1 lb (454 g) | 150 g |
| **Beetleweight** | **3 lb (1.36 kg)** | 1.5 kg |
| Hobbyweight | 12 lb (5.4 kg) | n/a |
| Featherweight | 30 lb (13.6 kg) | 13.6 kg |
| Heavyweight | 220 lb (100 kg) | 110 kg |

Indian college events usually name classes by weight (8 kg, 15 kg, 30 kg) instead of these names. A 1.36 kg robot is a *beetleweight* in SPARC terms.

Sources: [[SPARC Tournament Procedures v1.1](https://www.sparc.tools/SPARC_Tournament_Procedures_v1.1.pdf)](https://www.sparc.tools/SPARC_Tournament_Procedures_v1.1.pdf), [[Robot combat (Wikipedia)](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat)

---

## 3. How are battle bots remote controlled?

Most combat robots are driven like a radio-controlled car. They have no autonomy.

1. The driver uses a **2.4 GHz hobby transmitter**. These use frequency-hopping (FHSS) so that many robots can run at the same time.
2. A **receiver** on the robot converts the radio signal into servo-style PWM signals, one per channel.
3. Each channel goes to an **ESC (electronic speed controller)**, which sets motor speed and direction. There is one ESC per drive motor and one for the weapon.
4. **Mixing**: the transmitter or a small mixer board combines the throttle stick and the steering stick into left and right motor commands, so the robot can be driven with one thumb and the other thumb can control the weapon. Radios with "elevon/delta" mixing or a separate mixer such as the FingerTech tinyMixer are common.
5. **Failsafe**: almost every combat event requires a robot to stop moving and shut down its weapon when radio contact is lost, so the receiver and ESC must be set up to do this.
6. **Kill switch**: a physical master switch, reachable from outside the robot without changing its orientation, cuts battery power.

Sources: [[Combat robot radio systems - Run Amok](https://runamok.tech/RunAmok/radio_func.html)](https://runamok.tech/RunAmok/radio_func.html), [[FingerTech tinyMixer](https://palmbeachbots.com/products/fingertech-tinymixer)](https://palmbeachbots.com/products/fingertech-tinymixer), [[Making your first combat robot - Duke wiki](https://combatrobotics.wiki.duke.edu/index.php/Making_your_first_combat_robot)](https://combatrobotics.wiki.duke.edu/index.php/Making_your_first_combat_robot), [[2.4 GHz FHSS radio example](https://www.der-getriebedoktor.de/en/absima-2000013-10-channel-radio-cr10p-2.4ghz-incl.-receiver)](https://www.der-getriebedoktor.de/en/absima-2000013-10-channel-radio-cr10p-2.4ghz-incl.-receiver)

---

## 4. X-Y plane movement of battle bots

Most battle bots use a **differential (tank) drive**: a left wheel set and a right wheel set, each driven independently. The arena floor is the x-y plane, and the robot's pose is (x, y, θ).

<img width="780" height="386" alt="image" src="https://github.com/user-attachments/assets/ac4d69c7-25e3-4601-be43-82e8e5aa91c1" />


- **Forward / reverse**: both sides at the same speed.
- **Pivot turn**: sides run in opposite directions, so the robot spins about its centre.
- **Arc turn**: one side faster than the other.
- **Kinematics**: v = (vR + vL) / 2, ω = (vR - vL) / L, then x' = v cos θ, y' = v sin θ, θ' = ω.
- A differential-drive robot cannot slide sideways. Robots with **mecanum wheels** can move in any direction without turning; this has been used in combat (for example Shatter! on BattleBots), but it is rare.
- Other locomotion types that appear in combat: tank treads, walkers, and gyroscopic or "melty-brain" drives.
- **Driving inverted**: many robots are built so that they can still drive upside down (large wheels sticking above and below the chassis). A common trick is a mixer "invert" switch that swaps forward and back so the controls still feel right.

Sources: [[Robot combat - locomotion (Wikipedia)](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat), [[FingerTech tinyMixer](https://palmbeachbots.com/products/fingertech-tinymixer)](https://palmbeachbots.com/products/fingertech-tinymixer), [[Differential wheeled robot (Wikipedia)](https://en.wikipedia.org/wiki/Differential_wheeled_robot)](https://en.wikipedia.org/wiki/Differential_wheeled_robot)

---

## 5. Safety, rules and design lessons

- **Arena**: steel and polycarbonate, with a bulletproof screen between the robots and spectators.
- **Prohibited weapons** usually include radio jamming, high-voltage discharge, liquids, explosives, and un-tethered projectiles.
- **Failsafe and kill switch** are mandatory in almost every event.
- **LiPo handling**: charge in a safety bag, never leave unattended, protect from punctures.
- **Weapons**: spinning weapons store large energy (E = ½ I ω²), so test only in a safe enclosure. Never run a weapon with people nearby.
- **Design lesson from builders**: your machine will not be the same shape after combat, so design for damage and repair, and protect the wiring and the switch.
- Always read the **rulebook of the specific event** (weight, voltage, weapon, safety) before finalising the design.

<img width="732" height="368" alt="image" src="https://github.com/user-attachments/assets/69971295-e38d-41d4-8465-9198db48a694" />

Sources: [[Robot combat (Wikipedia)](https://en.wikipedia.org/wiki/Robot_combat)](https://en.wikipedia.org/wiki/Robot_combat), [[STEM.org.uk guide](https://stem.org.uk/system/files/elibrary-resources/2019/07/How%20to%20build%20a%20combat%20robot%20V1.2.pdf)](https://stem.org.uk/system/files/elibrary-resources/2019/07/How%20to%20build%20a%20combat%20robot%20V1.2.pdf), [[Run Amok radio guide](https://runamok.tech/RunAmok/radio_func.html)](https://runamok.tech/RunAmok/radio_func.html)

---

## 6. Summary of findings for our project

| Question | Finding |
|----------|---------|
| Best control method? | 2.4 GHz radio with mixing and failsafe; one ESC per motor |
| Most effective weapon families? | Vertical spinners (most successful on BattleBots), horizontal spinners (largest reach), drums (fast spin-up) |
| Key electronics | Brushless motors + ESCs, LiPo battery, receiver, kill switch, power distribution |
| Key materials | Aluminium frame, AR500/S7 weapon, UHMW/TPU armour, titanium where weight allows |
| Design goals for our bot | Invertible or self-righting, low centre of gravity, protected wiring, accessible kill switch |

*Weight classes, rules and prices change between events; check the current rulebook for the competition you target.*