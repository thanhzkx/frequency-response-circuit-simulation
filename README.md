# 📈 Frequency Response Circuit Simulation

## 📌 Description
This project analyzes and simulates the **frequency response of a multi-stage BJT amplifier circuit**.  
The work includes **DC bias measurement, small-signal parameter calculation, input/output impedance measurement, and voltage gain evaluation**.  
The results verify theoretical values and highlight the behavior of the amplifier across different frequencies.

---

## ⚡ Features
- **Transistors**: BJT 2N3904  
- **Coupling capacitors**: 10 µF  
- **Amplifier structure**: Cascaded Common-Emitter and Common-Collector stages  
- **Key experiments**:
  - DC bias measurement  
  - Small-signal equivalent circuit analysis  
  - Input impedance (Zin) and output impedance (Zout) measurement  
  - Full-circuit voltage gain (Av) simulation  
  - Frequency response verification with oscilloscope  

---

## 📊 Results & Evaluation
- **DC Bias**: Verified Q1 and Q2 operation points, β ≈ 139–140.  
- **Zin**: ~8.99 kΩ (theory: 8.60 kΩ, error ~4.5%).  
- **Zout**: ~122 Ω (theory: 77.9 Ω, error ~56.6%).  
- **Voltage Gain**:  
  - |Av| ≈ 30.5× across Vi = 5–75 mV  
  - Error vs theory: ~2.6%  
- **Observation**: Output signal inverted (180° phase shift).  
- Frequency response confirmed stability and expected bandwidth.  

---

## 🛠️ Tools & Instruments
- Oscilloscope (Channel A: Vi, Channel B: Vo)  
- Function Generator (sine input: 5 mV – 75 mV, 1.3 kHz)  
- Multimeters for DC bias  
- Simulation software for theoretical comparison  

---

## ✅ Conclusion
- The simulated amplifier circuit shows close agreement with theoretical calculations.  
- Input impedance is high, output impedance is low → desirable for signal transfer.  
- Voltage gain ~30× with minimal error.  
- Confirms design principles of cascaded BJT amplifier frequency response.

---

## 👨‍💻 Team Members
- **Phạm Ngọc Phương Trinh**
- **Phương Hiển Long** 
- **Huỳnh Đắc Khánh Huy** 
- **Nguyễn Minh Thành** 
- **Võ Trà My**  

(Class L02 – Group 06, HCMUT, 2025)
# Frequency-Response-Circuit-Simulation
