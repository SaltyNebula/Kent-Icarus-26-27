#  Battery & Power Brief (Avionics)
30 Nov 2026 · @Mubarak

**Status:** proposal, waiting on team review · **Last updated:** 30 Nov 2026
**Rules we're following:** UKSEDS NRC 2026-27 Requirements Spec (V02). Codes like `ESS-002` are the requirement numbers in that spec.

---

## The short version (I'll provide the longer version later this week)

We're using **two batteries**:

| | What to buy | What it powers | Weight | Will it last? |
|---|---|---|---|---|
| **Big battery** | 1x **3500 mAh 18650** cell with welded tabs (LG MJ1 or BAK 35E) | The customer's payload (5 V) + our flight computer / rideshare board (3.3 V) | ~48-49 g | Yes, about **70 min** vs the **45 min** we need (1.55x) |
| **Small battery** | 1x **1S 150 mAh LiPo** (JST-PH) | **Only** the recovery altimeter, an **Eggtimer Apogee** (the thing that pops the parachute) | ~4 g | Yes, way more than enough (about 18x) |

- **Both batteries plus regulators come to about 55 g.**
- **For the parachute,** the Eggtimer Apogee (shop-bought, uses air pressure to spot apogee) does the main job. The motor's own ejection charge is the backup.

---

## Why two, and why split like that?

- **The rules say recovery must have its own separate battery and wiring, not even sharing a ground wire** (`ESS-003`, `RRS-006`). So the small battery does recovery and nothing else.
- **The parachute has to be fired by a shop-bought altimeter, not one we build** (`RRS-004`). We can still fly our own flight computer as long as it isn't connected to recovery. That's why it goes on the big battery with the customer payload.
- That's also why last year's "one battery for everything" isn't allowed any more.

---

## ⚡ Power budget (big battery)

This is the bit that checks the battery lasts long enough.

**Assumptions:**
- The customer payload uses 7.5 W.
- Our board uses about 1 W.
- The regulators waste about 10%.
- The flight itself takes about 3 minutes.
- An MJ1 gives about 11 Wh of usable energy.

| Stage | How long | Power | Energy used |
|---|---|---|---|
| Sitting on the pad | 15 min | 8.5 W | 2.36 Wh |
| Flight | 3 min | 8.5 W | 0.47 Wh |
| After landing, until switched off | 27 min | 8.5 W | 4.25 Wh |
| **Total (rule `CPD-002`: power the payload for 45 min)** | **45 min** | | **7.08 Wh** |
| **What the MJ1 has** | | | **11 Wh, so we have 1.55x what we need (~70 min)** |

**What if things change?**

| Setup | Total power | Energy needed | MJ1 | Molicel P28A (backup choice) |
|---|---|---|---|---|
| Flight computer and rideshare are **one board** (recommended) | 8.5 W | 7.08 Wh | ✅ 1.55x | ✅ 1.36x |
| **Two separate boards** (1 W each) | 9.5 W | 7.92 Wh | ✅ 1.39x | ⚠️ 1.21x |
| Both boards turn out power hungry (0.5 A each) | 10.8 W | 9.0 Wh | ⚠️ 1.22x | ❌ too tight |
| **No outside switch** (rocket stays on 1 extra hour before the pad, `ESS-001`) | 8.5 W | 16.5 Wh | ❌ fails | ❌ fails |

**Main takeaway: the big battery needs a switch you can reach from outside the rocket** (`ESS-002`). Otherwise it has to stay on for an extra hour, and one cell isn't enough.

## ⚡ Power budget (small battery)

The Eggtimer Apogee's user guide says it draws **about 5 mA** while running.

| Stage | How long | Current | Charge used |
|---|---|---|---|
| Waiting before the pad (worst case) | 60 min | 5 mA | 5.0 mAh |
| On the pad | 15 min | 5 mA | 1.3 mAh |
| Flight + beeping out the altitude | 13 min | 5 mA | 1.1 mAh |
| Firing the e-match (tiny igniter for the charge) | under 1 s | 1-3 A spike | basically nothing |
| **Total vs ~135 mAh usable (150 mAh pack)** | | | **~7.4 mAh, about 18x spare** |

So capacity isn't the issue for this battery. What matters is **correct voltage and polarity** (see the altimeter section).

---

## ⚠️ "OEM warning" on bare 18650 cells

It's fine. It just means the cell has no built-in safety circuit, so **we** add the safety bits:
- **Tabs, not solder:** buy it with welded nickel tabs and solder only to the tabs.
- **Fuse (~5 A)** right at the + tab.
- **Charge outside the rocket** on a proper Li-ion charger.
- **Don't run it below ~3.0 V.**

**Or:** a protected 18650 has the safety circuit built in. Its cut-off must be at least 6-8 A, and it's ~69 mm long, so we need to check if it fits the cradle.

## 🔩 Mounting the big battery

- **Round cells are allowed.** The NRC spec has no rule on battery shape or chemistry. The rules that matter are "nothing can move under launch/parachute loads" (`ESS-003`) and the outside switch (`ESS-002`). The spec also says to follow the UKRA Safety Code (`ARY-002`), so i guess it's worth a quick check there too.
- **Size:** about **18 mm × 65 mm**, ~48 g.
- **No spring or snap-in holders.** Launch G squashes the spring, and the cell loses contact for a split second, which causes a brownout.
- **3D-printed cradle** on the avionics sled, with 2 zip ties over a thin foam/rubber pad (or epoxy).
- **Tape or heatshrink over the tabs,** and zip-tie the wires so a tug can't rip a tab off.

---

## Lessons from last year (so we don't repeat them)

| What went wrong | Why | What we're doing instead |
|---|---|---|
| Rideshare board reset and logged **no flight data** | One small battery (2.2 A max) ran everything at ~1.56 A, with no spare power and no capacitors to smooth spikes. SD writes and display refreshes dropped the voltage and reset the board. | A cell rated 10 A for ~4 A peak use, separate regulators, capacitors on every rail, and firmware that copes with spikes |
| **Parachute never opened**, rocket came in ballistic | The altimeter waited for a "freefall" reading on its accelerometer. The rocket tipped sideways at the top, so that reading never came. | An altimeter that uses **air pressure** (works whatever angle the rocket is at) **plus** the motor ejection charge as backup |
| Flew on a **different motor** than planned | Their motor was taken on the day | Pressure-based deployment doesn't care which motor flies. We can re-check the backup delay on the day. |

---

## Wiring rules (the anti-brownout checklist)

1. **Plenty of spare current.** We need ~4 A at worst and the MJ1 can give 10 A.
2. **"Star" wiring:** battery → switch → **two separate fused branches**.
   - One goes to the **5 V regulator** for the customer payload's female XT30 (`CPD-001`, `CPD-004`). It must give ≥2 A even when the battery is low (3.0 V).
   - The other goes to a **3.3 V regulator** on our board.
   - Don't power our board off the 5 V line.
3. **Use switching regulators only, not "LDO"/linear ones.** Linear regulators waste power and stop working once the battery dips. That was part of last year's problem.
4. **Capacitors (little energy buffers) on every power line,** to cover short spikes:

   | Where | What |
   |---|---|
   | Input of each regulator | 100-220 µF (low-ESR) + 10 µF ceramic |
   | 5 V at the XT30 | 220-470 µF + 10 µF |
   | 3.3 V main | 100-220 µF + 10 µF |
   | Next to the SD card | 47-100 µF + 1 µF + 100 nF |
   | Next to the display / radio | 47-100 µF + 100 nF |
   | Every chip | 100 nF |

   Glue them down so vibration doesn't snap them off (`ESS-003`).
5. **Firmware habits:**
   - Start logging **before** arming.
   - Write to the SD card in chunks.
   - Don't refresh the display mid-flight. We only need the apogee shown after landing (`RPD-004`).
   - Turn on the brownout and watchdog features, and log the battery voltage and the reason for any reset.
6. **Wiring:**
   - Multi-strand silicone wire only (`ESS-003`).
   - Keep the big battery **in the same section** as what it powers, and never run wires across a joint that separates when the parachute comes out.

## Switches & holes

- **The big battery switch must be reachable from outside** (`ESS-002`, arm within 5 min).
- **The altimeter needs an outside disarm switch** and stays off until the rocket is on the pad (`RRS-008`). The Eggtimer Apogee's **built-in screw switch** does this if there's an access hole in the body tube.
- **Switches mustn't flip** under launch or parachute loads (`ESS-003`).
- **Small air holes** are needed in the altimeter bay and the customer bay so the pressure sensors work (`CPD-010`).
  - **Altimeter bay:** the Eggtimer guide's rule of thumb is one 1/4" hole per 100 sq in of bay volume. If the screw-switch access hole goes into that bay, it already counts.
  - **Placement:** don't put the sensor right opposite a hole.

---

## Recovery altimeter: Eggtimer Apogee ✅

**This is our pick.** Its user guide confirms it **uses a barometric pressure sensor** to find apogee, and it's "mach immune", so deployment is blocked until the rocket slows near apogee. It's also the cheapest option and **in stock in the UK**.

What the guide says we need to get right:
- **Battery: 1S LiPo only, never above 4.2 V.** No 2S, no 9 V, and **no "HV" LiPos** (they charge to 4.35 V). Any of those can permanently damage it.
- **Connector: on-board JST-PH, designed around the SparkFun 110 mAh battery.** Some brands (notably E-Flite) wire JST-PH **backwards**, which kills the board. **Check polarity with a multimeter before plugging in:** red/+ must go to the "+" pad.
- **Charger: match it to the battery.** Charge at **≤1C** (150 mA max for a 150 mAh pack). The guide recommends the **Adafruit #1304 / #1905** (100 mA) or **SparkFun PRT-14380** chargers.
- **Mounting: use 4 small screws (#4) with nylon washers, not double-sided tape.** Tape can come loose under G and from the torque of turning the screw switch.
- **Size and weight:** 1.75" × 0.9" (~44 × 23 mm), about 5 g.
- **One deployment event (apogee only).** That's fine at 2000 ft, since dual deploy is only required above 3000 ft (`MIS-002`).

**Backups if it sells out:**
- **Altus Metrum EasyMini:** barometric, confirmed. Out of stock in the UK; sold by the maker in the US at [shop.gag.com](https://shop.gag.com).
- **Missile Works RRC3+:** barometric, confirmed. Sold out at [LOC Precision](https://locprecision.com/products/missile-works-rrc3).

❌ **Don't buy for recovery:**
- **Nano V1:** a logger only, it can't fire a charge.
- **Mercury V1 / PLUS:** last year's freefall-trigger family.

### Backup parachute deployment (motor ejection)

- **Set the motor's delay to just after apogee** (1-2 s later than the simulated burnout-to-apogee time), so the altimeter fires first and the motor charge backs it up.
- **The bay and shock cord must survive both charges going off.** That means eye bolts through bulkheads (`RRS-009`) and a Kevlar cord at least 5x the rocket length (`RRS-010`, `RRS-011`).
- **If they swap our motor on the day, re-check the delay.** Bring the delay tool and the OpenRocket file.

---

## 🛒 Where to buy (checked 30 Nov 2026)

Stock changes all the time, so **we need to check again before ordering**. Prices include VAT unless noted.

| Item | Main link | Price / stock | Backup option |
|---|---|---|---|
| **Big battery, with tabs** (get 2, one spare) | [NKON: BAK N18650CR-35E 3500 mAh, 10.5 A](https://eu.nkon.nl/bak-n18650cr-35e-3500mah-10-5a.html), ordered with solder tags ([how tags work](https://www.nkon.nl/en/tag-details)) | €2.25/cell + €5 tag fee, **in stock**, 48 g. Tags add ~1 week. | [LG MJ1 at NKON](https://www.nkon.nl/en/inr18650-mj1.html) with tags if back in stock; [HobbyRC LG MJ1](https://www.hobbyrc.co.uk/lg-mj1-3500mah-10a-18650-cell) £7.75, in stock, bare, only if someone can spot-weld tabs |
| **Big battery, protected version** (if you'd rather) | [Keeppower 18650 3500 protected, NKON](https://nkon.nl/en/keeppower-18650-3500-li-ion-flat-top.html) | €9.75, **in stock**, 49.3 g, 69.1 mm long | [XTAR 18650 3500 protected 10 A, NKON](https://nkon.nl/en/xtar-18650-3500-protected-10a.html) €13.95, **in stock**, 51 g |
| **Backup cell choice:** Molicel P28A | [Unmanned Tech](https://www.unmannedtechshop.co.uk/products/molicel-inr18650-p28a-18650-battery-2800mah-35a) | £3.99, sold out | [NKON](https://www.nkon.nl/en/rechargeable/li-ion/18650-size/molicel-inr18650-p28a-2800mah-35a.html) |
| **Cell mount** (no spring holders) | 3D-printed cradle + 2 zip ties + foam pad (or epoxy) | ~free | Kapton tape / heatshrink for the tabs |
| **Fuse at the + tab** | Inline mini blade fuse holder + 5 A fuse, or a PTC polyfuse | a few £ (Rapid, RS, Farnell) | — |
| **18650 charger** | Any smart Li-ion charger that takes 18650s (e.g. XTAR / Nitecore type) | — | Tabbed cells won't fit some chargers; ask NKON or check the charger's slot |
| **5 V regulator** (customer payload) | [Cool Components: Pololu S13V30F5](https://coolcomponents.co.uk/products/5v-step-up-step-down-voltage-regulator-s13v30f5) | £19.73, **in stock** (4 left) | [The Pi Hut](https://thepihut.com/products/pololu-5v-3a-step-up-step-down-voltage-regulator-s13v30f5) £16.50 (sold out); [RobotShop UK](https://uk.robotshop.com/products/5v-step-up-step-down-voltage-regulator-s13v30f5) |
| **3.3 V regulator** (our board) | Goes on our PCB design (a buck-boost chip rated ≥1 A) | — | — |
| **XT30 connectors** (we supply the female) | [Overlander XT30U pair](https://overlander.co.uk/xt30u-connectors-1-pair.html) | £1.09, **in stock** | [Unmanned Tech XT30U 10-pack](https://www.unmannedtechshop.co.uk/products/xt30u-connectors-pack-of-10) |
| **Altimeter** | [modelrockets.co.uk: Eggtimer Apogee, ready soldered](https://modelrockets.co.uk/electronics-and-payloads/dual-deployment/eggtimer-apogee-deployment-controller-ready-soldered) | ~£35.95, **in stock** | [Contrail Rockets](https://contrailrockets.com/product/eggtimer-apogee-altimeter) $44.49 (US, in stock) |
| **Small battery** (get 2-3): 1S 150 mAh LiPo, JST-PH | [The Pi Hut 150 mAh 3.7 V LiPo](https://thepihut.com/products/150mah-3-7v-lipo-battery) | £5.50, **in stock**, standard 4.2 V LiPo with built-in protection | [SparkFun 110 mAh (the one Eggtimer designs around)](https://www.sparkfun.com/lithium-ion-battery-110mah.html) $7.53, US |
| **Small LiPo charger** | [The Pi Hut: Adafruit Micro Lipo v2 (#1304)](https://thepihut.com/products/adafruit-micro-lipo-usb-liion-lipoly-charger-v1) | £5.70, **in stock**, 100 mA (keep it on 100 mA, not 500 mA) | [The Pi Hut: SparkFun adjustable charger PRT-14380](https://thepihut.com/products/sparkfun-adjustable-lipo-charger) £12.80, in stock (set it to ≤150 mA first) |

**Notes:**
- **Small LiPo polarity:** the Pi Hut page says to check the device's polarity and swap the JST pins if needed. **Meter it before plugging it into the Eggtimer.**
- **Avoid HV packs for the Eggtimer.** That rules out the Unmanned Tech 300 mAh HV and the RobotShop iFlight HV pack, unless you only ever charge them to 4.2 V.
- **The RobotShop iFlight "due date" of 22/01/2027** is when RobotShop *expects to receive it* from their supplier. It's an estimate and could slip, and it ships to you after that. Fallback only.
- **Stock:** shops don't give restock dates. If something we need goes out of stock, email the shop and ask about back-orders.

---

## Open questions for the team

- [ ] **Is the flight computer the same board as the rideshare PCB?** (Recommended: it's lighter and gives a better battery margin.)
- [ ] **Where does the flight computer go?** It needs to be in the same section as the big battery and the customer bay.
- [ ] **How much power does our board really use?** Measure it once it's built.
- [ ] **Altimeter:** Eggtimer Apogee unless the team objects (barometric confirmed, cheap, in stock).
- [ ] **Which motor, and what delay options** does it have?

## Next steps (January)

1. **Order:**
   - 2 tabbed 18650 cells + fuse + 18650 charger
   - S13V30F5 regulator
   - XT30 pair
   - Eggtimer Apogee
   - 2-3 small 150 mAh LiPos + Adafruit charger
2. **Bench test the big battery.** With the cell at about 3.2 V, connect a 3.3 Ω / 10 W+ resistor to the 5 V output (it acts like the customer payload) and run our board at the same time, with SD, display and radio all busy. Watch on a scope that the 3.3 V line never drops below ~3.0 V. Then do a 60-minute run from a full charge.
3. **Test the altimeter** in a sealed jar or vacuum chamber with a test e-match or bulb (`RRS-005`). Check the small LiPo's polarity with a meter first.
4. **Agree with Structures** where the switch holes and air holes go.
