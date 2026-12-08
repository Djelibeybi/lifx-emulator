# CHANGELOG

<!-- version list -->

## v3.15.3 (2026-12-08)

### Bug Fixes

- Update upstream product registry
  ([`5d9a04e`](https://github.com/Djelibeybi/lifx-emulator/commit/5d9a04e3ec9e6f5dcbf2d65d3a8fdc208f1699bf))


## v3.15.2 (2026-11-29)

### Bug Fixes

- **specs**: Model the Floor Lamp Spot as a 3x1 matrix
  ([`cc53018`](https://github.com/Djelibeybi/lifx-emulator/commit/cc53018c0bf0a9da64856e9bce5c300038a137bc))


## v3.15.1 (2026-11-25)

### Bug Fixes

- Update upstream product registry
  ([`49e8b8b`](https://github.com/Djelibeybi/lifx-emulator/commit/49e8b8bd7ac3cd376c57709a90b9b9482cf25501))

- **specs**: Add specs for Floor Lamp Spot and new Luna products
  ([`eab6bee`](https://github.com/Djelibeybi/lifx-emulator/commit/eab6bee0091f6990e86d013c7cb7bf1e8976fee0))


## v3.15.0 (2026-10-18)

### Features

- Raw payload bytes for undecodable packets in the activity log
  ([#266](https://github.com/Djelibeybi/lifx-emulator/pull/266),
  [`fe931c3`](https://github.com/Djelibeybi/lifx-emulator/commit/fe931c3ef714472f573dc14efab05c49160c8d67))


## v3.14.0 (2026-10-18)

### Bug Fixes

- **handlers**: Reply StateZone (503) to single-zone legacy GetColorZones
  ([#262](https://github.com/Djelibeybi/lifx-emulator/pull/262),
  [`22aa6a2`](https://github.com/Djelibeybi/lifx-emulator/commit/22aa6a267ada5996be09dc0bb53361c2e50bf249))

### Features

- Shared location and group identifiers derived from labels
  ([#264](https://github.com/Djelibeybi/lifx-emulator/pull/264),
  [`36c92b1`](https://github.com/Djelibeybi/lifx-emulator/commit/36c92b1dd7c6ba3049b780be392dcee76ce9f287))

- Wildcard bind with interface filtering for LAN discovery
  ([#263](https://github.com/Djelibeybi/lifx-emulator/pull/263),
  [`9265f74`](https://github.com/Djelibeybi/lifx-emulator/commit/9265f74d95c836fca20e85b3773083dd87ace9a4))


## v3.13.0 (2026-10-18)

### Features

- Lazy transition engine for durations and waveforms
  ([#259](https://github.com/Djelibeybi/lifx-emulator/pull/259),
  [`2169256`](https://github.com/Djelibeybi/lifx-emulator/commit/2169256fb9bb0fdce368955bfe95611322d3ebd3))


## v3.12.7 (2026-10-08)

### Bug Fixes

- **handlers**: Record HEV last_power and drop unused waveform_duty_cycle
  ([#251](https://github.com/Djelibeybi/lifx-emulator/pull/251),
  [`dcebecc`](https://github.com/Djelibeybi/lifx-emulator/commit/dcebecc7e02de11590dc44d790dd89bf060ca309))


## v3.12.6 (2026-10-08)

### Bug Fixes

- **handlers**: Store every field Set handlers are sent
  ([#248](https://github.com/Djelibeybi/lifx-emulator/pull/248),
  [`55962cf`](https://github.com/Djelibeybi/lifx-emulator/commit/55962cf8a4990dc26acb9402ba7b3b11af5b3a35))


## v3.12.5 (2026-10-08)

### Bug Fixes

- **handlers**: Preserve effect speed, duration and parameters across SetEffect/GetEffect
  ([`9ccc9d3`](https://github.com/Djelibeybi/lifx-emulator/commit/9ccc9d3dc3567d3863907a12a799700ac5e72f2a))


## v3.12.4 (2026-10-05)

### Bug Fixes

- **devices**: Apply the firmware_version scenario to StateHostFirmware
  ([`1825589`](https://github.com/Djelibeybi/lifx-emulator/commit/182558946fb10c7c429ceff12b57232fcc31ed53))

- **scenarios**: Reject firmware versions that do not fit uint16
  ([`3d77c7c`](https://github.com/Djelibeybi/lifx-emulator/commit/3d77c7c7bc67373d433f890b85dc892f9b02fff1))


## v3.12.3 (2026-10-05)

### Bug Fixes

- **devices**: Reject unknown DeviceState attributes
  ([#241](https://github.com/Djelibeybi/lifx-emulator/pull/241),
  [`74df76b`](https://github.com/Djelibeybi/lifx-emulator/commit/74df76b0ccb6d791ca1e416a30090ae239ff1d8e))

### Documentation

- Use the LIFX d073d5 OUI for all example and test serials
  ([#242](https://github.com/Djelibeybi/lifx-emulator/pull/242),
  [`bde9891`](https://github.com/Djelibeybi/lifx-emulator/commit/bde98913046da32e6506181e53977c31b374d655))


## v3.12.2 (2026-10-05)

### Bug Fixes

- **devices**: Derive mac_address from serial and firmware
  ([`db6ddb4`](https://github.com/Djelibeybi/lifx-emulator/commit/db6ddb424018236c551f9461e7a275d88bfcc823))

### Documentation

- **devices**: Call the device identifier the serial
  ([`8c48fb0`](https://github.com/Djelibeybi/lifx-emulator/commit/8c48fb0e413221eab06bc1058ffc5707e35d1e7b))

- **devices**: Describe mac_address as the network MAC address
  ([`29bacd4`](https://github.com/Djelibeybi/lifx-emulator/commit/29bacd43c69cf74e9e350d97a34d81c8688a707c))

- **devices**: Stop calling the serial a MAC in persistence
  ([`70274df`](https://github.com/Djelibeybi/lifx-emulator/commit/70274dfad7cf8499d6208e3a002c0782055e3520))


## v3.12.1 (2026-10-01)

### Bug Fixes

- **factories**: Deprecate tile_width and tile_height
  ([`5478554`](https://github.com/Djelibeybi/lifx-emulator/commit/54785548b3c310725fa61cec0919fdd47b199459))


## v3.12.0 (2026-10-01)

### Bug Fixes

- **devices**: Never restore a tile count the product cannot have
  ([`cec4cfc`](https://github.com/Djelibeybi/lifx-emulator/commit/cec4cfc0a223db1a89827e0da32d9c3eb09a183a))

- **devices**: Quote a rejected tile count in its error message
  ([`f360dd9`](https://github.com/Djelibeybi/lifx-emulator/commit/f360dd9a8fcd809d2be4bd0b16c68478a26474c8))

- **devices**: Reject a null saved tile count instead of crashing
  ([`0a323f1`](https://github.com/Djelibeybi/lifx-emulator/commit/0a323f198cd98eceac35f06c0dd18d0140ea1558))

- **devices**: Restore non-chain matrix devices at their own size
  ([`e4ec7af`](https://github.com/Djelibeybi/lifx-emulator/commit/e4ec7afd98f927fa4d48fa23e38c7bb6077e31be))

- **devices**: Treat a non-integer tile count as invalid, not a crash
  ([`4475788`](https://github.com/Djelibeybi/lifx-emulator/commit/44757882e7f3b7166d8fe58d0cd2a006a0557dbc))

- **factories**: Apply the zone map only at the product's own dimensions
  ([`7760334`](https://github.com/Djelibeybi/lifx-emulator/commit/7760334142d6c1933ca66cec54d3cd9e83fb9404))

- **factories**: Give non-chain matrix devices exactly one tile
  ([`9426b27`](https://github.com/Djelibeybi/lifx-emulator/commit/9426b27d6c6c6e305b1ea4ad92a4382168c18e1a))

### Features

- **specs**: Model the LIFX Mirror as a 4x13 matrix with its zone map
  ([`df54557`](https://github.com/Djelibeybi/lifx-emulator/commit/df54557297e510e49632279037cd21cac8e9a566))


## v3.11.0 (2026-09-24)

### Bug Fixes

- **deps**: Allow compatible zeroconf installations
  ([`da4f302`](https://github.com/Djelibeybi/lifx-emulator/commit/da4f302c68bebf6ca4b66c3d04e4bd21e301170c))

- **mdns**: Preserve ownership and cancellation boundaries
  ([`f532e98`](https://github.com/Djelibeybi/lifx-emulator/commit/f532e9878c3d01341862e32e4084b007a038c541))

- **mdns**: Retain shutdown failures and enforce network immutability
  ([`d2b940f`](https://github.com/Djelibeybi/lifx-emulator/commit/d2b940f9a146f11a5284a287c68934850c602fb8))

### Documentation

- **mdns**: Accept and document Linux receive-scope limitation
  ([`29f5197`](https://github.com/Djelibeybi/lifx-emulator/commit/29f51975a5b746d86afee360190ce14a89d876a3))

### Features

- **devices**: Add isolated ordered lifecycle listeners
  ([`41396ef`](https://github.com/Djelibeybi/lifx-emulator/commit/41396ef1baf136de9cd54f7c5fc920706000ab0b))

- **mdns**: Add opt-in zeroconf responder and raw discovery tests
  ([`6fe2cbb`](https://github.com/Djelibeybi/lifx-emulator/commit/6fe2cbb2b207c9d7552c95fa356f6110fc28188e))

- **mdns**: Reconcile membership with explicit recovery and owned cleanup
  ([`6dff9c6`](https://github.com/Djelibeybi/lifx-emulator/commit/6dff9c6b5080449054ce9c7708f4e3ebc3c0fd50))

- **mdns**: Resolve validated mixed-family advertisements
  ([`ed2938a`](https://github.com/Djelibeybi/lifx-emulator/commit/ed2938ab8c0cb5b8e649b8aef7c8a357858e91ac))

- **mdns**: Validate immutable device advertisement settings
  ([`0ec41a8`](https://github.com/Djelibeybi/lifx-emulator/commit/0ec41a87ba9bab71dd14dde561f68cf483e1f340))


## v3.10.0 (2026-09-10)

### Features

- Add IPv6 transport and Thread isolation
  ([`86e8499`](https://github.com/Djelibeybi/lifx-emulator/commit/86e84990b93dd22ce11a27165e13a83399e00ea7))


## v3.9.0 (2026-09-09)

### Features

- **protocol**: Add Thread device identity
  ([`6d4e61c`](https://github.com/Djelibeybi/lifx-emulator/commit/6d4e61cfa97bb7110646277f1fe37ee3dac315b3))


## v3.8.0 (2026-08-11)

### Bug Fixes

- **devices**: Gate Button packets and apply ButtonSet payloads
  ([`f28404c`](https://github.com/Djelibeybi/lifx-emulator/commit/f28404c6fc328e1b526ccb84c578712e19bda32e))

- **handlers**: Gate Button.Set/SetConfig responses on res_required
  ([`aba1443`](https://github.com/Djelibeybi/lifx-emulator/commit/aba144365e99060576a420a92553e5e42e9f13db))

- **persistence**: Persist button config across save/restore
  ([`2562173`](https://github.com/Djelibeybi/lifx-emulator/commit/25621739a83cb1ee7e84093254b4bbd37597d318))

- **products**: Gate extended multizone and curate new product specs
  ([`87126a7`](https://github.com/Djelibeybi/lifx-emulator/commit/87126a7be990023046fc68bc20a4fe47e89e2ce6))

- **protocol**: Pack enum fields at their declared wire width
  ([`52fdd4f`](https://github.com/Djelibeybi/lifx-emulator/commit/52fdd4ff619ce8d570d9145f9667ad14a93645d2))

- **protocol**: Tolerate undeclared enum values when unpacking
  ([`75d3b6b`](https://github.com/Djelibeybi/lifx-emulator/commit/75d3b6bc9519cc92251e9ddff01e7c0d311ba999))

- **specs**: Default Ceiling 265/266 firmware to 4.10 for Sky
  ([`591ffb1`](https://github.com/Djelibeybi/lifx-emulator/commit/591ffb1aed5eeb1556a202e9ad905ac64732ee6a))

- **specs**: Repair specs.yml YAML + correct Mirror/Path/Spot matrix dims
  ([`b051adb`](https://github.com/Djelibeybi/lifx-emulator/commit/b051adbc962f69d2214ee2f0740df419280c1f48))

### Features

- **devices**: Add ambient-light, button and uplight state + builder seeding
  ([`d36967c`](https://github.com/Djelibeybi/lifx-emulator/commit/d36967c9fba6e01127f434fe4ea0eb25a12dffe3))

- **handlers**: Ambient-light sensor handler (always answers, lux 0 when sensorless)
  ([`66a7d41`](https://github.com/Djelibeybi/lifx-emulator/commit/66a7d41e3b3f3afbcd3f2dc0923d675539889a61))

- **handlers**: Button get/set + config handlers gated on has_buttons
  ([`813a81b`](https://github.com/Djelibeybi/lifx-emulator/commit/813a81b15caf6ff77e2c5e49362c980e070c8dbc))

- **products**: Regenerate registry from upstream
  ([`717c9b2`](https://github.com/Djelibeybi/lifx-emulator/commit/717c9b238c484230911fd15155d038c9b77bc5b9))

- **protocol**: Regenerate + enable Button/Sensor packets (Relay still filtered)
  ([`ad6c3cd`](https://github.com/Djelibeybi/lifx-emulator/commit/ad6c3cd82149d3335add431a2a6628e6572c7bc2))

- **specs**: Add uplight_zone_count for Ceiling + Mirror
  ([`b5ed8d9`](https://github.com/Djelibeybi/lifx-emulator/commit/b5ed8d9b5742511965fab0b6a2a08fa4ba8277bf))

- **tile**: Allow Sky effect on new Ceiling pids 265/266
  ([`b3d95c3`](https://github.com/Djelibeybi/lifx-emulator/commit/b3d95c38c512fd7954608912c0957cc0b1220237))


## v3.7.1 (2026-08-11)

### Bug Fixes

- **security**: Resolve code scanning alerts
  ([`4096a23`](https://github.com/Djelibeybi/lifx-emulator/commit/4096a23d42d74e34e5bc11b07575cb9517c5920e))


## v3.7.0 (2026-06-13)

### Bug Fixes

- Tolerate unknown enum values when decoding packets
  ([`2516180`](https://github.com/Djelibeybi/lifx-emulator/commit/25161802ac99ee0c0fa28619c7f637acc442dd3f))

### Features

- Emit multi-service StateService discovery replies
  ([`91e58a9`](https://github.com/Djelibeybi/lifx-emulator/commit/91e58a9e0fab3f6b4cbb9746bc56d7484d9eb3db))


## v3.6.3 (2026-03-18)

### Bug Fixes

- **dashboard**: Broadcast metadata changes via WebSocket for live updates
  ([`6b933ae`](https://github.com/Djelibeybi/lifx-emulator/commit/6b933aed9fff0ba3231b8e9913160cdac5ae62cf))


## v3.6.2 (2026-02-06)

### Bug Fixes

- **server**: Check drop_packets before sending early ack
  ([`6e3f494`](https://github.com/Djelibeybi/lifx-emulator/commit/6e3f4946cb8ddb8941bcf9fe5a94a7541c72cb8e))


## v3.6.1 (2026-02-06)

### Bug Fixes

- **server**: Skip early ack for packets that will get StateUnhandled
  ([`33ec469`](https://github.com/Djelibeybi/lifx-emulator/commit/33ec469bdf07de4dab6c108c7e10f1889a7f7c9f))


## v3.6.0 (2026-02-04)

### Bug Fixes

- Address CodeRabbit review feedback
  ([`0bc07f5`](https://github.com/Djelibeybi/lifx-emulator/commit/0bc07f5502d219a17159bdf1ecc0d049c85c2d94))

- **tile**: Correct user_x coordinate calculation for tile positioning
  ([`0b7ac27`](https://github.com/Djelibeybi/lifx-emulator/commit/0b7ac27fac318d9850ff53fe65f5675ea20ece9c))

### Features

- **dashboard**: Add live device visualizer with real-time state updates
  ([`51fbcc0`](https://github.com/Djelibeybi/lifx-emulator/commit/51fbcc0e17bafa51554594c146b884e35f96cfde))


## v3.5.0 (2026-02-03)

### Bug Fixes

- Address CodeRabbit PR review feedback
  ([`e302407`](https://github.com/Djelibeybi/lifx-emulator/commit/e302407e19f73de9a49361372b5c776b761d61e1))

### Features

- **api**: Complete WebSocket real-time event infrastructure
  ([`81cfa6f`](https://github.com/Djelibeybi/lifx-emulator/commit/81cfa6f11dfb7d216b40d6672ba73883841be11a))

- **dashboard**: Add scenario panel, pagination, and tabbed interface (Phase 4)
  ([`a50951d`](https://github.com/Djelibeybi/lifx-emulator/commit/a50951d805592787ea70a86441e44c781e307c1c))


## v3.4.0 (2026-02-03)

### Features

- **core**: Add has_chain capability flag to DeviceState
  ([`66c639c`](https://github.com/Djelibeybi/lifx-emulator/commit/66c639c3b76cfc14892119e26f854927bb0155bf))


## v3.3.0 (2026-02-03)

### Bug Fixes

- **device**: Apply error scenarios to unhandled-packet responses
  ([`7571ab7`](https://github.com/Djelibeybi/lifx-emulator/commit/7571ab7a9d9833c1b79e0941d0d348c82ebcf34c))

### Features

- **server**: Send acks immediately before device processing
  ([`3d4ec66`](https://github.com/Djelibeybi/lifx-emulator/commit/3d4ec66388099d2b672483cf85d47f100fe67549))


## v3.2.0 (2026-02-02)

### Bug Fixes

- **tests**: Replace flaky probabilistic drop rate tests with deterministic mocks
  ([`5070d6e`](https://github.com/Djelibeybi/lifx-emulator/commit/5070d6e88495dfeffaffb8f54f6eb5e6098d0f43))

### Features

- **core**: Wire partial_responses scenario through packet handlers
  ([`a799dba`](https://github.com/Djelibeybi/lifx-emulator/commit/a799dba3f2d04501dd5b0694359e3e71e2ed5bbb))


## v3.1.1 (2026-02-01)

### Bug Fixes

- **tests**: Relax timing threshold in test_no_delay_by_default
  ([`dd1b416`](https://github.com/Djelibeybi/lifx-emulator/commit/dd1b4162e7b6111a13818aad0450f15367c7c9ac))


## v3.1.0 (2026-01-11)

### Features

- Add Python 3.10 support
  ([`c19eee5`](https://github.com/Djelibeybi/lifx-emulator/commit/c19eee5181fc3e0e3b4ef9fc3e6d47308dce7a0f))


## v3.0.3 (2025-11-27)

### Bug Fixes

- **core**: Update device port to match server port when adding devices
  ([`db68eef`](https://github.com/Djelibeybi/lifx-emulator/commit/db68eefa764d8c98054ada19eabd6e06440f886b))


## v3.0.2 (2025-11-27)

### Bug Fixes

- **core**: Add missing pydantic dependency to lifx-emulator-core
  ([`7cd2309`](https://github.com/Djelibeybi/lifx-emulator/commit/7cd230948285706c3d31ed5478e2e271ed134033))


## v3.0.1 (2025-11-26)

### Bug Fixes

- Adjust uv build for new monorepo layout
  ([`a0d5b7c`](https://github.com/Djelibeybi/lifx-emulator/commit/a0d5b7c1c1ab5659acc8554931f6c441654add05))


## v3.0.0 (2025-11-26)

### Refactoring

- Split into monorepo with separate library and CLI packages
  ([`402fe6e`](https://github.com/Djelibeybi/lifx-emulator/commit/402fe6e6c42e4fb730d076cd4dd0bfe7743b2c57))

### Breaking Changes

- The project is now split into two packages:


## v2.4.0 (2025-11-26)

- Initial Release
