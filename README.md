# neo-ha

Integrate the S-Thermatik NEO fireplace controller ("NEO basic", Bluetooth LE) into Home Assistant.

The protocol is documented in [PROTOCOL.md](PROTOCOL.md): a simple register protocol over
the characteristics FFF1 (addresses) and FFF2 (values). The link must be encrypted: pairing uses the fixed PIN 000000.

## Contents

| Path | |
|---|---|
| `esphome/kamin-neo.yaml` | ESPHome configuration for an ESP32 next to the fireplace → Home Assistant |
| `esphome/lang/en.yaml`, `esphome/lang/de.yaml` | entity names in English / German |
| `homeassistant/dashboard-kamin.yaml` | Home Assistant dashboard for the fireplace (German entity names) |
| `homeassistant/automation-kamin-tuer-alarm.yaml` | Automation: phone alarm when the door stays open while the fire burns |
| `tools/neo_read.py` | Python script (bleak) that reads the registers periodically – read only |
| `tools/pklg_dump.py` | converts PacketLogger traces into readable ATT traffic |
| `captures/` | your own PacketLogger captures (not in the repo, see `.gitignore`) |

## ESPHome

1. Create `esphome/secrets.yaml` from `secrets.yaml.example`.
2. Pick the entity language in `kamin-neo.yaml` (see below).
3. Flash `kamin-neo.yaml` to an ESP32 (not an ESP8266 – it has no Bluetooth).
4. Close the phone app and look for `Found NEO basic: XX:XX:…` in the ESPHome log.
5. Set `neo_mac` under `substitutions:` to exactly that address and flash again.
   If the address doesn't match, the ESP32 keeps scanning and never connects; the log then
   warns `... ble_client mac_address is different`. On success you see `NEO connected`.
6. Add the device in Home Assistant via the ESPHome integration.

### Entity language

Entity names come from a language file that is included as a package. English is the default;
for German, swap the comment in `kamin-neo.yaml`:

```yaml
packages:
  # lang: !include lang/en.yaml
  lang: !include lang/de.yaml
```

Pick the language before adding the device to Home Assistant. Switching later renames the entities,
and newly added entities get entity IDs based on the new names.

| English | German | Type |
|---|---|---|
| Flue gas temperature | Abgastemperatur | sensor (°C) |
| Air damper | Luftschieber | sensor (%) |
| Heating power | Heizleistung | sensor (1–3) |
| Register 1EA2 | Register 1EA2 | sensor (°C), register 0x1EA2 (always 23, likely a constant) |
| Phase (raw value) | Phase (Rohwert) | sensor, register 0x1CD4 (always 3, not the burn phase) |
| Register 1E82 | Register 1E82 | sensor; burn phase (see PROTOCOL.md) |
| Room temperature (1D98) | Raumtemperatur (1D98) | sensor (°C), register 0x1D98, slow temperature (~25–45 °C) |
| Air damper manual | Luftschieber manuell | binary sensor |
| Fireplace door | Kamintür | binary sensor (door) |
| Set heating power | Heizleistung einstellen | number (1–3) |
| Set air damper manually | Luftschieber manuell setzen | number (0–100 %) |
| Air damper automatic | Luftschieber Automatik | switch |
| Fireplace Bluetooth connected | Kamin Bluetooth verbunden | switch |
| Lighting active (1E2A) | Anheizen aktiv (1E2A) | sensor, register 0x1E2A: 128 from lighting until the first reload alarm, else 0 |
| Reload alarm (1E8C) | Nachlege-Alarm (1E8C) | sensor, register 0x1E8C: 1 shortly after a reload alarm (phase 3) until phase 4 or the door opens, else 0 |
| Register 1EF2, 1E64, … (16) | Register 1EF2, 1E64, … | diagnostic sensors: raw values of the registers the app reads whose meaning is unknown (see PROTOCOL.md); the extra ones are read every ~60 s |

To add another language, copy `lang/en.yaml`, translate the values and include the new file.

The controller only allows **one** Bluetooth connection. Turning off the
"Fireplace Bluetooth connected" switch makes the ESP32 disconnect so the phone app can connect again.

> **Untested on the ESP32.** Verify reading first, then cross-check the controls once against the app.
> After using the manual air damper, switch automatic mode back on.

## Home Assistant dashboard

![Fireplace dashboard in Home Assistant: phase and flue gas gauge, controls, history graphs, diagnostics](docs/images/dashboard-kamin.png)

`homeassistant/dashboard-kamin.yaml` is a ready-made dashboard (sections view, built-in cards only,
no HACS needed): current phase and flue gas temperature with a gauge, the controls, 5-hour history
graphs and a diagnostics row. It expects the German entity names with the device in the area
"Wohnzimmer" (entity IDs like `sensor.wohnzimmer_kamin_abgastemperatur`); adjust the IDs otherwise.

Create a new dashboard in Home Assistant, open the raw configuration editor and paste the file.
The phase (register 0x1E82) is shown as Aus, Zünden, Abbrand, Nachlegen, Ausglühen, Luftstoß or Glut halten; the names are in
the `namen` map in the first markdown card.

### Reload alarm

`homeassistant/automation-kamin-nachlegen.yaml` sends a phone notification when the burn phase
(register 0x1E82) switches to 3 (Nachlegen). That is the moment the stove itself beeps to ask for
more wood. Set your own `notify.mobile_app_…` action.

### Door alarm

`homeassistant/automation-kamin-tuer-alarm.yaml` sends a phone alarm when the fireplace door is open
for more than 1 minute while the fire burns (flue gas above 60 °C), repeating every minute until the
door is closed. Create a new automation, switch to YAML, paste the file and set your own
`notify.mobile_app_…` action. The iOS critical-alert sound needs critical alerts allowed for the
Home Assistant app.

## Python script

```sh
pip install bleak
python3 tools/neo_read.py | tee burn.log
```

The phone app must be closed while it runs.

## Reading traces

```sh
python3 tools/pklg_dump.py captures/my-trace.pklg
```

Capturing: use PacketLogger from the "Additional Tools for Xcode" (developer.apple.com/download/all)
and start the iOS app on the Mac after recording has started.

> Besides the fireplace, traces also contain Bluetooth advertisements from other devices in range
> (device names such as iPhone, AirPods). That is why `captures/` is in `.gitignore`.
