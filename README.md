# Eltek Flatpack2 shelf controller for ESPHome

Use surplus Eltek Flatpack2 telecom rectifiers as a BMS-directed charger for a
48 V LiFePO4 bank.

An ESP32 on the shelf's CAN bus runs up to four Flatpack2 48/2000 HE rectifiers
as one charger. With the optional **Follow YamBMS** mode, it takes its charge
voltage and current from a [YamBMS](https://github.com/Sleeper85/esphome-yambms)
node and runs the charge loop itself, so charging keeps working when Home
Assistant is down. It has been the main charger on a four-rectifier, 48 V
LiFePO4 installation since November 2026.

## What it does

- **Charges to the BMS's targets.** Shelf voltage follows the requested charge
  voltage, and the current limit closes on *battery* current, so the bank gets
  the requested current while the shelf also carries the loads.
- **Protects high cells.** A soft/hard brake on the highest cell of any pack cuts
  charge current, then walks the voltage down if a cell keeps rising.
- **Fails safe.** If YamBMS goes quiet the shelf holds its setpoints, then drops
  to a float voltage at a low current. If the controller itself stops, the
  rectifiers fall back to a voltage you program into them.
- **Manages the shelf.** Discovery by serial, login and enumeration,
  capability-aware current sharing, fault decoding, efficiency parking,
  redundancy, and make-before-break duty rotation by runtime.
- **Corrects per-unit voltage error.** Individual rectifiers regulate up to
  0.2 V high; an offset table keyed by serial trims the shared setpoint.
- **Caps total current** at a figure sized to your AC feed.
- **Integrates with Home Assistant** through ESPHome: per-rectifier telemetry,
  shelf controls, an example dashboard card and a runtime ledger.

No Smartpack controller is needed. The hardware is an M5Stack Atom Lite with
the isolated ATOMIC CANBus Base.

For people building their own controller, [docs/PROTOCOL.md](docs/PROTOCOL.md)
describes the observed 125 kbit/s extended-ID protocol: discovery, enumeration,
broadcast setpoints, parking, acknowledgements, telemetry and fail-safe timing.

> [!CAUTION]
> Rectifiers contain lethal mains voltage and can deliver destructive DC fault
> current. The voltage values in this repository are examples for one 48 V
> installation, not safe defaults for another battery. Use correct fusing,
> conductors, enclosure, isolation, pre-charge, and battery-specific limits.

## How it fits together

```
YamBMS node ──encrypted UDP──► M5Stack controller ──CAN──► Flatpack2 shelf ──► 48 V bank
 (CVL, CCL, battery current,      (charge loop,              (up to 4 units)
  max cell, charge allowed)        brake, fallbacks)
                                        │
                                        └── ESPHome API ──► Home Assistant (optional)
```

Without YamBMS, the controller works as a charger whose voltage and current you
set from Home Assistant.

## Start here

1. Read [Installation and operation](docs/INSTALLATION.md).
2. Edit every pack-specific substitution in
   [`esphome/m5stack-eltek-shelf.yaml`](esphome/m5stack-eltek-shelf.yaml).
3. Copy `esphome/secrets.example.yaml` to `esphome/secrets.yaml` and supply your
   own values.
4. Compile before connecting the CAN interface to a live shelf.
5. Commission in **Observe Mode** first, then enable transmission deliberately.
6. To charge from YamBMS, follow [Follow YamBMS](docs/FOLLOW-YAMBMS.md).

## Repository contents

| Path | Purpose |
|---|---|
| `esphome/m5stack-eltek-shelf.yaml` | Current four-slot ESPHome controller |
| `examples/home-assistant/` | Optional generic helpers, automations, runtime ledger, and Lovelace card |
| `examples/yambms/` | Sender block for a YamBMS node feeding Follow YamBMS |
| `docs/FOLLOW-YAMBMS.md` | The local charge loop, high-cell brake, and per-rectifier offset correction |
| `docs/INSTALLATION.md` | Hardware, wiring, deployment, operation, safety, and troubleshooting |
| `docs/PROTOCOL.md` | Observed CAN behavior, inference boundaries, and tested differences |
| `evidence/` | Anonymized three-rectifier telemetry and concise capture summaries |
| `CHANGELOG.md` | Release notes and known limitations |

## Verified scope

Bench work began 2026-08-28/29 with two units and was extended on 2026-09-20
with a third. Since November 2026 four units have charged a 48 V LiFePO4 bank
under Follow YamBMS. All tested rectifiers identified as Flatpack2 48/2000 HE,
built between 2013 and 2019. Behavior may differ on other models or firmware.

Verified results include:

- 125 kbit/s CAN with 29-bit identifiers and the DC negative rail as reference.
- Discovery by hello, login request, and an enumeration prompt that works while
  units are already logged in.
- One broadcast output setpoint whose current value is **per carrying unit**.
- Autonomous current sharing between rectifiers.
- Real-time capability polling: about 25.4–26.9 A at 117–122 VAC and 42.2 A at
  233–246 VAC on the tested units.
- Addressed park/release through `0x05XXAC02`; `AC00` is a rectifier response,
  not a second command.
- Park keepalive expiry that returns units to service if the controller stops.
- Two-unit bench rotation without bus sag or alarms, followed by ten consecutive
  automatic three-unit handovers in live Home Assistant history. Every live
  handover used a 60-second `1 → 2 → 1` make-before-break sequence, with no
  zero-active interval and observed output voltage of 53.91–54.10 V.
- Three-unit transitions among 1 running / 2 parked, 3 running, and redundant
  2 running / 1 parked states.
- Follow YamBMS on a live bank: settling to the requested battery current, soft
  and hard brakes, link loss and recovery, and Home Assistant restarts. See
  [Follow YamBMS](docs/FOLLOW-YAMBMS.md#verified-live).
- All six pairs of four units sharing current within 0.5 A with offset
  correction on.

## Important limits

- Three-unit automatic rotation is verified. Serial-bound runtime restoration
  across an actual controller reboot remains unverified: the recorded controller
  reboots predate the current Home Assistant runtime ledger. High-load capacity
  also remains untested.
- During make-before-break walk-in, the broadcast-only setpoint can temporarily
  allow aggregate output above the requested shelf limit. It is bounded by the
  `shelf_aggregate_max` substitution.
- A parked rectifier still communicates; `Online` is not the same as carrying.
- The 2019 unit parked correctly but did not return the `AC00` acknowledgement
  seen from both older units. A missing acknowledgement is not proof of failure.
- Runtime totals can be injected into the controller for rotation ordering;
  persistence and serial-to-record accounting belong in Home Assistant because
  the rectifiers do not report lifetime runtime. The example runtime-ledger
  automations do the serial-to-record accounting.
- Diagnostic sniff/probe controls remain in the YAML for commissioning and
  reverse engineering. Keep them disabled in normal operation.
- The controller cannot express the Smartpack's `FF FF` “no current limit” mode.

## Attribution and license

The controller grew from the MIT-licensed work in
[taHC81/Eltek-Flatpack2-ESPhome](https://github.com/taHC81/Eltek-Flatpack2-ESPhome)
and protocol groundwork in
[the6p4c/Flatpack2](https://github.com/the6p4c/Flatpack2). New code and
documentation in this repository are released under the [MIT License](LICENSE).
Eltek and Flatpack are trademarks of their respective owner; this is an
independent community project.
