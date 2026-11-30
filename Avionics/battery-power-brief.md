#  Battery & Power Brief (Avionics)
30 Nov 2026 · @Mubarak

**Status:** proposal, waiting on team review · **Last updated:** 30 Nov 2026
**Rules we're following:** UKSEDS NRC 2026-27 Requirements Spec (V02). Codes like `ESS-002` are the requirement numbers in that spec.

---

## The short version (I'll provide the longer version later this week)

We're using **two batteries**:

| | What to buy | What it powers | Weight | Will it last? |
|---|---|---|---|---|
| **Big battery** | 1x **LG MJ1 18650** cell (3500 mAh) | The customer's payload (5 V) + our flight computer / rideshare board (3.3 V) | ~49 g | Yes, about **70 min** vs the **45 min** we need (1.55x) |
| **Small battery** | 1x **1S 300 mAh LiPo** | **Only** the recovery altimeter (the thing that pops the parachute) | ~7 g | Yes, about 3.7x what it needs |

- **Both batteries plus regulators come to about 58 g.**
- **For the parachute,** a store-bought altimeter that uses air pressure to spot apogee does the main job. The motor's own ejection charge is the backup.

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

| Stage | How long | Current | Charge used |
|---|---|---|---|
| Waiting before the pad (worst case) | 60 min | 50 mA | 0.050 Ah |
| On the pad | 15 min | 50 mA | 0.013 Ah |
| Flight + beeping out the altitude | 13 min | 50 mA | 0.011 Ah |
| Firing the e-match (tiny igniter for the charge) | under 1 s | 1-3 A spike | basically nothing |
| **Total vs 0.27 Ah available** | | | **0.074 Ah, about 3.7x spare** |

---

## ⚠️ I got a "OEM warning" on the bare 18650 cells: is it a problem?

**No, as long as we handle it properly.** Lots of UK shops say "for OEM pack use only". That just means the bare cell has **no built-in safety circuit** and is meant to go inside a properly built pack, which is basically what we're building. To do that safely:

1. **Use a proper holder or spot-welded tabs.** Never solder straight onto the cell; the heat damages it. The Keystone 1043 holder (link below) is fine, but strap or glue the cell in so it can't pop out under launch loads.
2. **Put a fuse (~5 A) right after the battery,** so a short circuit blows the fuse instead of cooking the cell.
3. **Charge it outside the rocket** in a proper Li-ion charger (Nitecore/XTAR-style smart charger). Never charge it inside the rocket.
4. **Don't run it flat.** Stop at about 3.0 V. Our regulator plan and voltage logging cover this.

**Alternative:** buy a **protected** 18650 (it has the safety circuit built in), e.g. the Keeppower or XTAR protected 3500 mAh below. We need to watch out for two things:
- **The safety circuit must allow at least 6-8 A.** Last year's pack cut off at 2.2 A, which caused their brownout. Both listings say 10 A max, but neither gives the exact cut-off figure.
- **Protected cells are a bit longer (~69 mm)**, so we got to check if the holder fits.

---

## Lessons from last year (so we don't repeat them)

| What went wrong | Why | What we're doing instead |
|---|---|---|
| Rideshare board reset and logged **no flight data** | One small battery (2.2 A max) ran everything at ~1.56 A, with no spare power and no capacitors to smooth spikes. SD writes and display refreshes dropped the voltage and reset the board. | A cell rated 10 A for ~4 A peak use, separate regulators, capacitors on every rail, and firmware that copes with spikes |
| **Parachute never opened**, rocket came in ballistic | The altimeter waited for a "freefall" reading on its accelerometer. The rocket tipped sideways at the top, so that reading never came. | An altimeter that uses **air pressure** (works whatever angle the rocket is at) **plus** the motor ejection charge as backup |
| Flew on a **different motor** than planned | Their motor was taken on the day | Pressure-based deployment doesn't care which motor flies. We can Re-check the backup delay on the day. |

---

## Wiring rules (the anti-brownout checklist)

1. **Plenty of spare current.** We need ~4 A at worst and the MJ1 can give 10 A.
2. **"Star" wiring:** battery → switch → **two separate fused branches**.
   - One branch goes to the **5 V regulator** for the customer payload's female XT30 (`CPD-001`, `CPD-004`). It must give ≥2 A even when the battery is low (3.0 V).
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
- **The altimeter needs an outside disarm switch** and stays off until the rocket is on the pad (`RRS-008`).
- **Switches mustn't flip** under launch or parachute loads (`ESS-003`).
- **Small air holes** are needed in the altimeter bay and the customer bay so the pressure sensors work (`CPD-010`).

---

## 🛒 Where to buy (checked 30 Nov 2026)

Stock changes all the time, so ** we need to check again before ordering**. Prices include VAT unless noted.

| Item | Main link | Price / stock | Backup option |
|---|---|---|---|
| **Big battery:** LG MJ1 18650, unprotected (get 2, one spare) | [HobbyRC](https://www.hobbyrc.co.uk/lg-mj1-3500mah-10a-18650-cell) | £7.75, **in stock**, 49 g | [Unmanned Tech 2-pack](https://www.unmannedtechshop.co.uk/products/mj1-3500mah-18650-battery-2pc) £9.99 (sold out); [NKON](https://www.nkon.nl/en/inr18650-mj1.html) (NL, sold out) |
| **Big battery, protected version** (if you'd rather) | [Keeppower 18650 3500 protected, NKON](https://nkon.nl/en/keeppower-18650-3500-li-ion-flat-top.html) | €9.75, **in stock**, 49.3 g, 69.1 mm long | [XTAR 18650 3500 protected 10 A, NKON](https://nkon.nl/en/xtar-18650-3500-protected-10a.html) €13.95, **in stock**, 51 g |
| **Backup cell choice:** Molicel P28A | [Unmanned Tech](https://www.unmannedtechshop.co.uk/products/molicel-inr18650-p28a-18650-battery-2800mah-35a) | £3.99, sold out | [NKON](https://www.nkon.nl/en/rechargeable/li-ion/18650-size/molicel-inr18650-p28a-2800mah-35a.html) |
| **18650 holder** | [Rapid: Keystone 1043](https://www.rapidonline.com/keystone-1043-battery-tray-1x-18650-secure-through-hole-compact-holder-09-6225) | ~£3.18, **in stock** (check VAT) | [Farnell: Keystone 1043P](https://uk.farnell.com/keystone/1043p/battery-holder-18650-th/dp/2673609) |
| **5 V regulator** (customer payload) | [Cool Components: Pololu S13V30F5](https://coolcomponents.co.uk/products/5v-step-up-step-down-voltage-regulator-s13v30f5) | £19.73, **in stock** (4 left) | [The Pi Hut](https://thepihut.com/products/pololu-5v-3a-step-up-step-down-voltage-regulator-s13v30f5) £16.50 (sold out); [RobotShop UK](https://uk.robotshop.com/products/5v-step-up-step-down-voltage-regulator-s13v30f5) |
| **3.3 V regulator** (our board) | Goes on our PCB design (a buck-boost chip rated ≥1 A) | — | — |
| **XT30 connectors** (we supply the female) | [Overlander XT30U pair](https://overlander.co.uk/xt30u-connectors-1-pair.html) | £1.09, **in stock** | [Unmanned Tech XT30U 10-pack](https://www.unmannedtechshop.co.uk/products/xt30u-connectors-pack-of-10) |
| **Small battery:** 1S 300 mAh 30C LiPo, JST-PH 2.0 (get 2-3) | [Unmanned Tech 300 mAh 1S](https://www.unmannedtechshop.co.uk/products/300mah-1s-hv-30c-lipo-battery-for-moblite6-and-mobula-6) | £2.95, 6.5 g, sold out | [RobotShop UK: iFlight 300 mAh 1S (5-pack)](https://uk.robotshop.com/products/iflight-fullsend-1s-hv-300mah-40c-lipo-batteray-ph20-5pcs-pack) (stock not checked); [Overlander 1000 mAh 1S](https://overlander.co.uk/lipo-batteries/1000mah-3-7v-1s-25c-lipo-battery.html) £4.58 (heavier, 28.5 g) |

**Note on the small LiPos:** "HV" packs charge to 4.35 V. Either charge them to a normal 4.2 V, or check the altimeter is fine with 4.35 V.

### Recovery altimeter: options and stock

It **must sense apogee with air pressure (barometric)**, not by waiting for freefall like last year's.

| Altimeter | Senses apogee by | Price / stock | Notes |
|---|---|---|---|
| **Altus Metrum EasyMini** ⭐ | **Air pressure (confirmed)** | ~£95 at [modelrockets.co.uk](https://modelrockets.co.uk/no/ukroc-26-2026-no/altimeters-for-ukroc-no/easymini-barometer-opptak-dobbel-distribusjon-h%C3%B8ydem%C3%A5ler-altus-metrum), **out of stock**. Also sold direct from the maker's US shop: [shop.gag.com](https://shop.gag.com) (import fees apply). | 6.5 g, runs on 3.7-12 V, logs the flight. Our first choice. |
| **Missile Works RRC3+** | **Air pressure (confirmed)** | $74.95 at [LOC Precision](https://locprecision.com/products/missile-works-rrc3) (US), **sold out** | ~14 g, works best on 9 V (3.5-10 V). Good backup choice. |
| **Eggtimer Apogee** | Not stated on the listings. **Ask Eggtimer or check the manual first.** | ~£35.95 at [modelrockets.co.uk](https://modelrockets.co.uk/electronics-and-payloads/dual-deployment/eggtimer-apogee-deployment-controller-ready-soldered), **in stock**; $44.49 at [Contrail Rockets](https://contrailrockets.com/product/eggtimer-apogee-altimeter) (US) | Cheapest; fires e-matches; runs on 1S LiPo; built-in screw switch |

❌ **Don't buy these for recovery:**
- **Nano V1:** in stock, but it's only a data logger and can't fire a charge.
- **Mercury V1 / Mercury PLUS:** last year's failure used this family. Only use it if you confirm it detects apogee by air pressure.

**When will things be back in stock?** I can't tell from the shop pages, as none of them give a restock date. Things often come back within a few weeks, but there's no guarantee for January. **Best move: email modelrockets.co.uk now** and ask about EasyMini restock dates or backorders. If the answer is "not before January", order the EasyMini direct from the US shop, or confirm the Eggtimer Apogee uses a pressure sensor and get that. Order early either way, because we also have to **test** it before launch (`RRS-005`).

### Backup parachute deployment (motor ejection)

- **Set the motor's delay to just after apogee** (1-2 s later than the simulated burnout-to-apogee time), so the altimeter fires first and the motor charge backs it up.
- **The bay and shock cord must survive both charges going off.** That means eye bolts through bulkheads (`RRS-009`) and a Kevlar cord at least 5x the rocket length (`RRS-010`, `RRS-011`).
- **If they swap our motor on the day, re-check the delay.** Bring the delay tool and the OpenRocket file.

---

## Open questions for the team

- [ ] **Is the flight computer the same board as the rideshare PCB?** (Recommended: it's lighter and gives a better battery margin.)
- [ ] **Where does the flight computer go?** It needs to be in the same section as the big battery and the customer bay.
- [ ] **How much power does our board really use?** Measure it once it's built.
- [ ] **Which altimeter?** EasyMini if we can get it, otherwise the RRC3+, or the Eggtimer Apogee once its sensor is confirmed.
- [ ] **Which motor, and what delay options** does it have?

## Next steps (January)

1. **Order:**
   - MJ1 cells (×2) + holder + fuse
   - S13V30F5 regulator
   - XT30 pair
   - small LiPos
   - altimeter
   - a Li-ion charger
2. **Bench test the big battery.** With the cell at about 3.2 V, connect a 3.3 Ω / 10 W+ resistor to the 5 V output (it acts like the customer payload) and run our board at the same time, with SD, display and radio all busy. Watch on a scope that the 3.3 V line never drops below ~3.0 V. Then do a 60-minute run from a full charge.
3. **Test the altimeter** in a sealed jar or vacuum chamber with a test e-match or bulb (`RRS-005`).
4. **Agree with Structures** where the switch holes and air holes go.
