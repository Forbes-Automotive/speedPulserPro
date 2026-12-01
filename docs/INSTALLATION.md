# SpeedPulser Pro: Installation & Assembly Manual

The SpeedPulser Pro brings an analogue speedometer back to life without a mechanical cable, and can drive the tacho as well. It takes the vehicle speed from a gearbox hall sensor, a VR sensor, a Can2Cluster, the car's CAN bus or a GPS module, and spins a small motor on the back of the speedo at exactly the right speed for the needle. It can also read engine RPM (from a 12 V square wave or CAN) and send it to the tacho as a coil-style signal. This manual takes you from the box to a calibrated, working speedo and tacho: what's in the kit, how it goes together, every plug and pin, fitting to the cluster, wiring into the car, setup and calibration.

It covers the **ESP32-S3 board** with firmware **5.10**. Owners of the older ESP32 DevKit board: the fitting and most of the wiring are the same, and [Legacy board (ESP32 DevKit)](#legacy-board-esp32-devkit) covers what differs.

<!-- github-only -->
> [!TIP]
> A print-ready copy of this manual is in this folder: **[SpeedPulserPro-Installation-Manual.pdf](SpeedPulserPro-Installation-Manual.pdf)**. The full product README, with every setting explained, is [here](../README.md).
<!-- /github-only -->

## Contents

<!-- toc -->
- [Before You Start](#before-you-start)
  - [What's in the Box](#whats-in-the-box)
  - [Tools You'll Need](#tools-youll-need)
  - [The Order of Work](#the-order-of-work)
- [How It Goes Together](#how-it-goes-together)
- [Plugs & Pins](#plugs--pins)
  - [Power / RPM Out Plug (3-pin)](#power--rpm-out-plug-3-pin)
  - [Motor Plug (5-pin)](#motor-plug-5-pin)
  - [Inputs / CAN Plug (4-pin)](#inputs--can-plug-4-pin)
  - [VR Speed Sensor Plug (2-pin)](#vr-speed-sensor-plug-2-pin)
  - [GPS Plug (4-pin)](#gps-plug-4-pin)
  - [Speed Input Bias (Pull-Up / Pull-Down)](#speed-input-bias-pull-up--pull-down)
  - [CAN Termination (R-Term)](#can-termination-r-term)
  - [Leads and Plugs](#leads-and-plugs)
- [Wiring It In](#wiring-it-in)
  - [Good Practice](#good-practice)
  - [Connections](#connections)
  - [Hall Sensor Wiring (VW / Audi)](#hall-sensor-wiring-vw--audi)
  - [GPS](#gps)
- [Fitting the Drive Shaft](#fitting-the-drive-shaft)
- [Fitting to the Cluster](#fitting-to-the-cluster)
- [First Power-Up & Setup](#first-power-up--setup)
  - [Connect to the SpeedPulser Pro](#connect-to-the-speedpulser-pro)
  - [Setup, Card by Card](#setup-card-by-card)
  - [Speed from GPS](#speed-from-gps)
  - [Speed from CAN](#speed-from-can)
- [Calibration](#calibration)
  - [Speedo](#speedo)
  - [Tacho](#tacho)
  - [Legacy Board (ESP32 DevKit)](#legacy-board-esp32-devkit)
- [Final Checks](#final-checks)
- [Firmware Updates](#firmware-updates)
- [Troubleshooting](#troubleshooting)
- [Specifications](#specifications)
- [Support](#support)
- [Disclaimer](#disclaimer)
<!-- /toc -->

## Before You Start

### What's in the Box

![SpeedPulser Pro exploded view: lid, optional GPS module and its holder, ESP32-S3 PCB, base, M3 screw, motor, coupler, brass drive shaft, speedo housing and screws](../Images/exploded-view.png)

| Part | Notes |
|---|---|
| Control box | The S3 board in a printed lid and base, held together by one M3 × 6 screw into an insert at the lug |
| GPS window | GPS units: the module sits under the window in the lid, patch antenna facing up, in a printed holder. Units without GPS have a clip-in blanking cover |
| Motor in its speedo housing | Coupler already fitted to the motor shaft; the motor is held in the housing by 3 screws (M3.5 × 12) |
| Brass drive shaft | Square brass rod. **Not fitted when shipped**, and supplied long: you trim it to suit your cluster |
| Securing pins (2) | For housings that have cross holes in the flange |
| Spare coupler | The couplers are 3D printed, so a spare is included |
| Leads | 3-pin power / RPM out lead (black, white, red), 4-pin inputs / CAN lead and 2-pin VR lead (red / black). The motor's own lead plugs straight into the board |

**The motor** is a TY3816B 12 V outrunner with its own driver board on the back (37.4 mm can, 6 mm D shaft). Its five leads are red (+), white (feedback), yellow (direction), black (ground) and blue (PWM).

**GPS blanking cover** (units without GPS): push the cover in from the top until both hooks click; it sits flush with the lid. To remove it, put a small flat screwdriver into the notch at the edge of the window away from the SMA slot, slide it under the lip and lever it up.

### Tools You'll Need

- Screwdriver or key to suit the 3 motor housing screws
- Small hammer or mallet, for tapping the drive shaft home
- Fine-tooth saw or cutters and a file, to trim the drive shaft
- Wire strippers, solder or good crimp splices, heat-shrink, cable ties
- A multimeter (to find ignition 12 V and to check the signals)
- A phone or laptop with WiFi, for setup

### The Order of Work

1. Fit the drive shaft into the motor (bench).
2. Fit the motor housing onto the cluster (bench, cluster out of the car).
3. Run the wiring and plug in.
4. Power up, set up and calibrate the speedo (and the tacho) over WiFi.
5. Check, then refit the cluster.

You can do the calibration with the cluster on the bench (a 12 V supply and the motor fitted is all it needs) or in the car.

[![SpeedPulser Pro installation video (1:25): strip down, fit the drive shaft, refit, fit to the cluster, wire up, speed source and GPS, calibrate, tacho and RPM Test](../Images/installation-video-poster.png)](../Images/installation-video.mp4)

The installation video shows the whole job in about a minute and a half. The step pictures in this manual are taken from it.

## How It Goes Together

![SpeedPulser Pro coming together: control box with the optional GPS module, then the motor, coupler and drive shaft into the speedo housing](../Images/assembly.gif)

The SpeedPulser Pro is two parts joined by the motor's 5-pin lead:

- **The control box** holds the board: an ESP32-S3 module that reads the speed (hall, VR, CAN or GPS), works out the needle position and drives the motor. It sets the motor's supply voltage (the "rail") and reads back the motor's own speed through its feedback wire, so the needle holds steady across the whole dial. It also reads engine RPM and drives a coil-type tacho, and has a CAN transceiver for CAN speed and RPM. On GPS units the GPS module sits in the lid, under the window.
- **The motor unit** replaces the speedo cable. The motor sits in a printed housing that pushes onto the cluster's speedo spigot; a printed coupler on the motor shaft carries a square brass drive shaft into the speedo's drive, exactly where the cable's inner used to go.

The control box closes with a single M3 screw at the lug. You only need to open it to change the CAN termination jumper (see [CAN termination (r-term)](#can-termination-r-term)).

## Plugs & Pins

The S3 board has four plug-in connectors along one edge, all **JST XH (2.5 mm pitch)**. In order along the edge: the 4-pin **Inputs / CAN** plug, the 2-pin **VR** plug, the 5-pin **Motor** plug and the 3-pin **Power / RPM out** plug. A fifth XH connector, the 4-pin **GPS** plug, sits beside the ESP32 module.

### Power / RPM Out Plug (3-pin)

<p align="center"><img src="../Images/manual/plug-power.svg" width="440" alt="Power / RPM out plug, 3-pin JST XH: 1 RPM out to the tacho, 2 ground, 3 +12 V ignition"></p>

| Pin | Signal | Lead colour | Connect to |
|---|---|---|---|
| 1 | RPM out | Black | The tacho's signal input (coil-type tacho, e.g. VW Mk2). Leave it unconnected if you're not driving a tacho |
| 2 | Ground | White | Chassis / cluster ground |
| 3 | +12 V | Red | **Ignition-switched** 12 V |

Pin 1 is the end of the plug furthest from the motor plug; pin 3 (+12 V) is next to the motor plug. The S3 board has its own 4 A resettable fuse on the 12 V input, so an inline fuse isn't needed.

> [!NOTE]
> On the S3 board a **560 Ω resistor (R31)** is fitted in series with the RPM output. It can be removed if required.

> [!WARNING]
> On this plug **black is the RPM output, not ground**. It's a coil-style (high-voltage pulse) output: connect it only to the tacho's signal input, never to 12 V or ground. Go by the pin number, and check with a meter before you power up.

### Motor Plug (5-pin)

<p align="center"><img src="../Images/manual/plug-motor.svg" width="440" alt="Motor plug, 5-pin JST XH: 1 motor +, 2 feedback, 3 direction, 4 motor ground, 5 PWM"></p>

| Pin | Signal | Motor lead | What it does |
|---|---|---|---|
| 1 | Motor + | Red | The motor rail, set by the firmware (4.8 V up to the Maximum rail setting, 12 V at most) |
| 2 | Feedback (FG) | White | 5 pulses per motor revolution, read back for calibration and the feedback trim |
| 3 | Direction | Yellow | **Reverse motor direction** in setup flips it |
| 4 | Motor ground | Black | Motor ground |
| 5 | PWM | Blue | 10 kHz speed signal to the motor's driver |

The motor's own lead plugs straight into this connector. If it needs to be longer, extend it as described in [Leads and plugs](#leads-and-plugs).

### Inputs / CAN Plug (4-pin)

<p align="center"><img src="../Images/manual/plug-inputs.svg" width="440" alt="Inputs / CAN plug, 4-pin JST XH: 1 CAN L, 2 CAN H, 3 speed in, 4 RPM in"></p>

| Pin | Signal | Connect to |
|---|---|---|
| 1 | CAN L | Car CAN Low |
| 2 | CAN H | Car CAN High (CAN speed or RPM sources, or Broadcast Speed) |
| 3 | Speed in | Hall sensor output, or Can2Cluster speed out (5 V or 12 V square wave) |
| 4 | RPM in | Engine RPM signal, 12 V square wave (only if the tacho takes its RPM from this pin) |

Pin 1 (CAN L) is the end nearest the motor plug; pin 4 (RPM in) is the end furthest from it. The plug's name on the board, **CANLCANHSpeedRPM**, reads in pin order. The supplied lead's colours vary: go by the pin number. Wire only what you use: a hall-sensor car with no tacho needs pin 3 alone.

> [!NOTE]
> The older DevKit board labels this plug **RPM Speed CANH CANL** and numbers it from the other end. The signals sit in the same positions on both boards (CAN L nearest the motor plug), so a lead made for one fits the other.

### VR Speed Sensor Plug (2-pin)

<p align="center"><img src="../Images/manual/plug-vr.svg" width="440" alt="VR sensor plug, 2-pin JST XH right-angle: the two VR sensor wires, either way round"></p>

| Pin | Signal | Supplied lead | Connect to |
|---|---|---|---|
| 1 | VR sensor wire | Red or black | One wire of a variable-reluctance (VR) speed sensor |
| 2 | VR sensor wire | Red or black | The sensor's other wire |

The order doesn't matter: either sensor wire can go to either pin.

A two-wire VR sensor makes an AC signal, not a square wave. The board's MAX9924 VR interface turns it into clean pulses. This plug is right-angled, between the motor and inputs plugs, and its plug goes in through the hole in the side of the box. Pick **VR** as the speed source in Setup card 2. Hall-sensor cars leave it empty.

### GPS Plug (4-pin)

<p align="center"><img src="../Images/manual/plug-gps.svg" width="440" alt="GPS plug, 4-pin JST XH: 1 3.3 V, 2 to the module's RX, 3 from the module's TX, 4 ground"></p>

| Pin | Signal | Connect to the GPS module's |
|---|---|---|
| 1 | 3.3 V | VCC (3.3 V, from the board's 3.3 V rail) |
| 2 | RX | **RX** (the board sends on this pin) |
| 3 | TX | **TX** (the board listens on this pin) |
| 4 | Ground | GND |

The silkscreen beside it reads **GND-TX-RX-3V** (pin 4 to pin 1), naming the module's pins: wire **TX to TX and RX to RX**, the crossover is already on the board. If a module stays silent, swap pins 2 and 3. On GPS units the module is fitted under the window in the lid and plugged in here at the factory: there is nothing to wire. The board takes any 3.3 V u-blox-compatible NMEA module (e.g. NEO-6M / NEO-M8N).

### Speed Input Bias (Pull-Up / Pull-Down)

Hall sensors are open-collector or push-pull: some need a pull-up resistor on the signal, some a pull-down, some neither. On the S3 board there is **no jumper** for this: the firmware switches it. Set it in **Setup → 1 Board → Speed input bias**:

| Setting | Use for |
|---|---|
| None (input floats) | **Default.** Can2Cluster, and sensors with their own resistor (push-pull) |
| Pull-up to 12 V (4.7 k) | VW / Audi gearbox hall senders and other open-collector sensors |
| Pull-down to GND (4.7 k) | Sensors that switch to +12 V |

If the SpeedPulser Pro isn't seeing pulses (the Dashboard shows 0 while the wheels turn), check this setting first.

### CAN Termination (R-Term)

A 120 Ω terminating resistor for the CAN bus is selected by the 2-pin **r-term** jumper on the board.

| Jumper | Use when |
|---|---|
| Fitted (**as shipped**) | The SpeedPulser Pro is the only device on the bus with nothing else terminating it |
| Removed | The bus is already terminated elsewhere |

The jumper is fitted when the unit ships. It only matters if you connect CAN H / CAN L. To reach it, undo the M3 screw at the lug and lift off the lid.

### Leads and Plugs

<!-- shared:xh-leads -->
The module's leads plug into the board through small **JST XH (2.5 mm)** connectors. They're polarised, so they only fit one way round: line up the ribs on the plug with the slot in the header and push it fully home.

- **Wire colours on supplied leads can vary between batches.** Always go by the pin number and the board's silkscreen, not by colour alone.
- **Need a longer lead?** Extend it in the middle of the wire: solder and heat-shrink each joint, staggering the joints so they don't sit side by side. Don't cut at the plug.
- **Unplugging:** grip the plug body, not the wires, and ease it out straight.
<!-- /shared:xh-leads -->

## Wiring It In

### Good Practice

<!-- shared:wiring-practice -->
- **Disconnect the battery** before you cut into or splice any wiring, and reconnect it last.
- **Fuse the feed.** Take power through a fuse (not needed on the S3 board, which has its own 4 A resettable fuse on the 12 V input; on the DevKit board a 3 A fuse is plenty) as close as possible to where you tap into the supply.
- **Use the right supply.** The SpeedPulser Pro wants **ignition-switched 12 V** (live only with the ignition on), e.g. the cluster's own ignition feed.
- **Good grounds.** Use a clean, bare-metal chassis point or the car's own ground at the cluster / ECU. A poor ground is the most common cause of odd readings.
- **Splice properly.** Solder and heat-shrink, or use good-quality crimp splices. Avoid scotch-locks / T-taps: they work loose.
- **Route it safely.** Keep the loom away from ignition HT leads, coils, hot or moving parts, and tie it to existing looms. Use grommets wherever it passes through metal.
- **CAN wires.** Where there are CAN High / CAN Low wires, keep them twisted together as a pair all the way.
<!-- /shared:wiring-practice -->

### Connections

<p align="center"><img src="../Images/manual/step-wiring.png" width="520" alt="Plug in the motor, power / RPM out, inputs / CAN and the VR sensor"></p>

1. **Ground** (power pin 2) to a good chassis ground or the cluster ground.
2. **+12 V** (power pin 3) to an ignition-switched 12 V feed. The S3 board has its own 4 A resettable fuse, so an inline fuse isn't needed.
3. **Speed source**, one of:
   - **Gearbox hall sensor:** the sensor's signal wire to inputs pin 3. The sensor itself also needs power and ground (below). Set **Speed input bias** to suit (VW / Audi: pull-up).
   - **Can2Cluster:** its speed output to inputs pin 3. Speed input bias **None**.
   - **VR sensor:** its two wires to the VR plug.
   - **CAN** (ECU, ABS or DSG): CAN H to inputs pin 2, CAN L to inputs pin 1, twisted together as a pair. The [r-term jumper](#can-termination-r-term) is fitted as shipped: remove it if the bus is already terminated.
   - **GPS:** nothing to wire. Fit the box where the window can see the sky ([GPS](#gps)).
4. **Tacho** (optional): power pin 1 to the tacho's signal input. The RPM comes from inputs pin 4 (a 12 V square wave) or from CAN.
5. Plug in the motor lead, then the VR plug (if used), the inputs / CAN plug and the power / RPM out plug.
6. Tidy and secure the loom, keeping the control box somewhere dry and away from heat.

### Hall Sensor Wiring (VW / Audi)

The gearbox hall sender needs its own power. On most VW / Audi senders the 3-pin plug is:

| Sender pin | Wire to |
|---|---|
| 1 | +12 V (ignition switched, can share the SpeedPulser Pro feed) |
| 2 | Signal: to SpeedPulser Pro inputs pin 3 |
| 3 | Ground |

Check your own sender before connecting: with the sender powered and the wheels turned slowly by hand, the signal pin should switch between about 0 V and the supply.

VW / Audi senders give **3600 pulses per km** (1 Hz = 1 km/h). Other sensors are set up by their pulses per km (or per mile) in [Setup](#first-power-up--setup).

### GPS

On GPS units the module sits under the window in the lid. It needs a view of the sky: fit the box with the window facing up, with no metal above it.

<p align="center"><img src="../Images/manual/step-gps-lid.png" width="300" alt="Optional GPS module: it sits under the window in the lid"> <img src="../Images/manual/step-gps-sky.png" width="300" alt="Fit the box where that window can see the sky"></p>

## Fitting the Drive Shaft

The drive shaft isn't fitted when the unit ships, so the motor comes out of its housing once. Do this on the bench.

![Fitting the brass drive shaft: line it up with the square in the coupler, tap it home, spin it to check it runs true](../Images/coupler-alignment.gif)

1. **Undo the 3 screws** on the front of the housing.

   <p align="center"><img src="../Images/manual/step-as-shipped.png" width="300" alt="As shipped: motor in its housing, coupler fitted, no drive shaft"> <img src="../Images/manual/step-undo-screws.png" width="300" alt="Undo the 3 screws"></p>

2. **Slide the motor out** of the housing.

   <p align="center"><img src="../Images/manual/step-slide-out.png" width="300" alt="Slide the motor out of the housing"></p>

3. **Push the brass drive shaft into the square in the coupler**, lined up straight. It's a tight fit: a few light taps will seat it.

   <p align="center"><img src="../Images/manual/step-shaft-in.png" width="300" alt="Line it up straight with the square"> <img src="../Images/manual/step-tap-home.png" width="300" alt="Push it in, a few light taps to seat it"></p>

4. **Spin the motor by hand.** The shaft must run true. The couplers are 3D printed, so a little misalignment is normal: gentle heat (no more than 100 °C, e.g. a hair dryer or heat gun on low) softens the coupler enough to straighten it.

   <p align="center"><img src="../Images/manual/step-spin-true.png" width="300" alt="Spin it: it should run true"></p>

5. **Refit the motor** with its wires out through the slot in the housing, and refit the 3 screws.

   <p align="center"><img src="../Images/manual/step-refit.png" width="300" alt="Slide the motor back in, wires out through the slot"> <img src="../Images/manual/step-refit-screws.png" width="300" alt="Refit the 3 screws"></p>

> [!TIP]
> If vibration ever loosens the coupler on the motor shaft, a drop of superglue fixes it for good. Make sure it runs true before the glue sets.

## Fitting to the Cluster

1. **Check the shaft length** against the cluster. It must engage the speedo drive but not bottom out and stop the housing seating fully. It typically finishes flush with the nose of the housing: trim it with a fine saw and file the end square.

   <p align="center"><img src="../Images/manual/step-flush.png" width="300" alt="The shaft should finish flush with the nose: trim it if it's long"></p>

2. **Lay the cluster face down** and **push the housing straight onto the speedo spigot** until it seats against the speedo plate. Turn it slightly if the shaft needs to find the square in the speedo drive.

   <p align="center"><img src="../Images/manual/step-cluster-face-down.png" width="300" alt="Cluster face down: the speedo spigot on the back"> <img src="../Images/manual/step-onto-spigot.png" width="300" alt="Push the housing straight on to the spigot"></p>

3. **Fit the two securing pins** through the cross holes in the flange, where your housing has them. They sit either side of the spigot and lock into its groove.

   <p align="center"><img src="../Images/manual/step-securing-pins.png" width="300" alt="Fit the securing pins, where your housing has them"></p>

4. **Check the fit:** the shaft engages cleanly, the motor turns freely by hand, and the housing sits fully home. Take your time here: a good fit keeps noise down and makes the coupler last.

## First Power-Up & Setup

### Connect to the SpeedPulser Pro

<p align="center"><img src="../Images/manual/step-join-wifi.png" width="520" alt="Join the SpeedPulserPro WiFi, open 192.168.1.1, then the Setup tab"></p>

1. Turn the ignition on (or power the bench supply).
2. On your phone, join the WiFi network **SpeedPulserPro** (open, no password).
3. Open **192.168.1.1** (or **speedpulserpro.local**) in the browser.
4. The header shows the firmware version, what the unit is doing (**Running / Speed Test / RPM Test / Calibration Mode**), whether CAN frames are arriving, and what drives the needle (**Cal:**). Go to the **Setup** tab: its seven numbered cards are the setup, top to bottom.

Settings take effect straight away and are saved automatically. After a minute with no phone connected the WiFi turns off to save power: turn the ignition off and on again to get it back.

### Setup, Card by Card

| Card | What to do |
|---|---|
| **1 Board** | Shows the board type. On the S3 board press **Test Board** once (with the 12 V supply connected): it checks the motor supply at 5, 7.5 and 10 V. Set **Speed input bias** for your sensor ([table above](#speed-input-bias-pull-up--pull-down)). |
| **2 Cluster & Speed Source** | Tick **The dial reads mph** for an mph speedo. Pick where **Speed comes from**: Hall, VR, ECU (CAN), ABS (CAN), DSG (calculated from RPM + gear), DSG over TP2.0, DSG over UDS, GPS or a Custom CAN frame. Only the picked source's settings show. For hall and VR set the pulses per km (VW / Audi: **3600**). Set **Maximum speed** to the top of your dial. If the needle turns the wrong way, tick **Reverse motor direction**. |
| **3 Tacho (RPM)** | Only if you're driving a tacho. See [Tacho](#tacho). |
| **4 Calibrate** | Calibrate the speedo needle to your dial. See [Calibration](#calibration). |
| **5 Check with Speed Test / RPM Test** | Move the slider: the needle (or the tacho) follows. Check it against the dial at several speeds. |
| **6 Fine-tune (Speed Offset)** | A speed offset, fixed or speed-dependent, if the needle reads consistently high or low once you're driving. |
| **7 Needle Sweep** | Optional sweep of both needles at power-up. |

<p align="center">
  <img src="../Images/ui-v5-board.png" alt="Setup card 1 Board: S3 board, Test Board passed, speed input bias" width="260">
  <img src="../Images/ui-v5-source.png" alt="Setup card 2 Cluster & Speed Source" width="260">
</p>

<!-- pagebreak -->

### Speed from GPS

1. In **Setup → 2**, set **Speed comes from** to **GPS**.
2. In **Advanced → GPS Update Rate**, pick the rate: 1 Hz (default) up to 5, 10 or 16 Hz for a quicker needle. The firmware applies the saved rate itself about 20 seconds after the GPS has a steady satellite lock; **Updates per second now** shows what's arriving.

<p align="center"><img src="../Images/manual/step-source-gps.png" width="300" alt="Setup card 2: speed comes from GPS"> <img src="../Images/manual/step-gps-rate.png" width="300" alt="Advanced tab: GPS Update Rate, 10 Hz for a quicker needle"></p>

GPS speed reads 0 below 3 km/h (standstill noise), and drops to 0 if the GPS stops updating, so a lost signal parks the needle instead of freezing it.

### Speed from CAN

The CAN bus runs at **500 kbit/s**. **ECU** and **ABS** read the VW / Audi engine and brake frames, **DSG over TP2.0 / UDS** ask the gearbox for its speed, and **Custom CAN frame** reads any 11-bit ID you set (byte layout, scale and offset in card 2). Each CAN speed reads 0 if its frame stops for 0.5 s. The README's CAN Bus section lists the frames each one uses.

## Calibration

### Speedo

Every cluster, motor and housing is slightly different, so the SpeedPulser Pro is calibrated on your own speedo. You set the top of the dial by eye, then **Auto Fill** measures the rest using the motor's feedback. It takes a couple of minutes.

1. In **Setup → 4 Calibrate**, tick **Calibration Mode**. The motor starts stopped.
2. Raise the **Drive** with the + buttons until the needle sits exactly on your **top mark**, the highest speed the needle should ever show.

   <p align="center"><img src="../Images/manual/step-top-mark.png" width="380" alt="Calibration Mode on, raise the Drive until the needle sits on the top mark"></p>

3. Wait for **Steady**, type the speed the needle is showing and press **Capture Mark**. Capturing a low mark by eye too (e.g. 40) makes the low end even closer.

   <p align="center"><img src="../Images/manual/step-capture-mark.png" width="380" alt="Wait for Steady, type the speed, Capture Mark"></p>

4. Press **Auto Fill**. The motor works through the dial on its own, slowest first, adding marks every 10 up to your top mark. Leave it alone until it finishes (1 to 2 minutes).

   <p align="center"><img src="../Images/manual/step-auto-fill.png" width="380" alt="Auto Fill measures the rest from the motor feedback"></p>

5. **Check with Speed Test** (card 5). If any speed is off, put the needle on it in Calibration Mode and capture it: a mark set by eye always wins.

   <p align="center"><img src="../Images/manual/step-speed-test.png" width="380" alt="Check with Speed Test: the needle follows the slider"></p>

6. Untick **Calibration Mode**.

<p align="center">
  <img src="../Images/ui-v5-auto-fill.png" alt="Auto Fill running" width="260">
  <img src="../Images/ui-v5-drive-cal.png" alt="Auto Fill done: the finished table" width="260">
</p>

> [!NOTE]
> Until the first mark is captured, the motor doesn't move outside Calibration Mode. This stops an uncalibrated unit over-driving a speedo past the top of its dial.

> [!TIP]
> Back up your calibration: **Advanced → Export / Import → Export Calibration** saves it to your phone. Import it again (in Calibration Mode) after a reset, or onto a replacement unit.

### Tacho

1. In **Setup → 3 Tacho (RPM)**, tick **Drive the tacho output (ignition-coil type)** and pick where **RPM comes from**: the **RPM input pin** or **CAN**.

   <p align="center"><img src="../Images/manual/step-tacho.png" width="380" alt="Tacho: Setup card 3, tick Drive the tacho output"></p>

2. In **card 5**, tick **RPM Test** and set the slider to **3000**. The tacho follows the slider.

   <p align="center"><img src="../Images/manual/step-rpm-test.png" width="380" alt="RPM Test (card 5): the tacho follows the slider"></p>

3. If the tacho doesn't sit on 3, adjust **Tacho full scale (Hz)** (card 3) until it does.

   <p align="center"><img src="../Images/manual/step-tacho-adjust.png" width="380" alt="Reading off? Adjust Tacho full scale (Hz) until it sits on the mark"></p>

4. Check it higher up the dial (e.g. 6000), then untick **RPM Test**.

   <p align="center"><img src="../Images/manual/step-tacho-higher.png" width="380" alt="Check it higher up the dial"></p>

Test RPM and CAN RPM share that scaling, so a tacho that reads true on RPM Test reads true from CAN. RPM from the input pin is passed to the tacho 1:1 and needs no scaling.

<p align="center">
  <img src="../Images/ui-v5-tacho.png" alt="Setup card 3 Tacho (RPM)" width="260">
  <img src="../Images/ui-v5-rpm-test.png" alt="Setup card 5: RPM Test on at 3000 rpm" width="260">
</p>

### Legacy Board (ESP32 DevKit)

The older ESP32 DevKit V1 board runs the same firmware but has no voltage control, motor feedback, VR input or switched speed input bias. On that board:

- **Motor voltage** is set by the blue trimmer (an adjustable buck converter, about 9 V).
- **Pull-up / pull-down** for the speed sensor is a jumper on the board. If pulses aren't being registered, swap the jumper position; sensors with their own resistor can have it removed.
- **Needle jitter with a tacho connected:** on some older clusters (poor grounding) a **~500 Ω resistor in series** with the RPM output (power pin 1) largely cures it. The S3 board already has one fitted (R31, 560 Ω).
- **Fuse:** the resettable fuse is on the S3 board. On the DevKit board, fuse the 12 V feed (3 A).
- **Card 4** offers the built-in cluster **presets** (VW, Ford, Fiat, Mercedes, Smiths, Opel, VW Bay) or the **Calibration Builder**: tick Calibration Mode, go to maximum duty and turn the trimmer until the needle reads the cluster's top speed, then capture points across the dial and press **Save & Use**.

Expect to revisit the trimmer once after a few hours of running as the motor and coupler bed in.

## Final Checks

Before you refit the cluster and put the dash back together:

- [ ] Power plug: +12 V only with the ignition on, ground good, RPM out only to the tacho signal
- [ ] Speed source connected and showing on the Dashboard (Diagnostics shows every input side by side)
- [ ] Motor lead plugged in fully at both ends, and routed away from anything hot or moving
- [ ] Drive shaft engaged, housing fully home, securing pins in (where fitted)
- [ ] Needles sweep and return to zero cleanly (Setup → 7 → Test Sweep)
- [ ] Speed Test matches the dial at low, middle and top speeds
- [ ] RPM Test matches the tacho at 3000 and higher up (if driving a tacho)
- [ ] GPS units: box fitted with the window facing the sky
- [ ] Calibration exported to your phone
- [ ] Out on the road: compare with a GPS speedo app and fine-tune with the speed offset if needed

## Firmware Updates

Updates are done over WiFi from the **OTA** tab, with the car stopped:

- **Update from GitHub:** join the SpeedPulser Pro to your home WiFi in the **Home WiFi (Bridge Mode)** card, put your phone on the same network, open the address the card shows, and press **Check for updates**.
- **Update from Files:** download `littlefs.bin` and `firmware.bin` from the newest `Releases/V…` folder on GitHub (S3 board: the `V…-S3` folder) and upload them, **Filesystem** first, then **Firmware**.

Your settings and calibration are kept through updates. USB is only needed for a first install, using the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No WiFi network | WiFi has turned itself off after a minute idle | Turn the ignition off and on, then join within a minute |
| Speed needle doesn't move at all | Not calibrated yet | Capture a top mark and run Auto Fill ([Calibration](#calibration)) |
| Speed reads 0 while driving (hall) | No speed signal, or wrong speed input bias | Check the signal wire and the sender's power and ground; Setup → 1: try **Pull-up to 12 V** (VW / Audi) or the other setting |
| Speed reads 0 (VR, CAN or GPS) | Wrong source picked, CAN wiring, or no GPS lock | Check **Speed comes from** in card 2; CAN H / CAN L not swapped and the r-term jumper right; GPS window can see the sky |
| Needle turns the wrong way | Motor direction | Setup → 2 → **Reverse motor direction** (motor stopped) |
| Needle can't reach the top of the dial | Maximum rail too low (default 8 V) | Advanced → Motor Voltage, in Calibration Mode: raise **Maximum rail** (up to 12 V), then run Auto Fill again |
| Needle reads high or low by a fixed amount | Sensor pulses per km, or tyre size | Check card 2; then use card 6 Fine-tune |
| Needle wobbles or is noisy | Shaft not running true, or housing not fully seated | Re-check the coupler (gentle heat to true it), shaft length and seating |
| Speed jumps about or reads when stopped | Electrical noise on the signal | Re-route the signal wire away from HT leads; check grounds |
| Tacho doesn't move | Tacho output off, or not wired | Setup → 3: tick **Drive the tacho output**; check power pin 1 goes to the tacho signal |
| Tacho reads high or low | Tacho full scale | RPM Test at 3000, adjust **Tacho full scale (Hz)** ([Tacho](#tacho)) |
| Speed needle jitters with the tacho connected | Poor cluster grounding (some older clusters) | Improve the grounds. The S3 board already has a 560 Ω resistor (R31) in series with the RPM output; on the DevKit board, fit a ~500 Ω resistor in series with power pin 1 |
| Test Board fails | No 12 V at the board, or a board fault | Check the supply under load; get in touch with the result |

## Specifications

| Item | Value |
|---|---|
| Supply | 12 V nominal, ignition switched |
| Protection | 4 A resettable (PTC) fuse on the 12 V input (S3 board) |
| Speed inputs | Hall or Can2Cluster (5 V or 12 V square wave, pulses per km set in setup); VR sensor (MAX9924); CAN (ECU, ABS, DSG TP2.0 / UDS, Custom); GPS |
| Speed input bias | None / pull-up to 12 V (4.7 k) / pull-down (4.7 k), set in software |
| RPM input | 12 V square wave, or CAN |
| Tacho output | Coil-style square wave; 560 Ω series resistor (R31) on the S3 board |
| Motor output | 10 kHz PWM, 12-bit; motor rail 4.8 to 12 V (Maximum rail default 8 V) |
| Motor | TY3816B 12 V BLDC outrunner with feedback (FG, 5 pulses per revolution) |
| CAN | 500 kbit/s; 120 Ω termination on the r-term jumper |
| GPS | u-blox NMEA, 3.3 V; 1, 5, 10 or 16 Hz |
| Controller | ESP32-S3-WROOM-1-N16R8 (legacy board: ESP32 DevKit V1) |
| Connectors | JST XH 2.5 mm: 3-pin power / RPM out, 5-pin motor, 4-pin inputs / CAN, 2-pin VR (right-angle), 4-pin GPS |
| Setup | WiFi access point **SpeedPulserPro**, 192.168.1.1 / speedpulserpro.local |
| Power saving | WiFi off and CPU slowed after 1 minute idle |

## Support

<!-- shared:support -->
- **Firmware updates:** over WiFi from the module's **OTA** tab, or by USB from the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater) (Chrome or Edge on a computer).
- **Source code, releases and issues:** [Forbes-Automotive/speedPulserPro on GitHub](https://github.com/Forbes-Automotive/speedPulserPro)
- **Shop and contact:** [forbes-automotive.com](https://forbes-automotive.com)

When asking for help, include the firmware version (shown in the web interface header), your car, and a photo of the wiring at the module.
<!-- /shared:support -->

## Disclaimer

<!-- shared:disclaimer -->
Forbes Automotive is not responsible for any damage or loss to your vehicle or its contents during or after fitting the SpeedPulser Pro. By using the product you confirm that you have read and understood this disclaimer and release Forbes Automotive from liability for any such damage or loss.

**Speed and RPM readings.** The needles show the speed and engine speed the SpeedPulser Pro receives (gearbox sensor, CAN, GPS or Can2Cluster), converted through your calibration and settings. Treat them as approximate: tyre size, wear, GPS reception and calibration all affect them. Forbes Automotive accepts no responsibility for incorrect speed or RPM readings or any speed-related incident.

**Limitation of liability.** In no event shall Forbes Automotive be liable for any direct, indirect, incidental, consequential, special or punitive damages arising out of or in connection with the installation or use of the SpeedPulser Pro, whether in contract, tort, strict liability or any other legal theory.

**Off-road use.** This product is intended for off-road and motorsport use only. It is your responsibility to check that your vehicle remains legal and roadworthy where you drive it.

**Warranty.** Forbes Automotive makes no warranties, express or implied, about the product, including any warranties of merchantability or fitness for a particular purpose. Your statutory rights are not affected.

**Open source.** The firmware and web interface are open source. If you change them, you take responsibility for what your changed version does.
<!-- /shared:disclaimer -->
