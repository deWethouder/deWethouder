# deWethouder · Home Assistant and protocol reverse engineering

I build local integrations for heating, alarms, gates and home batteries. The part I enjoy most is working out what devices are saying to each other. Which radio message belongs to which room? Does a reply mean a controller received a command, or that the device actually changed state?

## Honeywell Evohome for Home Assistant

[**Evohome Controller**](https://github.com/deWethouder/ha-evohome-controller) brings room schedules, HR92 radiator valves and HCE80 underfloor heating into Home Assistant over RAMSES RF and MQTT. One of the trickiest parts is deciding who controls the heating. When the EvoTouch returns, Home Assistant pauses its own schedule so the two controllers don't compete.

For a closer look at the radio traffic, my [RAMSES ESP32-C6 gateway fork](https://github.com/deWethouder/ramses_esp) adds a live, passive monitor. Filter messages by device or message code and compare the raw payloads with temperatures and setpoints by zone.

[Protocol notes](https://github.com/deWethouder/ha-evohome-controller/wiki) · [Latest release](https://github.com/deWethouder/ha-evohome-controller/releases/latest) · [Nederlandse handleiding](https://github.com/deWethouder/ha-evohome-controller/blob/main/README.nl.md)

## From serial captures to working integrations

- **[TMT CB19 gate controller](https://github.com/deWethouder/CB19-GATE-CONTROL-SYSTEM)** — The reverse-engineering notes include hardware photos and serial captures. The Tasmota driver shows all 19 settings alongside their raw codes, so you can check each interpretation against the controller manual.
- **[Remeha Gateway](https://github.com/deWethouder/ha-remeha-gateway)** — An ESP32 reads boiler data over the serial service port and publishes it over MQTT. The [DDR protocol notes](https://github.com/deWethouder/ha-remeha-gateway/wiki) explain how the readings are mapped. Unknown boiler profiles stay read-only.
- **[Aritech Advisor Advanced ATS1000A-IP](https://github.com/deWethouder/ha-aritech-ats1000aip)** — The [ATS-IP notes](https://github.com/deWethouder/ha-aritech-ats1000aip/wiki) cover area and zone status bits and how to confirm alarm commands. A simulated panel lets me test those exchanges without operating a real alarm.

## Home battery scheduling

[**Kiwatt**](https://github.com/deWethouder/Kiwatt) combines ENTSO-E day-ahead prices with a solar forecast to decide when to charge a battery from the grid and how much energy to buy. The Python script writes the schedule over Modbus. The documentation includes Deye and Sunsynk register references.
