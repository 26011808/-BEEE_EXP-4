<img width="1056" height="626" alt="Screenshot 2026-11-30 102822" src="https://github.com/user-attachments/assets/23db8183-4bb8-462e-aceb-197a3a25f404" /># EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Sanjai.K | **Reg. No.:** |26011808 |
|---|---|---|---|
| **Date:** |02/12/2026 | **Batch / Section:** |3 to 5 |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1600" height="856" alt="WhatsApp Image 2026-12-02 at 11 32 30 AM (1)" src="https://github.com/user-attachments/assets/7e427515-a979-4b5e-845c-287df720f237" />


### Half wave rectifier with filter

<img width="1600" height="829" alt="WhatsApp Image 2026-12-02 at 11 32 30 AM" src="https://github.com/user-attachments/assets/8c036bfc-5174-4038-8561-8d39a4e9d4e7" />


### Full wave bridge rectifier without filter

<img width="1600" height="864" alt="WhatsApp Image 2026-12-02 at 11 53 18 AM" src="https://github.com/user-attachments/assets/15891ee6-4931-4abb-94a2-29e488d8497b" />

### Full wave bridge rectifier with filter

<img width="1600" height="901" alt="WhatsApp Image 2026-12-02 at 11 53 18 AM (1)" src="https://github.com/user-attachments/assets/e0b91f86-0ff0-459b-8ce2-7f55a4cd9679" />


**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1070" height="618" alt="Screenshot 2026-11-30 102800" src="https://github.com/user-attachments/assets/4716508c-0146-4cf3-b6f7-a4f6bed1d7a2" />
<img width="1072" height="620" alt="Screenshot 2026-11-30 102747" src="https://github.com/user-attachments/assets/197ada36-ff97-4b2f-8e7f-a6082e38713c" />


### Half wave rectifier with filter – waveform

<img width="1056" height="612" alt="Screenshot 2026-11-30 102812" src="https://github.com/user-attachments/assets/d20e1182-4223-4f18-b299-b6688c9ece34" />
<img width="1056" height="626" alt="Screenshot 2026-11-30 102822" src="https://github.com/user-attachments/assets/8d0c6ae2-d212-491e-8f8d-c53f9a232ab1" />



### Full wave bridge rectifier without filter – waveform

<img width="1057" height="620" alt="Screenshot 2026-11-30 102832" src="https://github.com/user-attachments/assets/e932ef60-049f-4c5d-9ec3-20b95db77736" />
<img width="1053" height="615" alt="Screenshot 2026-11-30 102843" src="https://github.com/user-attachments/assets/02cd8052-d63a-4e89-b346-3ca6a03f0bd7" />
<img width="1600" height="785" alt="WhatsApp Image 2026-12-02 at 11 32 31 AM" src="https://github.com/user-attachments/assets/6f891c27-9b78-4abb-84bc-113cfea3e0b5" />


### Full wave bridge rectifier with filter – waveform

<img width="1060" height="558" alt="Screenshot 2026-11-30 102854" src="https://github.com/user-attachments/assets/97351c20-7726-40ba-ae63-cccc872dfc11" />
<img width="1041" height="606" alt="Screenshot 2026-11-30 102904" src="https://github.com/user-attachments/assets/a55c1897-379d-4315-9741-0d7238749a3f" />
<img width="1600" height="811" alt="WhatsApp Image 2026-12-02 at 11 32 31 AM (1)" src="https://github.com/user-attachments/assets/1075641a-f9ca-4d3a-80ff-851cc4fcbd3e" />


## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

###TABULATION:
<img width="1068" height="1322" alt="WhatsApp Image 2026-12-02 at 11 32 32 AM (1)" src="https://github.com/user-attachments/assets/8f406628-2a3a-419f-b44e-8e66367e5230" />

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
