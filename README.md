# Tigo TS4 optimizers → Home Assistant without the Tigo cloud (USR-DR134 + TapTap)

Per-panel **power, voltage, current and temperature of every Tigo TS4 optimizer** in Home Assistant, locally,
by passively listening to the RS485 bus between the **Tigo CCA** and the **TAP** with a cheap
**USR-DR134 RS485 → Ethernet converter** and the **TapTap** add-on (MQTT discovery).

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

No soldering, no ESP, the Tigo system keeps working normally (the converter only listens).

## What you need
* **USR-DR134** (RS485, DIN rail, 5–24 V DC) – any RS485-to-TCP converter in *TCP server / transparent* mode works
* **TapTap** Home Assistant add-on: [litinoveweedle/hassio-addons](https://github.com/litinoveweedle/hassio-addons/tree/main/taptap)
  (uses [taptap](https://github.com/willglynn/taptap) by Will Glynn)
* MQTT broker (Mosquitto add-on)

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Wiring
![Wiring schematic](docs/wiring.png)

<p>
<img src="docs/cca-photo.jpg" width="330" alt="Tigo CCA with the UTP cable to the TAP">
<img src="docs/usr-dr134.png" width="330" alt="USR-DR134 (illustration)">
</p>

*Left: my Tigo CCA on the DIN rail under the 12 V supply – the UTP cable to the TAP goes into the GATEWAY terminal,
the converter is connected to the same A / B / GND. Right: USR-DR134 (illustration).*

Connect the converter **in parallel** to the RS485 lines going from the CCA to the TAP (gateway) – don't cut the
TAP line, the CCA must keep working:

| USR-DR134 | Tigo CCA "Gateway" terminal |
|---|---|
| A (+) | A |
| B (−) | B |
| GND | GND (recommended) |

Power the converter from 5–24 V DC – e.g. the same 12 V supply as the CCA, or its own adapter. Ethernet to your LAN.

## Converter settings (USR web UI)
| Setting | Value |
|---|---|
| Baud rate / format | **38400, 8N1**, no flow control |
| Work mode | **TCP Server** |
| Local port | **23** |
| IP | static (or a DHCP reservation) |
| Modbus gateway | **off** (transparent) |

## TapTap add-on configuration
```yaml
taptap_address: <converter-ip>
taptap_port: 23
mqtt_server: <ha-ip>
mqtt_port: 1883
mqtt_user: <mqtt-user>
mqtt_pass: <mqtt-password>
taptap_topic_name: tigo
taptap_modules:          # STRING:INDEX:SERIAL – serial (barcode) from the optimizer label / Tigo app
  - "A:1:4-XXXXXXX"
  - "A:2:4-XXXXXXX"
  # … one line per optimizer
  - "B:1:4-XXXXXXX"
taptap_update: 10
taptap_timeout: 180
ha_discovery_prefix: homeassistant
ha_strings_availability_online: true
ha_nodes_sensors_recorder: [energy]
```
Tip: the module **barcode** is on every optimizer sticker and in the Tigo installer map. With `taptap_modules`
set, entities get readable names like `sensor.tigo_a1_power` and `sensor.tigo_string_a_power_sum`.

## What you get (MQTT discovery)
* Per optimizer: power, voltage in/out, current, temperature, duty cycle, RSSI, daily energy
* Per string and total: sum / min / max / avg of power and voltage, energy
* Optimizers sleep at night / under snow → their sensors become `unknown`

## Useful extras (Home Assistant)
**"Stable" sensor** – keeps the last value while the optimizer sleeps (nicer graphs and cards):
```yaml
template:
  - trigger:
      - trigger: state
        entity_id: sensor.tigo_a1_power
    sensor:
      - name: "Tigo A1 Power Stable"
        unique_id: tigo_a1_power_stable
        unit_of_measurement: "W"
        device_class: power
        state_class: measurement
        state: >
          {% if is_number(trigger.to_state.state) %}{{ trigger.to_state.state | float }}
          {% else %}{{ this.state }}{% endif %}
```
**"Panel not responding" alert** – optimizers report only on change, so compare `last_changed` of each
`*_energy` sensor while the array produces > 300 W, and notify when one panel is silent for N minutes while the
others report (a typical sign of a shaded, dirty or failing panel / optimizer).

## Troubleshooting
* No data: check A/B polarity (swap them), baud 38400, and that nothing else is connected to port 23
* Data only from some modules: wait a few minutes after sunrise – optimizers wake up one by one
* Use the add-on log (`log_level: debug`) to see the raw frames

## More projects by OLAF

* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
