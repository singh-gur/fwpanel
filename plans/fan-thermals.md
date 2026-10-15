# Implementation Plan: Fan Control, Thermals, and Power Profiles

## Overview

Add a thermals readout, a power-profile switcher, manual fan control with a
service-side safety supervisor, and persistent fan curves to fwpanel on the
Framework Laptop 13 AMD Ryzen AI 300 (Fedora 44).

Reads come from the kernel `cros_ec` hwmon driver, with framework_lib
EC memory-map reads as the fallback. Fan writes go only through framework_lib.
Power profiles are proxied by the service to power-profiles-daemon (or tuned-ppd).

This plan deliberately brings into scope two items that
`plans/initial-development.md` lists as "Out of Scope": fan controls and
boot-time reapplication (Phase 4 only).
It supersedes the sensor/thermal half of `plans/sensors-privacy-fp-led.md`;
that plan keeps its privacy-switch and fingerprint-LED work.

This is an approved implementation plan. It does not authorize system
installation or live hardware writes. Those still need separate owner approval
at the verification steps that call for them.

## Planning Profile

- Executor: **Workhorse**
- Detail: **Standard**
- Feedback: **Standard**
- Mode: **Phased** (4 phases)
- Plan destination: `plans/fan-thermals.md`
- Version control: checkpoint commits plus a tag per phase on the shared branch (`main`)

## Global Context

### Observed repository facts

- **Adding a D-Bus method touches these files:**
  - `crates/fwpanel-protocol/src/lib.rs`: DTO, validation, `feature::` const, tests.
  - `crates/fwpanel-service/src/hardware.rs`: hardware op and `implemented_features()`.
  - `crates/fwpanel-service/src/main.rs`: `#[zbus::interface]` method.
  - `src-tauri/src/service.rs`: proxy trait method and typed wrapper.
  - `src-tauri/src/lib.rs`: `#[tauri::command]` and the `generate_handler!` list.
  - `src/lib/types.ts`: TS mirror.
  - `src/routes/+page.svelte`: polling and layout.
  - A Svelte component.
  - `packaging/check-service.sh`: method-count text.
- **Packaging needs for new methods:**
  - A new method needs no D-Bus or Flatpak change. `packaging/dbus/io.github.singh_gur.Fwpanel1.conf` allows the whole interface, and the Flatpak only talks to `io.github.singh_gur.Fwpanel1`.
  - A new polkit action needs `packaging/polkit/io.github.singh_gur.fwpanel.policy`.
  - `src-tauri/capabilities/default.json` holds only `core:default` and needs no change.
- **Read-method shape** (`main.rs`, `get_power`/`get_ports`): `require_read_access(&header)` → `self.hardware.x().await` → `ok_json` / `error_json(e.code, &e.message)`. Application failures always travel in the JSON envelope, never as D-Bus errors.
- **Write-method shape** (`main.rs`, `set_charge_limit`), in order:
  1. Read access.
  2. Trust-boundary validation.
  3. `write_pending` `AtomicBool` claimed with a Drop guard (`WritePendingGuard`).
  4. Sender check.
  5. `polkit.check_write_bounded(&sender)`.
  6. `Fwpanel1::gate_after_auth(auth, caller_present, read_access)`.
  7. One hardware change.
- **Polkit** (`crates/fwpanel-service/src/auth.rs`):
  - Private `check(sender, action, flags)`.
  - `check_read` (flags 0).
  - `check_write_bounded(sender)`, which is **hardcoded to `ACTION_SET_CHARGE_LIMIT`** and bounded at 120 s.
  - Every failure fails closed.
- **Hardware gate** (`hardware.rs`, `Hardware::run`):
  - A single non-queuing gate: competing callers get `ErrorCode::Busy`.
  - 5 s deadline.
  - A timeout or panic calls `std::process::abort()` and systemd restarts the service.
  - `HardwareAccess::detect()` returns `Ready(CrosEc, Hardware)` only for `Platform::Framework13AmdAi300` with the `CrosEcDriverType::CrosEc` driver.
- **Testable ordered-op seam:** `ChargeLimitOps { read, write, verify }` with closure tests that log call order.
- **Client** (`src-tauri/src/service.rs`):
  - `call(method, invoke)` uses `METHOD_TIMEOUT` (10 s).
  - `set_charge_limit` builds its own connection with `WRITE_TIMEOUT` (150 s).
  - Errors are prefixed with `service-*` tags that `+page.svelte` `classify()` consumes.
- **Frontend** (`src/routes/+page.svelte`):
  - A sequential `refreshOnce()` every 5 s, paused while hidden.
  - `readCard<T>(card, command)` stores `{ data, error, lastSuccessAt }`.
  - A local `CardSnapshot` interface with a union type, also re-declared in `PortsCard.svelte` and `InputDeckCard.svelte`.
  - Cards use the `Card`, `Badge`, `Icon` and `Skeleton` components.
  - Icons are an `IconName` union in `src/lib/ui.ts` plus `{#if name === ...}` branches in `src/lib/components/Icon.svelte` (24×24 stroke glyphs).
  - No inline `style` attributes are allowed (production CSP); geometry is drawn with SVG attributes.
- **Packaging:**
  - The service is D-Bus activated and "never enabled at boot". This is stated in the comments of `packaging/rpm/fwpanel-service.spec` `%post`, `packaging/install.sh` (`install_service_files`, `install_service`), and `packaging/systemd/fwpanel-service.service` (`[Install] WantedBy=multi-user.target` exists but is never enabled).
  - `SERVICE_FILES` (five entries) must stay in sync across `packaging/install.sh`, `packaging/stage-service.sh` and the spec `%install`/`%files`.
  - The unit has `ProtectSystem=strict`, `ProtectHome=yes` and `PrivateTmp=yes`, and no `StateDirectory`.
- **Spec metadata:** `Version: 0.1.0`, `Release: 2`. `%changelog` has two entries.

### Observed integration facts (target machine, kernel 7.2.10, during planning)

- `cros_ec` hwmon (`/sys/class/hwmon/hwmonN/name` = `cros_ec`) attributes:

  | Attribute | Values / range |
  |---|---|
  | `temp1..4_label` | `local_f75303@4d`, `cpu_f75303@4d`, `ddr_f75303@4d`, `cpu@4c` |
  | `temp*_input` | millidegrees C |
  | `temp*_max` (EC WARN) | 79850, 85850, 69850, 107850 |
  | `temp*_crit` (EC HIGH) | 89850, 97850, 79850, 114850 |
  | `temp*_emergency` (EC HALT) | — |
  | `temp*_fault`, `fan1_fault` | 0 = OK |
  | `fan1_input`, `fan1_target` | RPM |

  There is **no `pwm1`**: the kernel cannot control this fan.
- **Other hwmon devices:**
  - `k10temp` `temp1_label=Tctl`.
  - `amdgpu` `temp1_label=edge`.
  - `nvme`: `temp1_label=Composite`, `temp1_max=83850`, `temp1_crit=84850`. Its `temp2_max`/`temp3_max` read 65261850, which is a garbage threshold.
  - `spd5118` and `acpitz` exist but are out of scope.
- **power-profiles-daemon (tuned-ppd):** `org.freedesktop.UPower.PowerProfiles` at `/org/freedesktop/UPower/PowerProfiles`.
  - Properties: `ActiveProfile` (s, rw), `Profiles` (aa{sv} with keys `Profile`, `Driver`), `PerformanceDegraded` (s).
  - Profiles: `power-saver`, `balanced`, `performance`.
- **framework_lib 0.6.5:**
  - `CrosEc::fan_set_duty(Option<u32>, u32)` (rejects > 100).
  - `CrosEc::fan_set_rpm(Option<u32>, u32)`.
  - `CrosEc::autofanctrl(Option<u8>)`.
  - `CrosEcDriver::read_memory(offset, len) -> Option<Vec<u8>>`; the trait is public at `framework_lib::chromium_ec::CrosEcDriver`.
  - `power::print_thermal` prints only; `TempSensor` is private.
  - Memory map: temperatures at `0x00` (1 byte per sensor; °C = raw − 73; sentinels `0xFF` not present, `0xFE` error, `0xFD` not powered, `0xFC` not calibrated). Fans at `0x10` (4 × u16 little-endian; `0xFFFF` not present, `0xFFFE` stalled).

### External facts (researched; cite in code comments where relevant)

- **`cros_ec_hwmon` by kernel version:** temp/fan inputs since 6.11; `fan1_target` and `temp*_max/crit/emergency` since 7.0. Writable `pwm*` (6.18+) needs EC commands that the Framework lilac EC does not implement, so **the host cannot read the fan mode or duty**. Ubuntu 24.04's GA kernel (6.8) has no `cros_ec_hwmon`.
- **Framework EC (lilac) fan modes:** setting a duty disables thermal fan control until `AUTO_FAN_CTRL`. Manual duty persists through s0ix; chipset resume/reset re-enables auto (medium confidence; source reading only). The EC still throttles at WARN/HIGH and shuts down at HALT in manual mode, but never spins the fan up itself.
- **Known EC bug:** temperatures can freeze or read 0 until a suspend/resume (FrameworkComputer/EmbeddedController#69).
- **Prior art:** fw-fanctrl reads the max of the EC sensors each second, smooths with a moving average, writes duty every ~5 s, and relies on `ExecStopPost=… --autofanctrl` as its fail-safe.

## Architecture Decisions

1. **Data sources:**
   - The service reads kernel hwmon sysfs read-only for all temperatures and fan RPM.
   - It falls back to framework_lib EC memory-map reads for the EC sensors and fan only when no `cros_ec` hwmon device exists.
   - All fan writes go through framework_lib: `fan_set_duty(None, pct)` and `autofanctrl(None)` (v0 = all fans; FL13 has one fan).
   - The GUI still never touches sysfs or the EC.
   - `fan_set_rpm` is not exposed.
2. **Sensor scope:**
   - EC: all `cros_ec` temps.
   - CPU: `k10temp` `Tctl`.
   - GPU: `amdgpu` `edge`.
   - Storage: `nvme` `Composite`.
   - Matching is by hwmon `name` (and `tempN_label` within the device), with a fresh scan on every call because hwmon numbering is unstable.
3. **All hwmon and memory-map reads run inside `Hardware::run`** (same gate, same 5 s abort policy) to keep "one hardware operation at a time" and its containment.
4. **Validation (in `fwpanel-protocol`):**
   - Temperatures must be within −40 000…150 000 m°C; otherwise the sensor becomes `unavailable`.
   - Thresholds outside 1…150 000 m°C become `None`.
   - An EC sensor reading ≤ 0 m°C is `unavailable` with a frozen-sensor hint (EC #69).
   - RPM must be ≤ 20 000.
   - Bad values are never clamped.
5. **The fan mode is owned by the service** (it cannot be read back). `FanControlState` is the service's record of what *it* last applied, and the UI labels it as such.
6. **Automatic fan writes:** exceptions to the "no automatic mutation" rule, each one documented in AGENTS.md.
   - **On service start:** `autofanctrl` (the state becomes `auto`/`startup`).
   - **On service stop:** `ExecStopPost=/usr/libexec/fwpanel-service --restore-auto-fan`.
   - **Thermal guard:** while not in auto, any EC sensor at or above its warn threshold triggers `autofanctrl` (`auto`/`thermal_guard`). Thresholds come from hwmon `temp*_max`; otherwise from the fallback table `[79_850, 85_850, 69_850, 107_850]` m°C indexed by EC sensor.
   - **Sensor failure:** while not in auto, if every EC sensor is unavailable for 3 consecutive supervisor checks, the service calls `autofanctrl` (`auto`/`sensor_failure`).
   - **Resume re-apply:** after logind `PrepareForSleep(false)`, re-apply the manual duty (or force the next curve write). A write that fails (not `busy`) is not retried and becomes `auto`/`resume_failed`.
   - **Phase 4 curve loop:** periodic duty writes while a curve is active.
7. **Polkit actions:** the existing charge-limit Apply path is unchanged.

   | Action | Defaults | Used by |
   |---|---|---|
   | `io.github.singh_gur.fwpanel.set-fan-control` | `auth_admin` (no `_keep`) | `SetFanDuty`, `ApplyFanCurve` |
   | `io.github.singh_gur.fwpanel.restore-fan-auto` | `allow_active=yes` | `RestoreFanAuto` (safe direction, never blocked) |
   | `io.github.singh_gur.fwpanel.set-power-profile` | `allow_active=yes` (matches PPD/tuned-ppd defaults) | `SetPowerProfile` |

   All three use `allow_any=no` and `allow_inactive=no`.
8. **Power profiles are proxied by the service** to `org.freedesktop.UPower.PowerProfiles`. The service runs as root, so PPD's own polkit check would always pass for it; **the fwpanel action above is the real authorization**. The PPD calls do not use the hardware gate. They use their own `profile_pending` `AtomicBool` and a 5 s `tokio::time::timeout`. Verification is by reading `ActiveProfile` back.
9. **Protocol compatibility:**
   - `PROTOCOL_MAJOR` stays `1`; every change is additive (new methods and new fields).
   - `FanMode` defines its `curve` variant in Phase 3, although only Phase 4 produces it, so a Phase-3 GUI never sees an unknown variant.
   - `ThermalSnapshot.fan_control` is `Option` with `#[serde(default)]`.
   - The GUI calls a new method only when `ServiceInfo.features` advertises it, and otherwise shows "Update fwpanel-service".
10. **Persistence (Phase 4 only):**
    - Fan curves and the active curve id persist in `/var/lib/fwpanel/fan.json` (`StateDirectory=fwpanel`).
    - Manual duty is never persisted.
    - The service becomes enabled at boot via a systemd preset so a saved curve applies before login.

## Assumptions

- **Target:** FL13 AMD AI 300 on Fedora 44. Debian/Ubuntu (via `install.sh`) uses the memory-map fallback on kernels older than 6.11. No other platform is claimed.
- **EC resume behaviour:** the EC resets to auto on resume (medium confidence). Phase 3 verifies this live; if it is wrong, the re-apply is a harmless duplicate write.
- **Threshold tables:** the fallback warn table and the Phase 4 preset curves are firmware-specific constants observed or chosen during planning. They may be tuned during live verification without re-planning.
- **Shared types:** if `CardSnapshot<T>` already exists in `src/lib/types.ts` (because `plans/sensors-privacy-fp-led.md` ran first), reuse it instead of re-extracting it.

## Phase Strategy

Each phase ships one independently usable feature:

1. Read-only thermals: no new authorization, no writes.
2. Power profiles: a non-EC write with no prompt.
3. Manual fan writes plus the safety supervisor: the first EC writes after charge limit.
4. Curves, persistence, and boot enablement: the largest change to how the service is installed and runs.

Each later phase depends on the earlier ones (UI types and cards from Phase 1; the supervisor from Phase 3).

### Version-control checkpoints

- Work directly on the shared branch `main`, using conventional commits.
- **Start a phase:** begin from a clean tree; Phase N>1 also needs tag `fan-thermals-p(N-1)` to exist.
- **Complete a phase:** after the owner confirms, update this file (status, checkboxes) and AGENTS.md, commit them, then tag `fan-thermals-pN`.
- **Abandon a phase:** reset to the previous tag. Never tag partial work.

---

## Phase 1: Thermal Readout (`GetThermals`)

- **Objective:** Serve `GetThermals` from kernel hwmon (with the memory-map fallback) and render a thermals card.
- **Status:** Not Started
- **Complexity:** Medium
- **Estimated Time:** 90 minutes
- **Prerequisites:** None

### Context for this Phase

The service gains a pure, testable sysfs scanner that takes a root path, so unit tests can use a fake hwmon tree under `std::env::temp_dir()` with no new dependencies. The fallback decoder replaces the `ec_memmap` design from `plans/sensors-privacy-fp-led.md`. Verification must compare the readings with an independent source.

### Files

| Path | Action | Purpose |
| --- | --- | --- |
| `crates/fwpanel-protocol/src/lib.rs` | modify | Thermal DTOs, validation, `feature::THERMALS`, tests |
| `crates/fwpanel-service/src/thermal.rs` | create | hwmon scanner, label map, memory-map fallback decoder, tests |
| `crates/fwpanel-service/src/hardware.rs` | modify | `HardwareAccess::thermals()`, feature registration |
| `crates/fwpanel-service/src/main.rs` | modify | `mod thermal;`, `GetThermals` method |
| `src-tauri/src/service.rs`, `src-tauri/src/lib.rs` | modify | Proxy, wrapper, `get_thermals` command |
| `src/lib/types.ts` | modify | DTO mirrors, generic `CardSnapshot<T>` |
| `src/lib/ui.ts`, `src/lib/components/Icon.svelte` | modify | `thermometer`, `fan` icons |
| `src/lib/format.ts` | modify | `celsius(milli)` formatter |
| `src/lib/components/ThermalsCard.svelte` | create | Thermals card |
| `src/lib/components/PortsCard.svelte`, `InputDeckCard.svelte` | modify | Use generic `CardSnapshot<T>` |
| `src/routes/+page.svelte` | modify | Card state, feature-gated poll, layout |
| `packaging/check-service.sh` | modify | "six application methods", `GetThermals` smoke call |
| `packaging/rpm/fwpanel-service.spec` | modify | `Release` +1, changelog |
| `plans/sensors-privacy-fp-led.md` | modify | Mark the sensor scope superseded |
| `AGENTS.md` | modify | hwmon read rule, method list, plan pointer |

### Implementation Tasks

- [ ] **`crates/fwpanel-protocol/src/lib.rs` — thermal DTOs.** Add `feature::THERMALS = "thermals"`. Add these types, all `#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]`:
  - `SensorSource` (`snake_case`): `Ec`, `Cpu`, `Gpu`, `Storage`.
  - `EcSensorPath` (`snake_case`): `Hwmon`, `EcMemoryMap`.
  - `TempReading` (`#[serde(tag = "status", rename_all = "snake_case")]`): `Ok { millicelsius: i32 }`, `Unavailable { message: String }`.
  - `TempSensor { id: String, label: String, source: SensorSource, reading: TempReading, warn_millicelsius: Option<i32>, crit_millicelsius: Option<i32> }`.
  - `FanReading` (tagged `status`): `Ok { rpm: u32, target_rpm: Option<u32> }`, `Stalled`, `Unavailable { message: String }`.
  - `Fan { index: u8, reading: FanReading }`.
  - `ThermalSnapshot { timestamp_ms: u64, ec_path: EcSensorPath, sensors: Vec<TempSensor>, fans: Vec<Fan> }`.
  - Add `pub fn validate_millicelsius(v: i32) -> Result<i32, ValidationError>` (−40 000…150 000 inclusive, else `InvalidData`), `pub fn sanitize_threshold(v: i32) -> Option<i32>` (1…150 000 → `Some`), and `pub fn validate_rpm(v: u32) -> Result<u32, ValidationError>` (≤ 20 000).
  - Reuse: the existing `validated()` style; reject, never clamp.
  - Done when: round-trip tests for `ThermalSnapshot` (including `unavailable` and `stalled` variants) and boundary tests for the three helpers pass.

- [ ] **`crates/fwpanel-service/src/thermal.rs` — create.** Module doc comment: hwmon is primary; the memory map is the fallback and duplicates upstream `power.rs` constants on purpose because `TempSensor` is private in 0.6.5 (cite `framework_lib-0.6.5/src/power.rs` `print_thermal`); the GUI never reads sysfs.
  - `pub const HWMON_ROOT: &str = "/sys/class/hwmon";`
  - `pub const FALLBACK_EC_WARN_MILLICELSIUS: [i32; 4] = [79_850, 85_850, 69_850, 107_850];` (observed on the target, kernel 7.2; used by the Phase 3 guard when hwmon gives no `temp*_max`).
  - `fn ec_label(raw: &str) -> String`:

    | Raw label | Display label |
    |---|---|
    | `local_f75303@4d` | "Board (F75303)" |
    | `cpu_f75303@4d` | "CPU (F75303)" |
    | `ddr_f75303@4d` | "Memory (F75303)" |
    | `cpu@4c` | "APU" |
    | anything else | passed through unchanged |

  - `pub fn find_hwmon(root: &Path, name: &str) -> Vec<PathBuf>`: entries whose `name` file (trimmed) equals `name`, sorted by path. Read errors mean "skip".
  - `pub fn read_hwmon_ec(dir: &Path) -> (Vec<TempSensor>, Vec<Fan>)`:
    - Temperatures: for N in 1..=8 where `tempN_input` exists, build id `ec:{N-1}`, label from `ec_label(tempN_label)` (fallback `"EC sensor {N}"`), and source `Ec`.
    - Reading: `tempN_fault` == `1` → `Unavailable("sensor fault")`. A parse or read error → `Unavailable(<io error>)`. A value ≤ 0 → `Unavailable("EC reported 0 °C — sensor may be frozen; a suspend/resume usually clears it")`. A value that fails `validate_millicelsius` → `Unavailable("implausible reading")`. Otherwise `Ok`.
    - Thresholds: `tempN_max` → warn and `tempN_crit` → crit, through `sanitize_threshold`.
    - Fans: for N in 1..=4 where `fanN_input` exists, index `N-1`. `fanN_fault` == `1` → `Stalled`. Otherwise `Ok { rpm, target_rpm: fanN_target }` through `validate_rpm`, with failures → `Unavailable`.
  - `pub fn read_hwmon_host(root: &Path) -> Vec<TempSensor>`. Rules per device:

    | hwmon `name` | `temp*_label` | id prefix | label | source |
    |---|---|---|---|---|
    | `k10temp` | `Tctl` | `cpu:{i}` | "CPU (Tctl)" | `Cpu` |
    | `amdgpu` | `edge` | `gpu:{i}` | "GPU" | `Gpu` |
    | `nvme` | `Composite` | `storage:{i}` | "NVMe" | `Storage` |

    - Find the labelled temperature by scanning `tempN_label` for N in 1..=8; if no label matches, use `temp1`.
    - Number duplicate devices: `i` is the 0-based device index, and the second and later devices get a " 2", " 3" suffix on the label.
    - Thresholds use `sanitize_threshold` (which drops the NVMe garbage value).
    - A missing device produces no entry, not an error.
  - `pub fn decode_memmap_temps(bytes: &[u8]) -> Vec<TempSensor>`:
    - Take the first 4 bytes (FL13 AMD order: Board, CPU, Memory, APU), with the same ids and labels as hwmon.
    - Sentinels:

      | Byte | Result |
      |---|---|
      | `0xFF` | omit the sensor |
      | `0xFE` | `Unavailable("sensor error")` |
      | `0xFD` | `Unavailable("sensor not powered")` |
      | `0xFC` | `Unavailable("sensor not calibrated")` |

    - Conversion: `(raw as i32 - 73) * 1000`, computed in i32 (never in u8; upstream underflows), then the same ≤ 0 and validation rules as hwmon.
    - Thresholds: `None`.
  - `pub fn decode_memmap_fans(bytes: &[u8]) -> Vec<Fan>`: 4 little-endian u16 values. `0xFFFF` → omit. `0xFFFE` → `Stalled`. Otherwise `Ok { rpm, target_rpm: None }`.
  - `pub fn read_snapshot(root: &Path, ec: &CrosEc, include_host: bool) -> Result<ThermalSnapshot, HardwareError>`:
    - If `find_hwmon(root, "cros_ec")` is non-empty, use the first entry with `EcSensorPath::Hwmon`.
    - Otherwise call `ec.read_memory(0x00, 0x0F)` and `ec.read_memory(0x10, 0x08)` (import `CrosEcDriver`); if either returns `None`, return `HardwareUnavailable("failed to read thermal data from the EC")`. Use `EcMemoryMap`.
    - Append `read_hwmon_host(root)` when `include_host`.
    - Use `timestamp_ms` from `hardware::now_ms()`; make it `pub(crate)`.
  - Tests: build a fake tree in a unique `std::env::temp_dir()` subdirectory (remove it at the end).
    - hwmon happy path matching the observed values.
    - Fault flags; a 0 reading; garbage thresholds dropped.
    - Unknown EC label passed through.
    - Missing host devices.
    - Duplicate nvme numbering.
    - Every memory-map sentinel; raw `0x48` (72 → −1 °C → unavailable); raw `0x91` (145 → 72 °C).
    - Fan sentinels.
  - Done when: `cargo test -p fwpanel-service thermal` passes.

- [ ] **`crates/fwpanel-service/src/hardware.rs` — `HardwareAccess::thermals()`.**
  - `pub async fn thermals(&self) -> Result<ThermalSnapshot, HardwareError>`: `access()?`, clone the EC, then `gate.run(move || thermal::read_snapshot(Path::new(thermal::HWMON_ROOT), &ec, true)).await.and_then(|r| r)`.
  - Add `feature::THERMALS` to `implemented_features()` and update the `features_advertise_all_implemented` test.
  - Done when: it compiles and the tests pass.

- [ ] **`crates/fwpanel-service/src/main.rs` — `GetThermals`.**
  - Add `mod thermal;` and `async fn get_thermals(&self, header) -> zbus::fdo::Result<String>`, copying `get_ports` exactly.
  - Update the module doc comment's method list.
  - Done when: `busctl introspect` lists `GetThermals`.

- [ ] **`src-tauri/src/service.rs` and `src-tauri/src/lib.rs`.**
  - Add `fn get_thermals(&self) -> zbus::Result<String>;` to the proxy and `pub fn get_thermals() -> Result<ThermalSnapshot, String>` following `get_ports`.
  - Add a `get_thermals` command following `get_ports` (with `log_err!("GetThermals", r)`) and register it in `generate_handler!`.

- [ ] **`src/lib/types.ts` — mirrors and generic card.**
  - Add `SensorSource`, `EcSensorPath`, `TempReading`, `TempSensor`, `FanReading`, `Fan` and `ThermalSnapshot`, with the exact snake_case wire names.
  - Add `export interface CardSnapshot<T> { data: T | null; error: string | null; lastSuccessAt: Date | null; }` unless it already exists.
  - Migrate `+page.svelte`, `PortsCard.svelte` and `InputDeckCard.svelte` to `CardSnapshot<PortsSnapshot>` / `CardSnapshot<InputDeckSnapshot>`, removing the `in`-check casts. Make `readCard<T>(card: CardSnapshot<T>, command: string)` generic.
  - Done when: `pnpm check` reports 0 errors.

- [ ] **Icons and formatting.**
  - Add `"thermometer"` and `"fan"` to `IconName` and draw both in `Icon.svelte` as 24×24 stroke glyphs: a thermometer bulb and stem; a three-blade fan around a hub.
  - Add `export function celsius(milli: number): string` to `format.ts`, returning one decimal, e.g. `48850 → "48.9 °C"`.

- [ ] **`src/lib/components/ThermalsCard.svelte` — create.**
  - Props: `{ card: CardSnapshot<ThermalSnapshot>; supported: boolean }`.
  - Wrapper: `<Card title="Thermals" id="thermals-heading" icon="thermometer" span>`.
  - Render ladder, following `PortsCard`: `!supported` → `.notice` "Update fwpanel-service to see thermals"; data → content; `unsupported_feature`/error with last-success time; otherwise `Skeleton`.
  - Content, grouped in source order EC, CPU, GPU, Storage. One row per sensor:
    - The label.
    - The value via `celsius()`, or the unavailable message in `.hint`.
    - An SVG bar (`viewBox="0 0 100 6"`, `preserveAspectRatio="none"`) over the domain 20–110 °C, with thin `rect` markers at warn and crit when present.
    - Tone: `ok` below warn, `warn` at or above warn, `danger` at or above crit, `neutral` with no thresholds.
  - Fan rows with the `fan` icon: "4,045 RPM · target 4,005 RPM" via `int()`; a `Stalled` warn badge; unavailable in `.hint`.
  - Footer `.hint`: "Source: kernel hwmon" or "Source: EC memory map (no thresholds; kernel older than 6.11)".
  - No inline `style`; colours from `app.css` tokens only.

- [ ] **`src/routes/+page.svelte` — wiring.**
  - `let thermalsCard = $state<CardSnapshot<ThermalSnapshot>>(freshCard());`
  - `const has = (f: string) => serviceState.kind === "ok" && serviceState.info.features.includes(f);`
  - In `refreshOnce()`, after the deck read: `if (has("thermals")) await readCard(thermalsCard, "get_thermals");`
  - Render `<ThermalsCard card={thermalsCard} supported={has("thermals")} />` as the first card after the charge-limit card.

- [ ] **Packaging text.** In `packaging/check-service.sh`, change "five application methods" to "six" and add a `GetThermals` call block after `GetPower`. In the spec, bump `Release: 3` and add a `%changelog` entry: "Add GetThermals (kernel hwmon + EC memory-map fallback)".

- [ ] **`plans/sensors-privacy-fp-led.md`.**
  - Add a line under Overview: "Sensor/thermal scope superseded by `plans/fan-thermals.md` (2026-10-15); this plan keeps privacy and fingerprint LED."
  - Strike through the sensor-only parts of the Phase 1 tasks and the `SensorsCard.svelte` file row, and mark decisions 2 and 3 as superseded.
  - Leave decision 6 (`CardSnapshot<T>`) as-is with "done in fan-thermals Phase 1 if it runs first".

- [ ] **`AGENTS.md`.**
  - In "What this repo is", add `GetThermals` to the method list and add `plans/fan-thermals.md` next to the plan reference.
  - Under "Rules for implementation", add a bullet:
    > The service may read kernel hwmon sysfs (`/sys/class/hwmon`) read-only for thermals; framework_lib EC memory-map reads are the fallback when no `cros_ec` hwmon exists. The GUI still never reads sysfs. Fan writes go only through framework_lib.
  - Reword "all through `framework_lib =0.6.5`" to "EC access through `framework_lib =0.6.5`".

### Execution Tracking Rules

Set **Status** to `In Progress` when work starts. Check off tasks as they are completed, and strike through superseded tasks. Mark the phase `Complete` only after the owner confirms, then commit and tag `fan-thermals-p1`.

### Verification

- [ ] `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace` are all clean.
- [ ] `pnpm check` reports 0 errors; `pnpm build` succeeds.
- [ ] With the owner-approved reinstall (`just install-all`, or the RPM), `busctl --system call io.github.singh_gur.Fwpanel1 /io/github/singh_gur/Fwpanel1 io.github.singh_gur.Fwpanel1 GetThermals` returns `ec_path":"hwmon"`, 4 EC sensors plus CPU/GPU/NVMe, and 1 fan. **No prompt** appears.
- [ ] Every value is within ±1 °C / ±150 RPM of `sensors` (or `cat` of the same sysfs files) taken at the same moment.
- [ ] The dashboard shows the card. Stopping the service makes the card show stale data with a last-success time and does not blank the other cards.

### Completion Gate

The owner reviews the running dashboard and explicitly confirms the phase is complete.

### Outputs

The `GetThermals` method, the `thermal.rs` module with tests, `ThermalsCard`, a generic `CardSnapshot<T>`, and updated AGENTS.md, check script, spec and superseded plan.

---

## Phase 2: Power Profiles

- **Objective:** Read and switch the platform power profile through `fwpanel-service`.
- **Status:** Not Started
- **Complexity:** Medium
- **Estimated Time:** 60 minutes
- **Prerequisites:** Phase 1 (`CardSnapshot<T>`, `has()` helper)

### Context for this Phase

This is a non-EC write that proceeds without a prompt for active local sessions. It touches neither the hardware gate nor framework_lib.

### Files

| Path | Action | Purpose |
| --- | --- | --- |
| `crates/fwpanel-protocol/src/lib.rs` | modify | `PowerProfile`, `PowerProfileState`, validation, `feature::POWER_PROFILES` |
| `crates/fwpanel-service/src/ppd.rs` | create | PPD proxy, get/set with readback |
| `crates/fwpanel-service/src/auth.rs` | modify | `ACTION_SET_POWER_PROFILE`, `check_active()` |
| `crates/fwpanel-service/src/main.rs` | modify | `GetPowerProfile`, `SetPowerProfile`, `profile_pending` |
| `crates/fwpanel-service/src/hardware.rs` | modify | Feature registration only |
| `src-tauri/src/service.rs`, `src-tauri/src/lib.rs` | modify | Proxy, wrappers, commands |
| `src/lib/types.ts` | modify | Mirrors |
| `src/lib/components/PowerProfileCard.svelte` | create | Segmented selector |
| `src/routes/+page.svelte` | modify | Poll and layout |
| `packaging/polkit/io.github.singh_gur.fwpanel.policy` | modify | `set-power-profile` action |
| `packaging/check-service.sh`, `packaging/rpm/fwpanel-service.spec`, `AGENTS.md` | modify | "eight methods", smoke call, `Release: 4`, docs |

### Implementation Tasks

- [ ] **Protocol.**
  - `feature::POWER_PROFILES = "power_profiles"`.
  - `PowerProfile` (`#[serde(rename_all = "kebab-case")]`, `Copy`): `PowerSaver`, `Balanced`, `Performance`, plus `pub fn as_str(self) -> &'static str` returning the PPD strings.
  - `PowerProfileState { active: PowerProfile, available: Vec<PowerProfile>, performance_degraded: Option<String> }`.
  - `pub fn validate_power_profile_request(s: &str) -> Result<PowerProfile, ValidationError>`: an exact match of the three strings, else `InvalidArgument`.
  - Tests: round trip, each valid string, `"quiet"`, `""` and `"Performance"` rejected.

- [ ] **`crates/fwpanel-service/src/auth.rs`.**
  - `pub const ACTION_SET_POWER_PROFILE: &str = "io.github.singh_gur.fwpanel.set-power-profile";`
  - `pub async fn check_active(&self, sender: &str, action: &'static str) -> bool { self.check(sender, action, 0).await }`: non-interactive and fail-closed.
  - Extend the `action_ids_match_policy_files` test.

- [ ] **`crates/fwpanel-service/src/ppd.rs` — create.**
  - Proxy: `#[proxy(interface = "org.freedesktop.UPower.PowerProfiles", default_service = "org.freedesktop.UPower.PowerProfiles", default_path = "/org/freedesktop/UPower/PowerProfiles")] trait PowerProfiles` with these properties:
    - `#[zbus(property)] fn active_profile(&self) -> zbus::Result<String>;`
    - `#[zbus(property)] fn set_active_profile(&self, value: &str) -> zbus::Result<()>;`
    - `#[zbus(property)] fn profiles(&self) -> zbus::Result<Vec<HashMap<String, zbus::zvariant::OwnedValue>>>;`
    - `#[zbus(property)] fn performance_degraded(&self) -> zbus::Result<String>;`
  - Build it with `PowerProfilesProxy::builder(&conn).cache_properties(zbus::proxy::CacheProperties::No).build()` so every read is fresh.
  - `pub struct Ppd { connection: zbus::Connection }` (`zbus::Connection::system()` at startup).
  - `pub async fn state(&self) -> Result<PowerProfileState, HardwareError>`:
    - Read the three properties.
    - Map each `Profiles` entry's `"Profile"` string through `validate_power_profile_request`, silently dropping unknown names.
    - An `ActiveProfile` that is not a known profile → `InvalidData`.
    - Empty `PerformanceDegraded` → `None`.
  - `pub async fn set(&self, wanted: PowerProfile) -> Result<PowerProfileState, HardwareError>`:
    - Read `state()`. If `wanted` is not in `available` → `InvalidArgument("profile not offered by the power-profiles daemon")`. If it is already active → return the state with no write.
    - Otherwise call `set_active_profile(wanted.as_str())` once (a failure → `HardwareUnavailable`), then re-read `state()` (a failure → `OutcomeUnknown`).
    - If `active != wanted` → `OutcomeUnknown` with a "refresh to see the actual profile" message. Never retry.
  - Wrap every call in `tokio::time::timeout(Duration::from_secs(5), …)` (timeout → `HardwareUnavailable("power-profiles daemon did not respond")`).
  - Map `zbus::Error::MethodError` names `org.freedesktop.DBus.Error.ServiceUnknown` / `NameHasNoOwner` to `UnsupportedFeature("power-profiles-daemon is not running")`.
  - Put the error mapping in a pure `fn map_ppd_error(&zbus::Error) -> HardwareError`, and the profile mapping in a pure `fn build_state(active: &str, profiles: Vec<String>, degraded: String) -> Result<PowerProfileState, HardwareError>`; unit-test both.
  - Reuse `HardwareError` (make `HardwareError::new` `pub(crate)`).

- [ ] **`crates/fwpanel-service/src/main.rs`.**
  - Add `ppd: ppd::Ppd` and `profile_pending: AtomicBool` to `Fwpanel1`.
  - `get_power_profile`: `require_read_access` → `self.ppd.state()`.
  - `set_power_profile(header, profile: String)`:
    1. `require_read_access`.
    2. `validate_power_profile_request` (on failure → `InvalidArgument` "profile must be power-saver, balanced, or performance").
    3. Claim `profile_pending` with the same Drop-guard pattern (`Busy` "another power-profile change is in progress").
    4. Get the sender (none → `AccessDenied`).
    5. `self.polkit.check_active(&sender, auth::ACTION_SET_POWER_PROFILE)`; false → `AccessDenied` "this session may not change the power profile".
    6. `self.ppd.set(profile)`.
  - Add `feature::POWER_PROFILES` to `implemented_features()`.

- [ ] **Policy.** Add an action `io.github.singh_gur.fwpanel.set-power-profile` with description "Change the system power profile", the defaults `no`/`no`/`yes`, and a comment: "Matches power-profiles-daemon/tuned-ppd defaults; the service calls PPD as root, so this action is the real authorization."

- [ ] **Client.**
  - Proxy methods `get_power_profile()` and `set_power_profile(&self, profile: &str)`, both via `call()` (10 s; no prompt is possible).
  - Commands `get_power_profile` and `set_power_profile(profile: String)`, registered in `generate_handler!`.
  - Add TS mirrors `PowerProfile = "power-saver" | "balanced" | "performance"` and `PowerProfileState`.

- [ ] **`src/lib/components/PowerProfileCard.svelte` — create.**
  - Props: `{ card: CardSnapshot<PowerProfileState>; supported: boolean; onApplied: () => void }`.
  - Wrapper: `<Card title="Power profile" id="profile-heading" icon="gauge">`.
  - A `role="radiogroup"` with three buttons (`aria-checked`) in the order Power saver / Balanced / Performance. Disable a button when its profile is not in `available` or while applying.
  - Clicking a non-active profile immediately invokes `set_power_profile({ profile })`, shows a verified result or the `humanError` text, then calls `onApplied()`.
  - When `performance_degraded` is set, show a `.notice` warn: "Performance limited: {reason}".
  - Show a `.hint` explaining that profiles change platform power limits (SPL/boost) via power-profiles-daemon.
  - `unsupported_feature` → "power-profiles-daemon is not running".

- [ ] **`+page.svelte`.** Add `profileCard`; `if (has("power_profiles")) await readCard(profileCard, "get_power_profile");`; render the card next to `ThermalsCard`, before it in the grid.

- [ ] **Docs.**
  - `check-service.sh`: "eight application methods" and a `GetPowerProfile` smoke call.
  - Spec: `Release: 4` and changelog "Add GetPowerProfile/SetPowerProfile (power-profiles-daemon proxy)".
  - AGENTS.md: add both methods to the list. Add a rule bullet: "Power profiles are proxied by the service to `org.freedesktop.UPower.PowerProfiles`, authorized by the fwpanel `set-power-profile` action (no prompt for active local users); the GUI does not talk to PPD directly."

### Execution Tracking Rules

Same as Phase 1; tag `fan-thermals-p2`.

### Verification

- [ ] All Rust and frontend gates from Phase 1 pass.
- [ ] (Owner-approved reinstall) Selecting each profile in the app makes `powerprofilesctl get` report it, with **no prompt**.
- [ ] A change made through GNOME Quick Settings appears in the card within one poll (≤ 5 s).
- [ ] `busctl … SetPowerProfile s quiet` returns `invalid_argument` and does not change the profile.
- [ ] Stopping `tuned-ppd` (owner-approved) makes the card show "power-profiles-daemon is not running"; restart it afterwards.
- [ ] The original profile is restored after testing.

### Completion Gate

The owner confirms the profile switching and the no-prompt authorization behave as intended.

### Outputs

Two methods, one polkit action, `ppd.rs` with tests, and `PowerProfileCard`.

---

## Phase 3: Manual Fan Control and Safety Supervisor

- **Objective:** Let an administrator set a fixed fan duty or restore EC auto, with fail-safes so the fan is never left manual without an owner.
- **Status:** Not Started
- **Complexity:** High
- **Estimated Time:** 120 minutes
- **Prerequisites:** Phase 1 (`thermal::read_snapshot`, `FALLBACK_EC_WARN_MILLICELSIUS`)

### Context for this Phase

These are the first EC writes after charge limit. They cannot be verified by readback (the EC has no `GET_FAN_DUTY`), so success means "the EC accepted the command". The user sees the effect as RPM convergence in the thermals card.

The supervisor is a background tokio task. It does nothing while the mode is `auto` and nothing is pending.

### Files

| Path | Action | Purpose |
| --- | --- | --- |
| `crates/fwpanel-protocol/src/lib.rs` | modify | `FanMode`, `AutoReason`, `FanControlState`, `validate_fan_duty_request`, `feature::FAN_CONTROL`, `ThermalSnapshot.fan_control` |
| `crates/fwpanel-service/src/fan.rs` | create | `FanController`, `FanOps` seam, supervisor, guard logic, logind listener, tests |
| `crates/fwpanel-service/src/hardware.rs` | modify | `set_fan_duty`, `restore_fan_auto`, `ec_temps`, `restore_auto_fan_blocking` |
| `crates/fwpanel-service/src/auth.rs` | modify | `check_write_bounded(sender, action)`, two new action consts |
| `crates/fwpanel-service/src/main.rs` | modify | `--restore-auto-fan` mode, startup restore, `Arc` sharing, spawned tasks, `SetFanDuty`, `RestoreFanAuto`, `GetThermals` adds `fan_control` |
| `packaging/systemd/fwpanel-service.service` | modify | `ExecStopPost` |
| `packaging/polkit/io.github.singh_gur.fwpanel.policy` | modify | `set-fan-control`, `restore-fan-auto` |
| `src-tauri/src/service.rs`, `src-tauri/src/lib.rs` | modify | `call_write` helper, `set_fan_duty`, `restore_fan_auto` |
| `src/lib/types.ts` | modify | Mirrors |
| `src/lib/components/FanControlCard.svelte` | create | Fan control UI |
| `src/lib/components/ThermalsCard.svelte` | modify | Mode badge on the fan row |
| `src/routes/+page.svelte` | modify | Layout |
| `packaging/check-service.sh`, spec, `AGENTS.md` | modify | "ten methods", `Release: 5`, docs |

### Implementation Tasks

- [ ] **Protocol.**
  - `feature::FAN_CONTROL = "fan_control"`.
  - `FanMode` (`#[serde(tag = "mode", rename_all = "snake_case")]`): `Auto`, `Manual { duty_percent: u8 }`, `Curve { curve_id: String }`. Doc comment: "`Curve` reserved for Phase 4; not produced yet."
  - `AutoReason` (`snake_case`): `Startup`, `User`, `ThermalGuard`, `SensorFailure`, `ResumeFailed`.
  - `FanControlState { mode: FanMode, changed_at_ms: u64, auto_reason: Option<AutoReason> }`.
  - Add `#[serde(default)] pub fan_control: Option<FanControlState>` to `ThermalSnapshot`.
  - `pub fn validate_fan_duty_request(v: u32) -> Result<u8, ValidationError>` (0…100).
  - Tests: round trip of every mode; a Phase-1-shaped JSON without `fan_control` still decodes; duty boundaries 0/100/101/`u32::MAX`.

- [ ] **`auth.rs`.**
  - Change `check_write_bounded(&self, sender: &str)` to `check_write_bounded(&self, sender: &str, action: &'static str)` and pass `action` to `check_authorization`. Update the `set_charge_limit` call site to pass `ACTION_SET_CHARGE_LIMIT`.
  - Add `ACTION_SET_FAN_CONTROL = "io.github.singh_gur.fwpanel.set-fan-control"` and `ACTION_RESTORE_FAN_AUTO = "io.github.singh_gur.fwpanel.restore-fan-auto"`, and extend the tests.

- [ ] **`hardware.rs`.**
  - `pub async fn set_fan_duty(&self, pct: u8) -> Result<(), HardwareError>`: under the gate, `ec.fan_set_duty(None, pct as u32)`; an error → `HardwareUnavailable("fan duty write failed: {e:?}")`.
  - `pub async fn restore_fan_auto(&self) -> Result<(), HardwareError>`: under the gate, `ec.autofanctrl(None)`; an error → `HardwareUnavailable`.
  - `pub async fn ec_temps(&self) -> Result<ThermalSnapshot, HardwareError>`: like `thermals()` but `include_host = false`.
  - `pub fn restore_auto_fan_blocking() -> i32`, which does not use the gate (separate process):
    - `detect()`. `Ready` → `autofanctrl(None)`; on `Ok` return 0, on `Err` print to stderr and return 1.
    - `UnsupportedPlatform`/`DriverUnavailable` → print "nothing to restore" and return 0.
  - Add `feature::FAN_CONTROL` to `implemented_features()`.

- [ ] **`crates/fwpanel-service/src/fan.rs` — create.**
  - `pub struct FanController { state: std::sync::Mutex<Inner> }`.
  - `Inner { control: FanControlState, resume_due: Option<std::time::Instant>, failed_ticks: u8 }`.
  - Never hold the mutex across `.await`.
  - Constructor: `new()` starts as `Auto` / `Startup` / `now_ms()`.
  - Methods:
    - `snapshot() -> FanControlState`
    - `set_manual(pct)`
    - `set_auto(reason)`
    - `mark_resumed()`: if the mode is not `Auto`, set `resume_due = now + 2 s`.
    - `is_active() -> bool`: mode ≠ `Auto` or `resume_due` is set.
  - `pub(crate) fn guard_tripped(sensors: &[TempSensor]) -> bool`: true if any `source == Ec` sensor with `Ok { millicelsius }` has `millicelsius >= warn`, where warn = `warn_millicelsius` or else `FALLBACK_EC_WARN_MILLICELSIUS[index]` (index parsed from the `ec:{i}` id; an unknown index uses 85_000).
  - `pub(crate) fn all_ec_unavailable(sensors: &[TempSensor]) -> bool`: true when there are no `Ec` sensors with `Ok` readings.
  - Testable seam: `pub(crate) struct FanOps<R, D, A> { read_ec: R, set_duty: D, set_auto: A }` with `R: FnMut() -> Result<Vec<TempSensor>, HardwareError>`, `D: FnMut(u8) -> Result<(), HardwareError>`, `A: FnMut() -> Result<(), HardwareError>`.
  - `pub(crate) fn tick(&self, ops: &mut FanOps<…>, now: Instant) -> TickOutcome`, synchronous, in this order:
    1. If not `is_active()`, return `Idle`.
    2. `read_ec()`. `Err` with code `Busy` → `Skipped` (no state change). Any other `Err` counts as a failed tick.
    3. If `guard_tripped`, call `set_auto()` (ignore its result except logging) and set the state to `Auto`/`ThermalGuard`. Return.
    4. If `all_ec_unavailable` or the read failed, `failed_ticks += 1`; at 3, call `set_auto()` and set `Auto`/`SensorFailure`. Return. Otherwise reset `failed_ticks = 0`.
    5. If `resume_due <= now` and the mode is `Manual { d }`, call `set_duty(d)`:
       - `Ok` → clear `resume_due`.
       - `Busy` → keep it pending (no write happened).
       - Other `Err` → `Auto`/`ResumeFailed` and clear `resume_due`.
  - Async wrapper `pub async fn run_supervisor(ctrl: Arc<FanController>, hw: Arc<HardwareAccess>)`:
    - `tokio::time::interval(2 s)` with `MissedTickBehavior::Skip`.
    - Each tick, if `is_active()`, perform the same steps with async hardware calls (`hw.ec_temps().await.map(|s| s.sensors)`, `hw.set_fan_duty`, `hw.restore_fan_auto`) and log state changes to stderr.
    - Implement the decision logic once: the async wrapper gathers results and calls small pure helpers shared with `tick`, so the logic is not duplicated.
  - logind listener `pub async fn watch_sleep(ctrl: Arc<FanController>)`:
    - Proxy `#[proxy(interface = "org.freedesktop.login1.Manager", default_service = "org.freedesktop.login1", default_path = "/org/freedesktop/login1")] trait Login1 { #[zbus(signal)] fn prepare_for_sleep(&self, start: bool) -> zbus::Result<()>; }`.
    - `receive_prepare_for_sleep().await`. For each signal with `args()?.start == false`, call `ctrl.mark_resumed()`.
    - A connection or stream failure is logged once and the task ends; resume re-apply is then unavailable, while the guard keeps working.
  - Tests using `FanOps` closures that log calls:
    - Idle in auto (no reads).
    - Busy read skipped.
    - Guard trips on the hwmon warn value and on the fallback table.
    - 3 failed ticks → `sensor_failure` (2 do not).
    - Resume re-apply after the due time only.
    - A busy re-apply stays pending; an error re-apply → `resume_failed` with exactly one write.
    - A guard trip during manual calls `set_auto` exactly once.

- [ ] **`main.rs`.**
  - At the top of `main`: `if std::env::args().nth(1).as_deref() == Some("--restore-auto-fan") { std::process::exit(hardware::restore_auto_fan_blocking()); }`.
  - Change `hardware` to `Arc<hardware::HardwareAccess>` and add `fan: Arc<fan::FanController>` to `Fwpanel1`.
  - Before building the bus connection: `if let Err(e) = hardware.restore_fan_auto().await { eprintln!(…) }` (ignore unsupported-platform errors).
  - After `build()`: `tokio::spawn(fan::run_supervisor(fan.clone(), hardware.clone()))` and `tokio::spawn(fan::watch_sleep(fan.clone()))`.
  - `get_thermals`: set `snapshot.fan_control = Some(self.fan.snapshot())` before `ok_json`.
  - `set_fan_duty(header, percent: u32)`: the `set_charge_limit` skeleton with:
    - `validate_fan_duty_request` (message "fan duty must be an integer between 0 and 100");
    - `write_pending`, whose Busy message becomes "another authorized change is already in progress" (also update the charge-limit message to this shared text);
    - `check_write_bounded(&sender, auth::ACTION_SET_FAN_CONTROL)` and `gate_after_auth`;
    - `self.hardware.set_fan_duty(pct)`. On `Ok`: `self.fan.set_manual(pct)` and reply `ok_json(&self.fan.snapshot())`. On `Err`: no state change, return the error.
  - `restore_fan_auto(header)`:
    - `require_read_access` → sender → `check_active(&sender, ACTION_RESTORE_FAN_AUTO)` (false → `AccessDenied`).
    - Does not touch `write_pending`.
    - `self.hardware.restore_fan_auto()`. `Ok` → `set_auto(AutoReason::User)` and return the snapshot. `Err` → return the error, state unchanged.
  - Update `names_are_the_approved_contract` and the module docs.

- [ ] **systemd unit.** Add `ExecStopPost=/usr/libexec/fwpanel-service --restore-auto-fan` with a comment ("fail-safe: hand the fan back to EC auto on any stop, including crash/abort"). No other changes.

- [ ] **Policy.**
  - `set-fan-control`: "Change the fan speed", defaults `no`/`no`/`auth_admin`, with the comment "manual fan duty and fan curves can raise temperatures; no retained authorization".
  - `restore-fan-auto`: "Return the fan to automatic control", defaults `no`/`no`/`yes`, with the comment "safe direction; must never be blocked by a prompt".

- [ ] **Client.**
  - In `service.rs`, extract `fn call_write(method: &str, invoke: impl FnOnce(&Fwpanel1ProxyBlocking) -> zbus::Result<String>) -> Result<String, String>`, using a `WRITE_TIMEOUT` connection and keeping the existing `service-unavailable` tagging. Refactor `set_charge_limit` onto it with no behaviour change.
  - Add `set_fan_duty(percent: u32) -> Result<FanControlState, String>` via `call_write`, and `restore_fan_auto()` via `call`.
  - Add the commands `set_fan_duty(percent: u32)` and `restore_fan_auto()` and register them.

- [ ] **`src/lib/components/FanControlCard.svelte` — create.**
  - Props: `{ thermals: CardSnapshot<ThermalSnapshot>; supported: boolean; onApplied: () => void }`.
  - Wrapper: `<Card title="Fan" id="fan-heading" icon="fan">`. Current mode from `thermals.data?.fan_control`.
  - Readout:
    - `Auto` badge `ok` "Automatic (EC)".
    - `Manual` badge `warn` "Manual {d}%".
    - Current RPM from `thermals.data.fans[0]`.
    - When the mode is `Auto` and `auto_reason` is `thermal_guard`, `sensor_failure` or `resume_failed`, a `.notice` explains it ("fwpanel returned the fan to automatic control because …").
  - Controls, following `ChargeLimitControl` (the draft syncs only while not dirty):
    - Slider 0–100 step 1 with an SVG fill bar (no inline style) and preset buttons 0 / 30 / 50 / 75 / 100.
    - "Apply" submits `set_fan_duty({ percent })`. A `.hint` explains the administrator prompt.
    - At draft 0, a warn `.notice`: "The fan will stop. fwpanel returns control to the EC if a sensor reaches its warning temperature."
    - A "Restore automatic" button, shown when the mode ≠ `auto`, invokes `restore_fan_auto` (no prompt).
    - Both actions call `onApplied()` on success and show `humanError` on failure.
  - Footer `.hint`: "Mode is what fwpanel last applied; the EC cannot report it. Other fan tools (e.g. fw-fanctrl) will conflict."

- [ ] **`ThermalsCard.svelte`.** When `fan_control` is present, show a `Badge` next to the fan row: "Auto" or "Manual {d}%".

- [ ] **`+page.svelte`.** Render `<FanControlCard thermals={thermalsCard} supported={has("fan_control")} onApplied={() => void refreshCycle()} />` next to `ThermalsCard`. No new poll; it reuses the thermals data.

- [ ] **Docs.**
  - `check-service.sh`: "ten application methods". Do not add write calls.
  - Spec: `Release: 5` and changelog "Add SetFanDuty/RestoreFanAuto, fan safety supervisor, ExecStopPost auto-fan restore".
  - AGENTS.md:
    - Add the two methods to the method list.
    - Replace "Only an explicit charge-limit Apply may request administrator authentication" with "Only explicit charge-limit or fan-control Apply actions may request administrator authentication; restoring fan auto and changing power profiles never prompt."
    - Add a bullet listing the permitted automatic fan writes (startup restore, `ExecStopPost`, thermal guard, sensor-failure fallback, resume re-apply) as the only exceptions to "never automatically retry/perform a mutation", and stating that the fan mode is service-owned and not readable from the EC.

### Execution Tracking Rules

Same as Phase 1; tag `fan-thermals-p3`. **Live fan writes need explicit owner approval before the live verification steps.**

### Verification

- [ ] All Rust and frontend gates pass, including the new `fan.rs` tests.
- [ ] (Owner-approved) Apply 100% → admin prompt → `fan1_input` rises toward max within 10 s. Apply 0% → the fan stops (RPM → 0 within 15 s). Restore automatic → **no prompt**, and RPM returns near `fan1_target`.
- [ ] (Owner-approved) In manual 100%, suspend (`systemctl suspend`) and resume. The journal shows a resume re-apply, and the RPM is high again within 5 s. Record whether the EC had actually reverted to auto, to confirm or refute the medium-confidence assumption.
- [ ] (Owner-approved) In manual 0%, `sudo systemctl stop fwpanel-service` → the fan resumes EC control (RPM follows `fan1_target`). Repeat with `sudo kill -9 <pid>` → after the systemd restart, the journal shows the startup restore.
- [ ] `busctl … SetFanDuty u 101` → `invalid_argument` with no prompt and no write.
- [ ] Optional, only if the owner asks: guard trip under load at 0% (`stress-ng --cpu 0 --timeout 120`) → the card shows the `thermal_guard` notice.

### Completion Gate

The owner confirms the manual control, fail-safes and authorization behaviour on hardware.

### Outputs

Two methods, two polkit actions, `fan.rs` with tests, the `ExecStopPost` fail-safe, `FanControlCard`, and a recorded finding about EC resume behaviour.

---

## Phase 4: Fan Curves, Persistence, and Boot Enablement

- **Objective:** Preset and custom temperature→duty curves run by the service, persisted and applied from boot.
- **Status:** Not Started
- **Complexity:** High
- **Estimated Time:** 120 minutes
- **Prerequisites:** Phase 3 (supervisor, `FanController`, `set-fan-control` action)

### Context for this Phase

The supervisor gains a curve mode, and the service becomes enabled at boot. That replaces the "never enabled at boot" packaging rule.

### Files

| Path | Action | Purpose |
| --- | --- | --- |
| `crates/fwpanel-protocol/src/lib.rs` | modify | `FanCurvePoint`, `FanCurve`, `FanCurvesState`, `validate_fan_curve`, `feature::FAN_CURVES` |
| `crates/fwpanel-service/src/curve.rs` | create | Presets, interpolation, smoothing, persisted config, tests |
| `crates/fwpanel-service/src/fan.rs` | modify | Curve mode in the controller and supervisor |
| `crates/fwpanel-service/src/main.rs` | modify | Load config at startup, `GetFanCurves`, `ApplyFanCurve`, persist on mode changes |
| `crates/fwpanel-service/src/hardware.rs` | modify | Feature registration |
| `packaging/systemd/fwpanel-service.service` | modify | `StateDirectory=fwpanel`, comments |
| `packaging/systemd/80-fwpanel-service.preset` | create | `enable fwpanel-service.service` |
| `packaging/rpm/fwpanel-service.spec` | modify | Install the preset, `%post`/`%preun`, `Release: 6`, changelog |
| `packaging/stage-service.sh`, `packaging/install.sh` | modify | Sixth file, enable/disable, text |
| `src-tauri/src/service.rs`, `src-tauri/src/lib.rs` | modify | `get_fan_curves`, `apply_fan_curve` |
| `src/lib/types.ts` | modify | Mirrors |
| `src/lib/components/FanControlCard.svelte` | modify | Mode selector, curve editor, preview |
| `packaging/check-service.sh`, `AGENTS.md` | modify | "twelve methods", `GetFanCurves` smoke call, docs |

### Implementation Tasks

- [ ] **Protocol.**
  - `feature::FAN_CURVES = "fan_curves"`.
  - `FanCurvePoint { temp_celsius: u8, duty_percent: u8 }` (`Copy`).
  - `FanCurve { id: String, label: String, points: Vec<FanCurvePoint> }`.
  - `FanCurvesState { presets: Vec<FanCurve>, custom: Option<FanCurve>, control: FanControlState }`.
  - `pub fn validate_fan_curve(points: &[FanCurvePoint]) -> Result<(), ValidationError>`:
    - 2–8 points;
    - each temp 30…95 and strictly increasing;
    - each duty 0…100 and non-decreasing;
    - last duty == 100.
  - Test every rule.

- [ ] **`crates/fwpanel-service/src/curve.rs` — create.**
  - Presets (temp °C → duty %), tunable during live verification:

    | id | label | points |
    |---|---|---|
    | `quiet` | Quiet | (45,0) (55,15) (65,25) (75,45) (85,100) |
    | `balanced` | Balanced | (40,15) (60,30) (70,40) (75,80) (85,100) |
    | `performance` | Performance | (35,30) (50,50) (60,70) (70,90) (78,100) |

    All three must pass `validate_fan_curve` (unit test).
  - `pub fn interpolate(points, temp_milli: i32) -> u8`: below the first point → first duty; at or above the last → 100; otherwise linear between neighbours, rounded to the nearest integer.
  - `pub struct Smoother { samples: VecDeque<i32> }` (capacity 5):
    - `push(t) -> i32` returns `t` if `t >= mean + 5000`, otherwise the mean.
    - The input temperature is the max over the `Ec` sensors with `Ok` readings.
  - `pub fn should_write(last: Option<u8>, target: u8) -> bool`: `last.is_none()` or `|target − last| >= 2` or (`target` ∈ {0, 100} and `last != Some(target)`).
  - Persisted config:
    - `#[derive(Serialize, Deserialize)] struct FanConfig { version: u32 /* 1 */, active: String /* "auto" | preset id | "custom" */, custom: Option<Vec<FanCurvePoint>> }`.
    - `pub const CONFIG_PATH: &str = "/var/lib/fwpanel/fan.json";`
    - `load(path) -> FanConfig`: a missing, unparseable or invalid file (wrong version, unknown active id, custom fails validation) → the default `{1, "auto", None}`, plus a stderr log.
    - `save(path, &FanConfig) -> io::Result<()>`: write to `fan.json.tmp`, `sync_all`, then `rename`.
  - Tests: interpolation edges, smoother fast ramp-up and averaging, `should_write`, load/save round trip, a corrupt file falls back to auto, and an invalid custom curve falls back to auto.

- [ ] **`fan.rs` — curve mode.**
  - `Inner` gains `curve: Option<(String, Vec<FanCurvePoint>)>`, `smoother: Smoother`, and `last_written: Option<u8>`.
  - `set_curve(id, points)`: the mode becomes `Curve { curve_id: id }`, with `last_written = None` and a fresh smoother.
  - `set_manual` and `set_auto` clear `curve`.
  - `mark_resumed()` in curve mode sets `last_written = None` (this forces a write).
  - Tick order: steps 1–4 are unchanged (the guard and sensor-failure trips also clear the curve). Then:
    - Curve mode: `target = interpolate(points, smoother.push(max_ec))`. If `should_write`, call `set_duty(target)`: `Ok` → `last_written = Some(target)`; `Busy` → skip; other `Err` → `set_auto()` and `Auto`/`SensorFailure`, logged as "curve write failed".
    - Otherwise run the Phase 3 resume step.
  - New tests: the curve writes on first tick, skips small changes, writes the 0 and 100 transitions, writes after resume, and a guard trip clears the curve.

- [ ] **`main.rs`.**
  - At startup, after the restore-auto: `let cfg = curve::load(Path::new(curve::CONFIG_PATH));`. If `cfg.active != "auto"`, resolve the points (preset table or `cfg.custom`) and call `fan.set_curve(...)`.
  - `get_fan_curves(header)`: read access → `FanCurvesState { presets, custom: cfg.custom as FanCurve { id: "custom", label: "Custom" }, control: fan.snapshot() }`. Hold the loaded config in `Fwpanel1` as `std::sync::Mutex<FanConfig>`.
  - `apply_fan_curve(header, curve_id: String, points: Vec<(u8, u8)>)`:
    1. Read access.
    2. Validate: `curve_id` ∈ {`quiet`, `balanced`, `performance`, `custom`}; `custom` requires `validate_fan_curve(points)`; presets require empty `points`. Failures → `InvalidArgument`.
    3. `write_pending`.
    4. `check_write_bounded(&sender, ACTION_SET_FAN_CONTROL)` and `gate_after_auth`.
    5. Save the config (`active = curve_id`; `custom` updated only for `custom`). An I/O error → `HardwareUnavailable("could not save fan configuration")` with no mode change.
    6. `fan.set_curve(...)` and return `fan.snapshot()`. The supervisor's next tick performs the first write.
  - Persist `active = "auto"` whenever `set_fan_duty` succeeds (manual is not persisted), `restore_fan_auto` succeeds, or the supervisor trips the guard or sensor failure. Give `FanController` an `on_auto: Box<dyn Fn() + Send + Sync>` callback set from `main` that saves `active = "auto"` (logging errors).
  - Register `feature::FAN_CURVES`.

- [ ] **Packaging — boot enablement.**
  - Unit: add `StateDirectory=fwpanel` and `StateDirectoryMode=0700`. Replace the comment "Activated on demand through D-Bus" with "Enabled at boot via 80-fwpanel-service.preset so saved fan curves apply before login; still D-Bus activatable". `ExecStopPost` stays.
  - Create `packaging/systemd/80-fwpanel-service.preset` containing a header comment and `enable fwpanel-service.service`.
  - Spec:
    - `%install`: install it to `/usr/lib/systemd/system-preset/80-fwpanel-service.preset` and list it in `%files`.
    - `%post`: keep the reloads and add `if [ $1 -eq 1 ]; then /usr/bin/systemctl preset fwpanel-service.service >/dev/null 2>&1 || true; fi`.
    - Add `%preun`: `if [ $1 -eq 0 ]; then /usr/bin/systemctl --no-reload disable --now fwpanel-service.service >/dev/null 2>&1 || true; fi`.
    - Replace the "never enabled at boot" comment.
    - Bump to `Release: 6` and add a changelog entry.
  - `stage-service.sh`: install the preset file and change "five files" to "six files".
  - `install.sh`:
    - Add `"/usr/lib/systemd/system-preset/80-fwpanel-service.preset|0644"` to `SERVICE_FILES` and change "five" to "six" in the comment.
    - `install_service_files`: after `daemon-reload`, add `sudo systemctl enable fwpanel-service.service` and replace the comment.
    - `install_service`: change the message to "Host service installed and enabled at boot (applies saved fan curves before login)."
    - `remove_service`: use `sudo systemctl disable --now "$SERVICE_UNIT" 2>/dev/null || true` instead of `stop`.
  - Done when: `SERVICE_FILES`, `stage-service.sh` and the spec `%files` list the same six paths.

- [ ] **Client.**
  - Proxy `get_fan_curves()` via `call`, and `apply_fan_curve(&self, curve_id: &str, points: Vec<(u8, u8)>)` via `call_write`.
  - Commands `get_fan_curves()` and `apply_fan_curve(curve_id: String, points: Vec<FanCurvePoint>)`, mapping the points to tuples. The JS call is `invoke("apply_fan_curve", { curveId, points })`.
  - TS mirrors.

- [ ] **`FanControlCard.svelte` — curves.**
  - When `has("fan_curves")`:
    - Call `get_fan_curves` on mount and after each successful apply. The live mode still comes from `thermals.fan_control`.
    - Mode selector, a `role="radiogroup"`: Automatic / Manual / Quiet / Balanced / Performance / Custom.
      - Manual shows the Phase 3 slider.
      - Each preset shows a read-only preview.
      - Custom shows an editor table: 2–8 rows of numeric inputs (temp °C, duty %), "Add point" and "Remove" buttons, and client-side checks that mirror `validate_fan_curve`, with messages next to the table.
    - Preview: an SVG `viewBox="0 0 100 60"` with 20–100 °C on x and 0–100 % on y. Draw the curve as a `polyline`, circles at the points, and a vertical `line` at the current hottest EC temperature from `thermals`.
    - "Apply" (admin prompt hint) → `apply_fan_curve`. Selecting Automatic → `restore_fan_auto`.
  - Readout: `curve` mode → badge `info` "Curve: {label}".
  - Hint: "Saved curves start at boot."

- [ ] **Docs.**
  - `check-service.sh`: "twelve application methods" and a `GetFanCurves` smoke call.
  - AGENTS.md:
    - Add the two methods.
    - Replace "never enabled at boot" wording (Commands and packaging notes) with "enabled at boot via systemd preset; saved fan curves persist in `/var/lib/fwpanel/fan.json`".
    - Add the curve loop to the permitted automatic fan writes.
    - Update the `install.sh` paragraph: six `SERVICE_FILES`, and it enables/disables the unit.
    - Note the new preset file in the layout under `packaging/`.

### Execution Tracking Rules

Same as Phase 1; tag `fan-thermals-p4`. Live writes, reboots and system installs need owner approval.

### Verification

- [ ] All Rust and frontend gates pass, including the `curve.rs` and extended `fan.rs` tests.
- [ ] `bash -n packaging/install.sh packaging/stage-service.sh`; `just stage-service` produces six files; `just build-service-rpm` succeeds, and `rpm -qlp` lists the preset.
- [ ] (Owner-approved install) `systemctl is-enabled fwpanel-service` → `enabled`.
- [ ] (Owner-approved) Apply each preset → admin prompt → under `stress-ng --cpu 0 --timeout 120` the RPM rises with temperature, then falls after the load ends. The journal shows writes at most every 2 s, only on changes of ≥ 2 %. Tune the preset tables here if needed and record the final values in this file.
- [ ] (Owner-approved) Apply a custom curve, then reboot. Before logging in to the GUI, `journalctl -b -u fwpanel-service` shows the startup restore and then the curve activation. The card shows "Curve: Custom".
- [ ] (Owner-approved) Suspend/resume in curve mode → the curve resumes (the write after resume appears in the journal).
- [ ] Restore automatic → `fan.json` shows `"active":"auto"`; reboot → the fan stays in auto.
- [ ] (Owner-approved) Uninstall (`just uninstall-all`, or remove the RPM) → the unit is disabled and stopped, `ExecStopPost` restored auto, and `/var/lib/fwpanel` is left behind (documented).

### Completion Gate

The owner confirms the curves, persistence across reboot, and the install/uninstall behaviour.

### Outputs

Two methods, `curve.rs` with tests, the curve supervisor mode, a persisted config, a boot-enabled service with a preset file, and the curve editor UI.

---

## Phase Dependencies

Phase 1 → Phase 2 → Phase 3 → Phase 4, executed in order.

Phase 2 depends only on Phase 1's UI scaffolding and could be reordered after Phase 3, but sequential order avoids conflicting edits to `+page.svelte`, `types.ts`, the spec `Release` and the check-script method counts.

## Risks

- **EC resume behaviour is only medium confidence.** Phase 3 verifies it live. A wrong assumption costs at most one redundant write.
- **Fan mode is not readable.** Another tool (fw-fanctrl, `framework_tool`, ectool) can change the fan without the service knowing. Mitigated by UI wording and the startup and guard restores; not detectable.
- **Gate contention:** supervisor checks (every 2 s while not in auto) share the non-queuing gate, so a GUI read or write can occasionally get `busy`. Charge-limit already behaves this way; the next poll recovers. If it is noticeable, revisit the gate rule as a separate, owner-approved change.
- **EC sensor freeze (#69):** frozen non-zero values cannot be detected. Zero values are flagged, and an all-sensor failure triggers auto.
- **Firmware-specific constants:** the fallback warn table, the label map and the preset curves are firmware specific. They are isolated as constants, and unknown labels pass through.
- **Supervisor timeout:** a supervisor read that times out aborts the service (the existing policy). The restart path restores auto, which is the safe outcome.
- **Boot enablement:** the service now runs permanently (Phase 4). It is idle in auto mode apart from D-Bus requests.
- **Live hardware writes, reboots and system installs** all need explicit owner approval; Phases 3 and 4 cannot be fully verified without it.

## Questions for User

None.
