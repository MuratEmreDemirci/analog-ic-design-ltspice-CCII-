# analog-ic-design-ltspice-CCII-
Analog IC design in LTspice including OTA, two-stage op-amp, bandgap reference, and CCII+ current conveyor. Covers DC, AC, transient analysis, gain, bandwidth, slew rate, and ICMR.
# 🔬 Analog IC Design (LTspice)

This repository contains analog integrated circuit design projects implemented and simulated in LTspice. It includes amplifier design, reference circuits, and current-mode circuits.

---

## 📁 Projects

### 🔹 1. Two-Stage Amplifier (BJT & MOSFET)

* Designed and compared BJT and MOSFET amplifier structures

**Results:**

* BJT Gain ≈ 2981
* MOSFET Gain ≈ 28.1

---

### 🔹 2. Two-Stage Op-Amp

* Miller compensated amplifier design

**Results:**

* Gain ≈ 7000 V/V (~76 dB)
* Phase Margin ≈ 60°
* Slew Rate ≈ 7.75 V/µs

---

### 🔹 3. OTA (Operational Transconductance Amplifier)

* Differential MOSFET pair with current mirror load

**Results:**

* Gain ≈ 100 dB
* Slew Rate ≈ 30 V/µs
* MHz-level bandwidth

---

### 🔹 4. Bandgap Reference + Cascode Current Mirror

* Designed stable current reference circuit

**Features:**

* High output resistance (≈ gm·ro²)
* Supply-independent behavior
* µA-level current generation

---

### 🔹 5. CCII+ (Second Generation Current Conveyor)

* CMOS implementation of CCII+ using differential amplifier and current mirror stages

**Theory:**

* VX ≈ VY
* IZ ≈ IX
* IY ≈ 0

**Simulation Results:**

* Voltage tracking: VX ≈ VY confirmed
* Current mirroring: IZ ≈ IX verified
* Bandwidth: MHz-level flat response
* Slew Rate ≈ 10 V/µs
* Gain > 20 dB, Phase Margin ≥ 60°

📄 Based on detailed report analysis 

---

## ⚙️ Analyses Performed

* DC Operating Point (.op)
* AC Analysis (Bode Plot)
* Transient Analysis (Slew Rate)
* DC Sweep Analysis
* Input Common-Mode Range (ICMR)
* Output Swing

---

## 📊 Key Engineering Insights

* Cascode structures improve output resistance significantly
* Current-mode circuits provide wider bandwidth than voltage-mode
* Slew rate is limited by bias current and load capacitance
* CCII+ enables high-speed current transfer with minimal voltage error
* Differential structures improve linearity and stability

---

## 🛠️ Tools Used

* LTspice
* CMOS Analog Design Techniques

---

## 📎 Reports

Detailed reports are available in `/report`:

* OTA Design
* Op-Amp Design
* Bandgap Reference
* CCII+ Design

---

## 👨‍💻 Author

**Murat Emre Demirci**
Electrical & Electronics Engineering

---
