# Pixhawk 6C Mini: setup, maintenance and integration

Working notes for the Sky-Fi flight controller. Firmware is **ArduCopter** (locked decision; ArduPilot-on-ESP32 rejected). Ground station software: **Mission Planner** (Windows) or **QGroundControl** (any OS); either works.

> Status (2026-12-04): board is going into an **X400 quad X frame** (4 motors). Read-only check-in found it running **PX4 1.16.0**, unconfigured (generic quad, no outputs/RC/GPS set). Bench PC is Windows 11 (COM3). Decision pending: flash ArduCopter (recommended) or stay on PX4.

## 1. Board facts that matter

| Item | 6C Mini detail |
|---|---|
| MCU | STM32H743, dual vibration-isolated IMUs with heater |
| Connectors | JST-GH throughout |
| Serial ports (ArduPilot) | SERIAL0 = USB, SERIAL1 = TELEM1, SERIAL2 = TELEM2, SERIAL3 = GPS1, SERIAL4 = GPS2, SERIAL6 = debug. **No TELEM3** (SERIAL5) on the Mini |
| Outputs | 8 IO outputs (MAIN) + 6 FMU outputs (AUX 1-6). FMU outputs do DShot; IO outputs need `BRD_IO_DSHOT=1`. X400 quad: ESC signals on MAIN 1-4 |
| Power | POWER1/POWER2 analog power-module ports (PM02). Defaults: `BATT_MONITOR=4`, volt pin 8, curr pin 4 |
| Firmware target | `Pixhawk6C` folder on firmware.ardupilot.org (`Pixhawk6C-bdshot` for bidirectional DShot) |

Sources: [ArduPilot Pixhawk 6C/6C Mini page](https://ardupilot.org/copter/docs/common-holybro-pixhawk6C.html), [PX4 6C Mini page](https://docs.px4.io/main/en/flight_controller/pixhawk6c_mini).

## 2. First connection ("check in")

1. Props OFF. USB-C only, no flight battery.
2. Open Mission Planner/QGC and connect (USB, auto baud). Note what the banner says: `ArduCopter V4.x.x` or `PX4`.
3. Record: firmware + version, board ID, `FRAME_CLASS`/`FRAME_TYPE`, any pre-arm messages (Messages tab).
4. **Export a full parameter file before changing anything** and commit it to `docs/flight-controller/params/` as `YYYY-MM-DD-<note>.param`.
5. Download any onboard logs (DataFlash, SD card) before flashing; upgrades can wipe flash-stored logs.

## 3. Flashing / upgrading firmware

- Current stable: **Copter 4.7.0** (released 22 Jul 2026). 4.7 renamed and rescaled many parameters to SI units (e.g. `ANGLE_MAX` -> `ATC_ANGLE_MAX` in degrees, `RTL_ALT` -> `RTL_ALT_M`, `WPNAV_SPEED` -> `WP_SPD`). Mission Planner migrates them; **re-check any value you set by hand**, and update QGC to the latest build. [Release notes](https://discuss.ardupilot.org/t/copter-4-7-0-released/144650).
- If it currently runs PX4: Mission Planner > Install Firmware > Multirotor (or QGC > Firmware > ArduPilot, ChibiOS, Multi-Rotor, `Pixhawk6C`). The ArduPilot bootloader takes over from PX4 cleanly.
- After any flash: re-load the saved param file only for the same major version; across 4.6 -> 4.7 let the firmware migrate and then diff.

## 4. Setup checklist (in order)

- [ ] **Frame**: X400 quad X = `FRAME_CLASS=1`, `FRAME_TYPE=1` (S900 hexa would be `FRAME_CLASS=2`).
- [ ] **Accel calibration** (6-sided) and **level** calibration with the board in the airframe.
- [ ] **Compass**: use the GPS-mast compass; disable or deprioritise the internal one if it shows interference. Re-run compass cal **with the tether and router payload fitted** (power cables near the FC distort it).
- [ ] **Radio**: RC calibration, flight modes (suggest Loiter / AltHold / Land / RTL), arm/disarm on a switch, emergency motor stop on a switch.
- [ ] **ESCs and motors**: `MOT_PWM_TYPE` matching the ESCs, ESC calibration (not needed for DShot), Motor Test tab at low throttle with props off: check order and direction for every motor.
- [ ] **Battery monitor**: PM02 on POWER1; verify voltage against a meter and set the current scale.
- [ ] **Serial**: TELEM1 to DroneBridge ESP32 → `SERIAL1_PROTOCOL=2` (MAVLink2), `SERIAL1_BAUD=115` (match DroneBridge). TELEM2 kept free for a companion computer later.
- [ ] **Failsafes** (tether-specific values below).
- [ ] **Logging**: SD card in, default `LOG_BITMASK`, `LOG_DISARMED=0`.
- [ ] Param export + commit.

### Tether-specific safety settings

The tether is the physical geofence, so make the software one slightly tighter:

| Setting | Suggested | Why |
|---|---|---|
| `FENCE_ENABLE` / `FENCE_TYPE` | 1 / circle + max altitude | Keeps the drone inside the tether cone |
| `FENCE_RADIUS` | ~0.5 x tether length | Horizontal drift with a slanted tether |
| `FENCE_ALT_MAX` | tether length minus ~5 m, and ≤ site/regulatory ceiling (UK A3: 120 m) | Never pull the tether taut |
| `FENCE_ACTION` | Land (not RTL) | RTL climbs to RTL altitude first, which a tether may not allow |
| `FS_GCS_ENABLE` | Land | Ground station lost = come down |
| `FS_THR_ENABLE` | Land | RC lost = come down |
| `BATT_FS_LOW_ACT` / `BATT_FS_CRT_ACT` | Land | Tether power lost, battery is the reserve |
| `FS_EKF_ACTION` | Land | |
| `RTL_ALT_M` (4.7) | ≤ fence ceiling | In case anything still triggers RTL |

Check names against your firmware version in the Full Parameter List before writing them; 4.7 renamed several.

## 4b. Bench bring-up order (X400 quad)

Props off until stage 5; USB only until stage 4; never (un)plug with the flight battery connected. Add one thing at a time.

1. **Mount**: arrow forward, near CG, on damping foam/mount, away from battery/ESC leads; GPS on mast, arrow forward.
2. **USB only**: install Mission Planner (ArduCopter) or QGC (PX4); confirm sensors healthy; flash; frame Quad X; accel (6-side) + level cal in the frame.
3. **Peripherals, one at a time on USB**: GPS -> GPS1, compass cal; receiver (SBUS -> RC IN, CRSF/ELRS -> TELEM2), RC cal, modes, arm + motor-stop switches; DroneBridge ESP32 -> TELEM1, connect GCS over Wi-Fi.
4. **Battery, props off**: smoke stopper/current-limited first power; verify PM voltage with a meter; ESC signals on MAIN 1-4; motor test (FR + BL CCW, FL + BR CW; Mission Planner letters go A-D clockwise from front-right); arm/disarm/motor-stop; RC-off and GCS-loss failsafe tests.
5. **First props-on hover**: outdoors, clear area, 1-2 m in Stabilize then AltHold; land, pull the log, review vibration and power.

## 4c. Power train (as built, 2026-12-04)

- ESCs: T-Motor V60A FOC, 6-14S (18-60 V, malfunction >63 V), no BEC, fixed PWM range 1040-1940 us, no throttle calibration. Leads: white/black = PWM signal+GND to I/O PWM OUT 1-4; green/yellow/grey = DroneCAN (optional later, gives per-motor telemetry); round plug = motor encoder.
- Motors: T-Motor VL6011 KV180 (matched set, 12S, 22in props - check frame spacing).
- Battery: 2 x 6S in series via harness = 12S (50.4 V full). Charge packs separately; check they match before pairing.
- Power module: PM06D on hand is digital (5X/6X only) - do not use. Needed: analog 14S module with enough current; Holybro PM08 (200 A) recommended.
- Tether: own supply at ~60 V. Must NOT go straight onto the 12S bus: step down with an on-drone DC-DC to ~48-49 V and OR it with the battery through an ideal-diode module. Account for ESC regen spikes.

## 5. Maintenance routine

**Before every flight session**
- [ ] Connect, check firmware version unchanged and no new pre-arm warnings.
- [ ] Compass/GPS health, HDOP and sats on the HUD.
- [ ] Battery voltage reads true; tether power present.
- [ ] Props, motor mounts, FC damping mount, JST-GH connectors seated.

**After every flight session**
- [ ] Download the DataFlash log; review vibration (`VIBE`), power (`POWR`, `BAT`), EKF and any failsafe events in Mission Planner or [UAV Log Viewer](https://plot.ardupilot.org).
- [ ] Note anything odd in a log entry (date, site, issue) in this folder.

**Monthly / after any hardware change**
- [ ] Re-run compass and accel cal if anything near the FC moved.
- [ ] Check for a new stable ArduCopter release; read its notes before upgrading, never upgrade the week of a flight.
- [ ] Export params, commit, and diff against the last export.

## 6. Integration outline

```
EnviroWeather/anemometer ─► Presto ─USB─► Pi 5 (skyfid) ──WiFi──► DroneBridge ESP32 ─TELEM1─► Pixhawk 6C Mini
                                            ▲   │                                              │
                       phone (wizard) ──────┘   └─ auto-land policy (wind, gust, battery) ─────┘
                                                Elistair Safe-T tether: power up, tension/length telemetry (TBC)
```

1. **Telemetry link (now)**: DroneBridge ESP32 on TELEM1 bridges MAVLink to the Pi's control Wi-Fi. Mission Planner/QGC on a laptop can also attach to the same UDP stream for bench work.
2. **Replace the simulator in skyfid**: `server/internal/core/drone.go` is a stand-in with the same inputs/outputs. Add a MAVLink-backed implementation (Go: `github.com/bluenviron/gomavlib`) that maps:
   - `HEARTBEAT` / `EXTENDED_SYS_STATE` → `State` (grounded / ascending / airborne / descending)
   - `GLOBAL_POSITION_INT.relative_alt` → `Alt`
   - `SYS_STATUS` / `BATTERY_STATUS` → `Batt`; a second battery monitor on POWER2 measuring the tether feed → `Power` = tether/battery
   - `core.Station.Land` → `MAV_CMD_NAV_LAND` (or set mode LAND), with `COMMAND_ACK` reported back as the land result
   - `core.Station.Launch` → set GUIDED, arm, `MAV_CMD_NAV_TAKEOFF` to the gate-approved altitude
   - skyfid sends its own `HEARTBEAT` at 1 Hz so `FS_GCS_ENABLE` lands the drone if the Pi dies.
3. **Weather-triggered landing**: already implemented in `core/policy.go` (sustained wind, gusts, low battery). Once step 2 exists it lands the real drone through the same `Station.Land` path. Add lightning (AS3935) and ADS-B as further trip conditions. The Pixhawk failsafes in section 4 remain the last line of defence and must not depend on the Pi.
4. **Geofence from the wizard**: push the site pin, tether radius and altitude ceiling from the pre-flight gate as `FENCE_*` params / a fence upload before arming.
5. **Tether telemetry**: Elistair Safe-T exposes tension and length on its ground unit; find out its data interface (serial/Ethernet) and feed it into skyfid as `Tether`.
6. **Testing without hardware**: run ArduCopter SITL (`sim_vehicle.py -v ArduCopter --frame quad`) and point skyfid at its UDP port. Every integration step above can be developed and demoed this way before the board is in the air.
7. **Later**: companion computer on TELEM2 (Pi Zero 2W or the router itself) for onboard logging, video or a local land trigger if the Wi-Fi link drops.
