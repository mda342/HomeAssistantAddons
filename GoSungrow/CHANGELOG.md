## [3.0.21] - 2026-11-30
### Fork build (mda342)

- Fix repeated `homeassistant.components.mqtt.select` errors for
  `select.gosungrow_options_options_gosungrow_option_service_state`. GoSungrow
  lowercased the incoming selection before re-publishing it, so a Home Assistant
  selection of `Restart` was echoed as `restart`, which is not one of the
  discovered options (`Run`, `Restart`, `Stop`). Values are now trimmed and
  canonicalised to those exact options; unknown values are ignored. This does
  not add restart/stop behaviour — it only stops the invalid MQTT state.
- Updated per-arch binary sha256 for the v3.0.21 binaries.

## [3.0.20] - 2026-11-30
### Fork build (mda342)

- Restore Home Assistant metadata for the cloud irradiation points after the
  v3.0.19 metadata fallback left `p83012`/`p83013` units and descriptions blank.
  `p83012` is again published as `W/m²` with the `irradiance` device class;
  `p83013` as `Wh/m²` with the sunny icon and no invalid irradiance device
  class. Descriptive entity names are restored as well.
- Updated per-arch binary sha256 for the v3.0.20 binaries.

### Acknowledgements

Thanks to [@roth-andreas](https://github.com/roth-andreas) (Andreas Roth) for the iSolarCloud encrypted-login and realtime MQTT data-path work in [gosungrow-home-assistant](https://github.com/roth-andreas/gosungrow-home-assistant). The v3.0.19 transport fix adapted the AES/ECB/PKCS7 and RSA key handling, `api_key_param` timestamp/nonce behaviour, and realtime/token-recovery approach from commits [`c2f6dd43`](https://github.com/roth-andreas/gosungrow-home-assistant/commit/c2f6dd436e013fab418593835a858d6825358694) and [`8d19415c`](https://github.com/roth-andreas/gosungrow-home-assistant/commit/8d19415cdc965d0bc7fa53968f629e76d436c9bd).

## [3.0.19] - 2026-11-30
### Fork build (mda342)

- Restore encrypted iSolarCloud request/response transport after the legacy
  plaintext API began returning 403. Requests use the web appkey and
  `api_key_param` timestamp/nonce; responses are decrypted with the same
  per-request AES key. No new Go module dependencies were introduced.
- Stop calling the de-permissioned `powerDevicePointList` endpoint during
  `AllCritical`; metadata discovery now uses `getDeviceList` instead of
  `getPsTreeMenu`.
- Route `queryDeviceRealTimeDataByPsKeys` through `queryDeviceList` with the
  ps_id derived from the requested ps_key.
- Migration: the legacy appkey saved by older add-on options is normalized to
  the web appkey at runtime, so existing configurations do not need editing.
- Updated per-arch binary sha256 for the v3.0.19 binaries.

## [3.0.18] - 2026-10-10
### Fork build (mda342)

- Fix "A device can not be its own via device" for direct sub-device points. Meter1
  `p8076`/`p8077`/`p8078` and the energy totals carried the same first `connections` pair as
  the root psId device in their MQTT discovery payloads. Home Assistant's device registry
  resolves an entity by its connections when identifiers have no entry, so the payload matched
  the root device — and its `via_device` resolved to that same root, so HA rejected the config
  and dropped 3–5 GoSungrow sensor entities on every sync.
- `SetDeviceConfig`: when `swname != parentId`, only the child's unique connection pair
  `{parentId, id}` is now declared; the parent's own pair `{swname, parentId}` is no longer
  re-declared on the child. Root, group, endpoint, virtual and system device paths are
  unchanged.
- Updated per-arch binary sha256 for the v3.0.18 binaries (commit `8b97dd69`).

## [3.0.17] - 2026-10-01
### Fork build (mda342)

- Fix `--debug` was a no-op. It was parsed into `ca.Debug` but never applied to
  any logger: both loggers are constructed during `init()` before flags are
  parsed, and `cmdLog.Log` keeps its level in a private field with no
  package-level state. `debug: true` in the add-on config therefore did nothing.
  Debug output previously seen in the log came from the `mqtt_loglevel` select,
  which writes to the logger directly via `funcMqttLogLevel`.
- Add `--log-level` flag, backed by `GOSUNGROW_LOG_LEVEL`. The add-on schema has
  always declared `log_level`, but the binary had no way to read it, so the
  option did nothing. An explicit `--log-level` wins over `--debug`.
- `log_level` schema narrowed to `list(debug|info|warning|error)`. `trace`,
  `notice` and `fatal` were offered in the UI but are not implemented by
  `cmdLog`, which silently fell back to `info`.
- `NewDevice` reported an unregistered parent device via `cmdLog.LogPrintDate`
  and returned no error, so every caller treated it as "skip". An entity whose
  parent was missing published nothing at all, with no trace in the log. It now
  logs once at INFO naming the skipped entity.
- Hardening: `CreateOption`/`SetOption` now nil-check `EntityConfig(id)`
  (unreachable in the normal flow).
- Hardening: a root device (`deviceKey == ParentName`) no longer inherits the
  parent's `via_device`, which pointed a device at itself.

### Not fixed here

- The 5 `select` option entities (`select.gosungrow_options_options_*`) were
  `unavailable` from before the 2026-10-01 host restart. This was **not** caused
  by the via_device change in 3.0.16. The add-on publishes correct, retained
  discovery payloads for `/config`, `/state` and `/cmd` on well-formed topics;
  the entities were stale restored registry entries that Home Assistant did not
  recreate. A host restart cleared it with no code change.

### Note

- `GoSungrow version` still reports `v3.0.7`; that string is hardcoded in the
  repository and is not derived from the tag. Pre-existing, left alone.

## [3.0.16] - 2026-10-01
### Fork build (mda342)

- Fix via_device circular reference in MQTT discovery payload.
  ViaDevice was set to swname (software name) for all devices, causing
  a circular reference when swname == parentId (root device). This
  resulted in "A device can not be its own via device" errors when
  Home Assistant tried to register MQTT select entities.
- Fix: Only set ViaDevice when there is an actual parent device
  (swname != parentId). Root devices now have an empty ViaDevice.
- Rebuilt binaries verified by sha256 in `getRelease.sh`.

## [3.0.15] - 2026-08-05
### Fork build (mda342)

- Complete the rebrand of the sensor device discovery: parent devices created by
  `SetDeviceConfig` now advertise `sw_version` as
  `GoSungrow https://github.com/mda342/GoSungrow` and the default vendor is
  `mda342`. The 3.0.14 image only rebranded the "Service" device; the sensor
  devices still showed the MickMake URL/vendor. Rebuilt binaries verified by
  sha256 in `getRelease.sh` (amd64
  `c60116258f0955708e8f32d7c74ef7ba6b36c73a57a9dcaa70e39136b52914ea`).


## [3.0.14] - 2026-08-05
### Fork build (mda342)

- `getRelease.sh` now verifies the downloaded binary's sha256 against the
  expected per-architecture value before installing it. This also busts the
  Docker build cache for the `COPY src/` layer, which the 3.0.13 build reused
  (that layer is unchanged between releases, so the old pre-rebrand binary was
  baked in and the rebranded `sw_version`/`manufacturer` never reached the
  image). The download step now re-runs and must pass both the sha256 check and
  the execution check.


## [3.0.13] - 2026-08-05
### Fork build (mda342)

- Rebrand the fork: user-visible MQTT discovery strings now identify as mda342
  (`sw_version` and `manufacturer`), the add-on repository metadata, maintainer
  emails, and donation links point to mda342 instead of MickMake. Go module
  paths and historical links are unchanged. Requires the rebuilt release
  binaries.

- The `sw_version` shown in the HA device registry is now
  `GoSungrow https://github.com/mda342/GoSungrow` and `manufacturer` is
  `mda342`. Rebuilt release assets are statically-linked
  (`CGO_ENABLED=0`); amd64 tarball sha256
  `20918c070f03ec9cfc652993419a096718de26015e2939ef818f6ca2356b48c2`.


## [3.0.12] - 2026-08-05
### Fork build (mda342)

- `getRelease.sh` now runs the downloaded binary (`GoSungrow help`) at build
  time and aborts the build if it cannot execute. The 3.0.11 image carried the
  cached glibc binary because `config.yaml` (repo root) is not part of the
  `COPY src/` layer, so the download step never re-ran; the execution check
  guarantees a future build ships a working binary or fails loudly.


## [3.0.11] - 2026-08-05
### Fork build (mda342)

- Rebuild the fork release binaries as statically-linked (`CGO_ENABLED=0`).
  The previous build linked against glibc, which cannot exec on the Alpine base
  image (add-on failed at startup: `/usr/local/bin/GoSungrow: No such file or
  directory`). The amd64 binary now has sha256 `4e563b1282c212540f022b144bff
  2829d8e00dcc97993609159bf9ca9d552e34`.


## [3.0.10] - 2026-08-05
### Fork build (mda342)

- Log the downloaded binary's sha256 at build time so the running image can be
  verified against the fork release.


## [3.0.9] - 2026-08-05
### Fork build (mda342)

- Drop `last_reset_value_template` from non-energy total sensors (it errored on
  every state payload, which never carries a `last_reset` key).


## [3.0.8] - 2026-08-05
### Fork build (mda342)

- Add-on now fetches the GoSungrow binary release from the mda342 fork, which
  carries Home Assistant 2026.7 compatibility fixes:
  kWp/Wh/m² device classes, energy `total_increasing` state class without
  `last_reset`, no state_class on string sensors, entity categories, unit
  normalization.


## [3.0.7] - 2023-09-04
### Features

- Alpha support for Modbus, (direct connect to your Sungrow inverter).


### Fixes

- Fixup ResultData.result_data.org_id error.


## [3.0.6] - 2023-05-10
### Features

- Added extra sub-commands:
```
show ps save
show device save
show template save
show point save
show point ps-save
show point device-save
show point template-save
```

### Fixes

- HA binary_sensor not being set correctly.


## [3.0.5] - Not released


## [3.0.4] - 2023-01-05
### Features

### Fixes

- Fixes to the Energy Dashboard of HA.


## [3.0.3] - 2022-12-23
### Features

- Merry Christmas!
- Now supports the Energy Dashboard of HA!

### Fixes

- Fix double virtual.virtual entries.
- Fixup float value determination logic.
- CacheTimeout matches fetch schedule.
- Fixed unit type guessing - "Template error: float got invalid input"
- Fix battery class - correct point used for HA.
- Added more DeviceClass types for HA - will affect long term stats as units will change on some points.


## [3.0.2] - 2022-12-21
### Features

- Control of GoSungrow via MQTT; gosungrow_option_fetchschedule, gosungrow_option_loglevel, gosungrow_option_sleepdelay & gosungrow_option_servicestate
- Updated MQTT message types.

### Fixes

- Incorrect units on points p13119 & p13149.


## [3.0.1] - 2022-12-15
### Changed

- HA install fixups.


## [3.0.0] - 2022-12-14
### Changed

- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/10))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/9))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/8))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/7))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/6))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/5))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/4))
- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/3))


## [2.2.0] - 2022-03-21
### Changed

- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/2))


## [2.1.3] - 2022-03-14
### Changed

- GoSunGrow for HA ([fixes #1](https://github.com/MickMake/GoSunGrow/issues/1))

