# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:** |Lokeshwari.G | **Reg. No.:** |26018135 |
|---|---|---|---|
| **Date:** | 04/12/2026| **Batch / Section:** |26ODJ166 |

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

<img width="1002" height="567" alt="Screenshot 2026-12-05 003202" src="https://github.com/user-attachments/assets/4bf9976d-7fea-4c6c-b348-973961a209ab" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="938" height="590" alt="Screenshot 2026-12-05 003222" src="https://github.com/user-attachments/assets/b9a85984-eea8-4fc4-8d00-22e7d8f99d5f" />

**Figure 2:** Half wave rectifier with filter
TABULATION:
<img width="958" height="522" alt="Screenshot 2026-12-05 003335" src="https://github.com/user-attachments/assets/698dd5db-60fe-455c-a434-99e3ef324452" />


### Full wave bridge rectifier without filter

<img width="906" height="597" alt="Screenshot 2026-12-05 003351" src="https://github.com/user-attachments/assets/70217f7c-c47f-445d-9655-a40b737781b1" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1008" height="556" alt="Screenshot 2026-12-05 003407" src="https://github.com/user-attachments/assets/03cd9572-4957-431a-8bbc-9c18f35a3c7c" />

**Figure 4:** Full wave bridge rectifier with filter
TABULATION:
<img width="1042" height="545" alt="Screenshot 2026-12-05 003421" src="https://github.com/user-attachments/assets/4d158f27-70af-4431-bb99-cc49d8c7fd8a" />


## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

###Half wave rectifier without filter(SIMULATION):

<img width="1182" height="562" alt="Screenshot 2026-12-04 234002" src="https://github.com/user-attachments/assets/650fc9ab-19f9-48b1-baee-fefedfd26078" />


### Half wave rectifier without filter – waveform
<img width="1250" height="610" alt="Screenshot 2026-12-04 234505" src="https://github.com/user-attachments/assets/2e309d1c-8f50-4bb0-8cbb-c06ff37e7f03" />

**Figure 5:** Proteus waveform – half wave rectifier without filter

###HALF WAVE RECTIFIER WITH FILTER (SIMULATION):
<img width="1247" height="690" alt="Screenshot 2026-12-04 234248" src="https://github.com/user-attachments/assets/8d3a7b3e-7d66-4a79-9818-b43d976931db" />


### Half wave rectifier with filter – waveform

<img width="1256" height="595" alt="Screenshot 2026-12-04 234613" src="https://github.com/user-attachments/assets/47240a05-a251-4d53-afbb-79dac8674c31" />


**Figure 6:** Proteus waveform – half wave rectifier with filter
### Full wave bridge rectifier without filter (SIMULATION):
<img width="1215" height="655" alt="image" src="https://github.com/user-attachments/assets/695b1eec-a6bd-4241-beaf-ee65eeae680a" />

### Full wave bridge rectifier without filter – waveform

<img width="932" height="487" alt="Screenshot 2026-12-04 234702" src="https://github.com/user-attachments/assets/be8f6aad-4f82-4a85-8d33-e242e1bcd165" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter
### Full wave bridge rectifier with filter(SIMULATION):
<img width="1227" height="716" alt="Screenshot 2026-12-04 235122" src="https://github.com/user-attachments/assets/c38e29ac-b4ee-47f5-a95a-e4c718c6a633" />

### Full wave bridge rectifier with filter – waveform

<img width="935" height="502" alt="Screenshot 2026-12-04 234739" src="https://github.com/user-attachments/assets/1e0f47d8-e2b3-42dc-b56f-bc080090579d" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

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

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
