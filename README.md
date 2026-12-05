## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | SIVA K| **Reg. No.:** |26010356 |
|---|---|---|---|
| **Date:** |05-12-2026 | **Batch / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 11 54 58 PM" src="https://github.com/user-attachments/assets/79ecbdec-4b93-4669-b6f8-ff0fda8dc5bf" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 11 54 58 PM" src="https://github.com/user-attachments/assets/c6d6b9a7-2824-4184-8cb1-a62447baec65" />

## B. CROSS CONNECTION

### Circuit diagram

<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 11 55 09 PM" src="https://github.com/user-attachments/assets/7e6f2033-8dd5-4377-8129-b6f11d464945" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

| S. No. | Switch S1 position | Switch S2 position | Lamp status (ON / OFF) |
|:---:|:---:|:---:|:---:|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 11 55 09 PM" src="https://github.com/user-attachments/assets/681bb27f-9d50-4237-9fde-948415e473b1" />

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1105" height="588" alt="WhatsApp Image 2026-12-05 at 11 42 04 PM" src="https://github.com/user-attachments/assets/c4a549a1-3926-47da-89ea-cade215becfc" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="1160" height="685" alt="WhatsApp Image 2026-12-05 at 11 42 04 PM (1)" src="https://github.com/user-attachments/assets/f6ac9f36-4a48-4f97-8eac-8da2d7a71029" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
