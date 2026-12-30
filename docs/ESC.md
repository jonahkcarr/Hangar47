---
icon: simple/markdown
---

# ESC Drone Design


## Requirements
- 5 inch propeller size (Common, easy to get parts/frames)
- Top speed > 60mph
- FPV (first person view) support
- Range > 2miles

## Part Selection
www.getfpv.com/motors/mini-quad-motors/vci-hobby-yuki-savage-2207-motor-2120kv.html
- Max current 45A (1080W @24V)
- In runner BLDC motor (magnets on inside)
- Not sure if wye or delta connected

https://www.getfpv.com/batteries/mini-quad-batteries/tattu-r-line-version-5-0-1400mah-6s1p150c-lipo-battery.html
- 1400mAh = 1.3A @1hour, 150C -> 210A (180A @4motors)
- 6S Battery: 25.2V (max) -> 22.2V (nom) -> 19.8V (min)

CSD18537NQ5A (POWER MOSFET)
- MOSFET NEEDS: 25.2V * 2 = 50.4V -> CHOOSE 60V
- MOSFET NEEDS: 45A max motor (other legs at 0V) -> CHOOSE 64A
- GATE-SOURCE VOLTAGE (+-20V MAX) -> CHOOSE 15V? (MAY HAVE TO LOWER)
- MOSFET BREAKDOWNN > 60V SHOULD BE FINE (NOT GETTING COLDER)
- Qg_slope = (12-9)/(8.6-6.3) = 3/2.3
- Qg @ 15V = 14 (nC @10V) + 5*(3/2.3) = 20nC
- Qg_max = 26nC (by taking datasheets +23% for max 18nC @10V)

DRV8300DRGE (3-PHASE HALF BRIDGE GATE DRIVE)
- VDD = 5-20V (Need step-down) -> choose 12V
- Source = flows out of pin
- Sink = flows into pin (1.5A)
- Vbst_uv = 4.5V (when supply falling)
- Bootstrap Voltage = 12-0.85(diode)-4.5 = 6.65V
- Total BST Q: Qg_max+(I_leakage_bst/fsw),leakage = 220uA
- Q_bst = 26nC + (220uA/24kHz) = 35nC
- C_bst > 35nC/6.65V = 35nF -> 100nF capacitor for ease
- Choose C_bst with 13V rating (since bias degrades voltage rating)
- Cgvdd > 10*C_bst = 10*100nF = 1uF

## Circuit Design
### SWITCHING MOSFETS

> tHIS IS A BLOCK QUOTE

- [ ]

---

| PIN NUMBER |               | BEMF SENSING | PWM CONTROLL |
|------------|---------------|--------------|--------------|
|     1      | NC (OSC32_IN) |              |              |
|     1      | NC (OSC32_IN) |              |              |

```
The following image shows the mosfet overshoot characteristics by modeling the transient respose. The rise and fall time is dictated by the DRV8300DRGE driver. For both the high and low gate drivers the rise time is 10ns(min) and the fall time is 5ns(min).The internal gate resistance is 5.5ohms. The Ciss gate capacitance is 1140pF. The internal drive resistance is 1.5 ohms. 
```
[Learn EMC Calculator Website](https://learnemc.com/ext/calculators/inductance/pul-ntraceplane.html)
```
The 30nH inducatance is the maximum trace inductance based on the folling calculations: 
6mil W, 39mil H (FR$ ur=1) = 80uH/m
35mm L (estimation based on other projects) = 28nH
Via (10mil hole, 20 mil pad, 20mil opening) = 1.33nH
Inductance = via inductance + trace inductance ~ 30nH
```
![LTSpice mosfet overshoot simulation](images\MOSFET_OVERSHOOT.png)

### 3 PHASE DRIVER

---
### MICROCONTROLLER & SENSING

---




