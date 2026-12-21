# Buck_Converter

# LM2576HVS 3.3 V Buck Converter

A DC-DC step-down converter based on the **LM2576HVS-3.3**. It takes a higher DC voltage and produces a regulated **3.3 V** output.

![Schematic](schematic.png)

## Specifications

| Parameter | Value |
|---|---|
| Input voltage | 6 V to 60 V DC (IC rating, also limited by capacitor voltage ratings) |
| Output voltage | 3.3 V DC |
| Output current | Up to 3 A (IC rating, see design notes) |
| Switching frequency | 52 kHz |

## Connections

| Terminal | Pin | Function |
|---|---|---|
| J1 (input) | 1 | VIN (+) |
| J1 (input) | 2 | GND |
| J2 (output) | 2 | 3.3 V (+) |
| J2 (output) | 1 | GND |

## How It Works

1. U1 switches the input voltage on and off at 52 kHz.
2. While the switch is on, current flows through L1 to the load and L1 stores energy.
3. While the switch is off, L1 releases that energy, with D2 completing the current path.
4. L1 and C2 smooth the output.
5. The FB pin senses the output, and U1 adjusts its duty cycle to hold 3.3 V.

The ON/OFF pin is tied to ground, so the regulator is always enabled.

## Bill of Materials

| Reference | Value / Part | Purpose |
|---|---|---|
| U1 | LM2576HVS-3.3 | Switching regulator |
| L1 | 100 µH | Energy storage inductor |
| D2 | SS310 Schottky | Catch diode |
| C1 | 100 µF electrolytic | Input capacitor |
| C2 | 100 µF electrolytic | Output capacitor |
| D3 | LED | Power indicator |
| R1 | 220 Ω | LED current limiting |
| J1, J2 | 2-pin screw terminal | Input and output |

## Design Notes

- **C2:** 100 µF is below the 680 to 2000 µF that TI's datasheet recommends. Use about 1000 µF, low ESR, to avoid instability and high ripple.
- **D2:** TI advises a diode rated at least 1.2 times the load current, so the 3 A SS310 suits loads up to about 2.5 A. For 3 A, use a 5 A part such as the SS510. A continuous output short needs a diode rated for the IC's current limit.
- **L1:** Its saturation current should comfortably exceed the maximum load current.
- **C1:** Choose a voltage rating well above the maximum input voltage.
- **Layout:** Keep the U1, D2, L1 and capacitor paths short and wide.
- **Heat:** Give U1's tab a large copper area.

## Safety

The schematic shows no fuse or reverse-polarity protection. Check input polarity before applying power.
