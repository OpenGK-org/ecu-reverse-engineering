# Siemens SIMK43 / SIMK41 ECU Reverse Engineering — Open-Source KiCad Schematic & PCB (Hyundai / Kia 5WY19)

**A full, open-source KiCad schematic of a production automotive engine control unit (ECU / ECM):
the Siemens VDO SIMK43, hardware 5WY19, used in Hyundai and Kia cars.**

Part of [OpenGK.org](https://github.com/OpenGK-org), the open-source project for the Hyundai GK
(Tiburon / Coupe / Tuscani) platform. As far as we know this is one of the first, if not the first,
complete public schematic of a factory OEM petrol ECU.

[![SIMK43 5WY19 ECU schematic: Infineon C167 MCU sheet and MC33385 / HIP0045 IO driver sheet](docs/simk43-5wy19-schematic-preview.png)](docs/SIMK43_5WY19_schematic.pdf)

**[📄 View the full schematic as PDF (11 pages, searchable)](docs/SIMK43_5WY19_schematic.pdf)** — no KiCad needed.

> **Keywords:** SIMK43 schematic, SIMK41 schematic, 5WY19 ECU, Siemens VDO ECU pinout, Hyundai ECU
> schematic, Kia ECU schematic, Hyundai Tiburon ECU, Hyundai Coupe GK ECU, Hyundai Tuscani ECU,
> Infineon C167 ECU, ECU reverse engineering, ECU hardware, KiCad ECU, open-source ECU PCB, engine
> control unit circuit diagram, ECM wiring, MC33385, TPIC8101 knock sensor, HIP0045, AM29F400 flash.

---

## What's in this repository

| Path | What it is |
|---|---|
| [`docs/SIMK43_5WY19_schematic.pdf`](docs/SIMK43_5WY19_schematic.pdf) | Full schematic as PDF, one page per sheet |
| [`docs/svg/`](docs/svg) | Each schematic sheet as SVG (zoomable in the browser) |
| [`5wy19/5wy19_converted.kicad_pro`](5wy19/5wy19_converted.kicad_pro) | KiCad project. Open this file. |
| [`5wy19/5wy19_converted.kicad_sch`](5wy19/5wy19_converted.kicad_sch) | Root schematic (hierarchical, 10 sub-sheets, see below) |
| [`5wy19/5wy19_converted.kicad_pcb`](5wy19/5wy19_converted.kicad_pcb) | PCB layout traced from the real board |
| [`5wy19/5wy19_converted.net`](5wy19/5wy19_converted.net) | Exported netlist |
| [`5wy19/gerbers/`](5wy19/gerbers) | Gerber, drill and Altium files of the traced PCB layers |
| [`5wy19/libraries/`](5wy19/libraries) | Custom KiCad symbols (`SIMK43`, `c167`) and footprint (`C167.pretty`) |
| [`5wy19/datasheets/`](5wy19/datasheets) | Datasheets of the ICs and discrete parts identified on the board |
| [`5wy19/Unknown ICs Pinout and Connections.txt`](5wy19/Unknown%20ICs%20Pinout%20and%20Connections.txt) | Notes on custom-marked (ATMxx / TYxx) chips: pin-by-pin wiring to the MCU and harness connector, and matched generic parts |

### Schematic sheets

| Sheet | View | KiCad source | Contents |
|---|---|---|---|
| MCU | [SVG](docs/svg/simk43-5wy19-mcu.svg) | [`MCU.kicad_sch`](5wy19/MCU.kicad_sch) | Infineon (Siemens) **SAK-C167CS-LM** 16-bit microcontroller, clock, reset |
| Flash Memory | [SVG](docs/svg/simk43-5wy19-flash-memory.svg) | [`flash.kicad_sch`](5wy19/flash.kicad_sch) | **AM29F400BB** 4 Mbit parallel flash (the firmware / calibration you read and write when tuning) |
| Power Supply | [SVG](docs/svg/simk43-5wy19-power-supply.svg) | [`pwr.kicad_sch`](5wy19/pwr.kicad_sch) | **A2C20219** ECU power supply / regulator IC |
| CANBUS | [SVG](docs/svg/simk43-5wy19-canbus.svg) | [`can.kicad_sch`](5wy19/can.kicad_sch) | **PCA82C250** CAN transceiver, **B82793** common-mode choke |
| Ignition Coil Driver | [SVG](docs/svg/simk43-5wy19-ignition-coil-driver.svg) | [`igadrv.kicad_sch`](5wy19/igadrv.kicad_sch) | **ISL9V5036** ignition IGBTs |
| Knock Control | [SVG](docs/svg/simk43-5wy19-knock-control.svg) | [`knockctrl.kicad_sch`](5wy19/knockctrl.kicad_sch) | **TPIC8101** knock sensor interface |
| IO Drivers | [SVG](docs/svg/simk43-5wy19-io-drivers.svg) | [`iodriv.kicad_sch`](5wy19/iodriv.kicad_sch) | **MC33385** low-side drivers (injectors, idle control, purge, O2 heaters, CVVT), **HIP0045** relay/lamp drivers |
| Logic ICs | [SVG](docs/svg/simk43-5wy19-logic-ics.svg) | [`logic_ic.kicad_sch`](5wy19/logic_ic.kicad_sch) | 74HCT574 / 74HC32 / 74HC08 glue logic, chip selects |
| Sensor Logic | [SVG](docs/svg/simk43-5wy19-sensor-logic.svg) | [`sensor_logic.kicad_sch`](5wy19/sensor_logic.kicad_sch) | Sensor input conditioning: crank (CKP), cam (CMP), MAF, IAT, coolant and oil temperature, TPS, upstream/downstream O2, fuel tank pressure, vehicle and wheel speed, A/C switches |
| Connectors | [SVG](docs/svg/simk43-5wy19-connectors.svg) | [`connector.kicad_sch`](5wy19/connector.kicad_sch) | Vehicle harness connector pinout |

### Main parts identified

| Function | Part on board | Generic equivalent |
|---|---|---|
| Microcontroller | SAK-C167CS-LM | Infineon (Siemens) C167CS |
| Program / calibration flash | AM29F400BB-90SC | AMD / Spansion Am29F400B |
| Low-side driver (×3) | ST ATM38E, Motorola TY94085DH | NXP / Motorola **MC33385** |
| Relay / lamp driver | ST ATM39B | Renesas / Intersil **HIP0045** |
| Knock sensor IC | TP1C8101DW / ATM40LN | TI **TPIC8101** |
| Ignition IGBTs | ISL9V5036S3ST | onsemi / Fairchild ISL9V5036 |
| CAN transceiver | PCA82C250 | NXP PCA82C250 |
| Power supply IC | A2C20219 | Continental / Siemens A2C20219 |

## Which ECU is this?

- **Manufacturer:** Siemens VDO (now Continental)
- **Family:** SIMK4x, specifically **SIMK43**; much of it also applies to **SIMK41**
- **Hardware:** **5WY19xx**
- **Vehicles:** Hyundai GK platform (Tiburon / Coupe / Tuscani) with the 2.0 L Beta engine (G4GC), and
  other Hyundai / Kia models of the same era that use SIMK43
- **Engine functions covered:** sequential fuel injection (4 cyl), wasted-spark ignition,
  knock control, idle speed actuator, CVVT oil control valve, EVAP purge and canister close valve,
  upstream and downstream O2 sensor heaters, fan / A/C / fuel pump / main relays, MIL and immobilizer
  lamps, tachometer output, CAN bus

## How to open it

1. Install [KiCad](https://www.kicad.org/) **9** or newer (free, Windows / macOS / Linux).
2. Clone the repository:
   ```bash
   git clone https://github.com/OpenGK-org/ecu-reverse-engineering.git
   ```
3. Open `5wy19/5wy19_converted.kicad_pro`. Symbols are embedded in the schematic, so it opens without
   extra setup. To reuse the custom parts in your own designs, add `5wy19/libraries/SIMK43.kicad_sym`,
   `5wy19/libraries/c167.kicad_sym` and `5wy19/libraries/C167.pretty` to your library tables.

### Regenerating the PDF and SVG exports

After editing the schematic, refresh `docs/` with `kicad-cli` (on a Flatpak install, use
`flatpak run --command=kicad-cli org.kicad.KiCad` in place of `kicad-cli`):

```bash
kicad-cli sch export pdf 5wy19/5wy19_converted.kicad_sch -o docs/SIMK43_5WY19_schematic.pdf
kicad-cli sch export svg 5wy19/5wy19_converted.kicad_sch -o docs/svg
```

SVG files come out named after the sheet (`5wy19_converted-MCU.svg`). Rename them to the
`simk43-5wy19-<sheet>.svg` names linked above.

## Why this exists

ECU tuning and custom firmware work usually stop at the software. Knowing the hardware is what makes it
possible to:

- understand which MCU port / pin drives which actuator or reads which sensor when reading the
  disassembly in Ghidra or IDA
- repair ECUs (blown injector or ignition drivers, damaged power supply)
- build add-ons, piggybacks or bench harnesses
- write [custom firmware](https://github.com/OpenGK-org/opengk-custom-firmware) for the SIMK43

## Related OpenGK projects

- [opengk-custom-firmware](https://github.com/OpenGK-org/opengk-custom-firmware): custom firmware for the SIMK43 ECU
- [opengk-simk](https://github.com/OpenGK-org/opengk-simk): XDF tuning definitions, ADX logging definitions, DBC CAN definitions and stock firmware for SIMK4x
- [GKFlasher](https://github.com/Dante383/GKFlasher): read and flash SIMK4x ECUs over the OBD-II port
- [gk-tuner](https://github.com/OpenGK-org/gk-tuner): GK Tuner app
- [ghidra_scripts](https://github.com/OpenGK-org/ghidra_scripts): Ghidra scripts for SIMK4x firmware analysis
- [smartra_bruteforce](https://github.com/OpenGK-org/smartra_bruteforce): SMARTRA immobilizer PIN recovery
- [gds4all](https://github.com/OpenGK-org/gds4all): parser for Hyundai GDS definitions

## Status

The schematic is complete apart from possible oversights. Component values marked with `?` were not
measured with certainty. Corrections are welcome: open an issue or a pull request, ideally with a photo
or measurement.

## License

[GNU GPL v3](LICENSE). Datasheets in `5wy19/datasheets/` belong to their respective manufacturers and are
included for reference only.

## Disclaimer

This is independent reverse engineering for interoperability, repair and education. It is not
affiliated with or endorsed by Siemens, Continental, Hyundai or Kia. Modifying an engine control unit can
affect emissions compliance, warranty and road legality where you live.
