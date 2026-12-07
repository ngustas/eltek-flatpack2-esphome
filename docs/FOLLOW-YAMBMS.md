# Follow YamBMS: local charge loop

With the **Follow YamBMS** switch on, the controller acts as a BMS-directed
charger. A [YamBMS](https://github.com/Sleeper85/esphome-yambms) node sends its
charge targets to the shelf controller over encrypted UDP, and the ESP32 runs the
charge loop itself. Home Assistant is not in the loop: it only holds settings and
shows status.

The switch defaults **off**. With it off, the controller behaves exactly as in
v0.1: setpoints come from Home Assistant or the UI.

> [!CAUTION]
> In this mode the shelf charges at whatever voltage YamBMS requests, within
> `follow_v_min`–`follow_v_max`. Set those two substitutions, `ha_lost_voltage`
> and the brake thresholds for your own pack before switching it on.

## Setup

1. Add [`examples/yambms/packet-transport-sender.yaml`](../examples/yambms/packet-transport-sender.yaml)
   to the YamBMS node's config and flash it.
2. Put the same `yambms_link_key` in both devices' `secrets.yaml`.
3. On the shelf controller, set `yambms_provider` to the YamBMS node's ESPHome
   `name:`. Check `follow_v_min`, `follow_v_max` and `ha_lost_voltage`, then flash.
4. Confirm `Follow Link Age` stays at a few seconds, then turn **Follow YamBMS** on
   and watch `Follow Status`.

UDP broadcast must reach the controller, so keep both devices on the same subnet.
ESP-NOW was considered as a transport but needs a fixed Wi-Fi channel, which a
mesh network does not guarantee.

## The link

YamBMS sends these every second, and again whenever one changes:

- requested charge voltage (CVL)
- requested charge current (CCL)
- battery current
- max cell voltage (any pack)
- pack voltage
- charging allowed

The packets are encrypted, and a rolling code rejects replayed packets.

## The loop (every 2 s)

| Output | Rule |
|---|---|
| Shelf voltage | CVL plus the brake trim (below), clamped to `follow_v_min`–`follow_v_max`. |
| Shelf current limit | Closed loop on **battery** current, so the battery gets CCL while the shelf also carries the loads: `limit = shelf_out + gain × (target − I_batt)`. The gain is `follow_gain` (0.4), or `follow_gain_down` (0.8) when the battery is more than `follow_overshoot_a` (8 A) above target, such as when an inverter-charger ramps in on top of the shelf. |
| Ceiling | The lowest of `Follow Max Current`, `Follow Schedule Cap` and the shelf's available current. Separately, the allocator never commands more than `shelf_aggregate_max` in total. |
| High-cell brake | Uses the max cell of any pack. At or above **Soft**, battery charge is capped at `Follow Balance Current` so the balancers can catch up. At or above **Hard**, battery charge is 0 A while the shelf still carries the loads. It releases at or below **Release**. |
| Brake voltage trim | A current brake alone cannot stop a full pack's high cell from creeping up, because the voltage keeps pushing it. While max cell ≥ Soft the setpoint is walked down 0.02 V per cycle (0.1 V at Hard). It is held between Release and Soft, and walked back up 0.01 V per cycle once max cell ≤ Release. `Follow Brake Max Trim` sets the floor, and 0 disables the trim. |
| Charging not allowed | Battery target is 0 A. The shelf still carries the loads. |
| Data 5–60 s old | **HOLD**: setpoints stay where they are, so the loop never steers on a stale battery current. |
| Data older than 60 s, or none yet | **FALLBACK**: `ha_lost_voltage` at `follow_fallback_current` or less. |

If another charger, such as an inverter-charger, also follows CCL on battery
current, the two share CCL rather than adding up, because both chase the same
battery current.

## Entities

Settings (kept across reboots and OTA updates):

- `Follow YamBMS` (switch, default off)
- `Follow Max Current`, `Follow Schedule Cap`, `Follow Balance Current`
- `Follow Brake Soft Voltage`, `Follow Brake Hard Voltage`, `Follow Brake Release Voltage`
- `Follow Brake Max Trim`

Status: `Follow Status` (a text line such as
`Following | CVL 55.2 V | CCL 80 A | target 80 A | brake off | max cell 3.412`),
`Follow Brake Level` (0/1/2), `Follow Brake Voltage Trim` and `Follow Link Age`.

`Follow Schedule Cap` exists so a Home Assistant time-of-use automation can limit
the shelf without touching the loop. Leave it at 166.8 (no cap) otherwise. The
controller applies it even when HA is away.

## Home Assistant loss

While following, losing Home Assistant changes nothing. In manual mode, the
HA-loss watchdog takes over: with no API client for `ha_lost_after_s` (300 s), it
lowers (never raises) the setpoints to `ha_lost_voltage` / `ha_lost_current`, once
per outage.

## Per-rectifier voltage offset correction

Flatpack2 units regulate slightly above their setpoint, and individual units
differ. Tested units ran +0.10 to +0.20 V high. Only the broadcast setpoint frame
is honoured, so a per-unit setpoint is not possible.

The controller lowers the **broadcast** by the smallest offset among the units
currently running, taken from the `rect_v_offsets` substitution. It uses the
smallest because paralleled units balance current, and the bus settles at the
lowest unit's real voltage. In testing, all six pairs of four units split the
current within 0.5 A, and the battery voltage did not depend on whether the
high-running unit was in the pair. The correction applies in every mode.

- To measure: run each unit alone at a fixed setpoint under a steady 10–20 A load.
  Read the battery voltage with an independent meter, fit it against unit current
  to remove the cable drop, and extrapolate to 0 A. Runtime hours decide which unit
  runs, so you can steer it by writing `Rectifier N Runtime Hours` and pressing
  **Shuffle Now**. Pause the runtime-push automation while doing this.
- Entries are `{"<12-digit serial>", <volts>f}` and are clamped to ±0.5 V. Slots
  are renumbered at every controller boot, so they are keyed by serial.
- `Rectifier Offset Correction` (switch, default on), `Rectifier Offset
  Correction Applied`, `Rectifier Broadcast Voltage` (what is actually sent) and
  `Rectifier N Voltage Offset` (read-only, per slot). The setpoint number and
  `Follow Status` still show the requested voltage.

## Verified live

On a 48 V LiFePO4 bank with four Flatpack2 48/2000 HE units:

- The battery settled at 11.9 A against a 12 A request within about 10 s.
- A Home Assistant restart did not interrupt following.
- Soft brake: battery charge went from 10.6 A to the 2 A target in about 20 s.
- Hard brake: applied at once (shelf at 0.1 A) with the max cell at 3.58 V.
- Link loss (YamBMS restart, about 70 s silent): HOLD for 55 s, FALLBACK at 61 s,
  then following again within seconds of the link returning. Before HOLD existed,
  steering on a frozen battery reading ran the shelf limit down to 0.1 A.
- Voltage trim: in float with the max cell resting at 3.52 V, it walked the
  setpoint down at 0.6 V/min as designed.
- Recovery after a grid outage exposed two transients, both fixed. All four units
  came back at 113 A for about 5 s, which `shelf_aggregate_max` now prevents. A
  wrapped unsigned link age caused one false FALLBACK, and the age is now signed.
  Neither fix has been exercised by another outage yet.

Not yet observed: a natural absorption → float transition with the trim active.
