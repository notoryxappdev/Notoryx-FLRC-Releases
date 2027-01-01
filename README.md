# NOTORYX FLRC Releases

Downloads for NOTORYX FLRC, experimental firmware that sends data between radios using FLRC, a fast 2.4 GHz mode of the SX1280 and SX1281 radio chips.

**Status:** early development. There are no downloads yet, and nothing has been tested on a physical radio.

When a version is ready, it will appear on the [Releases page](https://github.com/notoryxappdev/Notoryx-FLRC-Releases/releases) with install steps, known limits and checksums.

## Hardware

FLRC needs a board with an SX1280 or SX1281 radio. Most mesh boards use other radio chips, such as the SX1262 or LR1110, and a firmware update cannot add FLRC to them.

The first board being worked on is the LILYGO T3-S3 with the SX1280 radio. No board is supported yet.

## Not available yet

- Range, speed or battery life measurements
- MeshCore compatibility
- A gateway between LoRa and FLRC

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX FLRC is firmware that makes a radio transmit. Installing it can change how the radio behaves, and a device's equipment authorization may not cover it with this firmware. This firmware is not FCC certified, doesn't grant a license and doesn't decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside the 2.4 GHz band (2400–2483.5 MHz) doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Nothing to install yet.** No board firmware has been released, and nothing has been tested on a physical radio.
- **Research project.** Speeds, range and compatibility with other networks are goals, not promises.
- **Not for emergencies or life safety.** Delivery and range are never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->
