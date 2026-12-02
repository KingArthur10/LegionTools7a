# Hardware notes

Findings about the Legion 7a / Strix Halo under Fedora: sysfs paths, driver
behaviour, kernel-version quirks. Record the kernel version alongside each note.

<!-- Example:
## Platform profile (kernel 7.2.8)
`/sys/firmware/acpi/platform_profile_choices` → `low-power balanced performance`
-->

## Battery charge thresholds (kernel 7.2.8, BIOS UACN26WW, 2026-10-03)

**No arbitrary percentage threshold exists in firmware.** Checked the decompiled
DSDT + 33 SSDTs and the decoded WMI BMOF:

- `BAT0/charge_types` (`Fast` / `Standard` / `Long_Life`) is the only kernel
  interface; there is no `charge_control_end_threshold`. Writing needs root.
- ideapad `SBMC` sets single EC bits: `BTSM` (conservation, args 3/5), `QCHO`
  (rapid charge, 7/8), `CDMB` (0/1), `ESMC` (9/0x10). The ~80% cap lives in EC
  firmware; no ACPI field holds it.
- `LENOVO_OTHER_METHOD` (WMI `DC2A8805…`) battery features `0x03010001` → EC bit
  `EACS`, `0x03010002` → EC bit `ETCS`; both are 0/1 only. Their exact meaning
  is undocumented (kernel patch author: "sets a charge threshold of 80% and lowers
  the charge speed a bit").
- `LENOVO_REPORT_DBDC_DATA` (`129108C7…`) has a read-only "charge threshold 0–100"
  array paired with current/power limits. It looks like a discharge power table,
  not a stop threshold.
- UPower 1.91.4 reports `ChargeThresholdSupported=true` (maps to `Long_Life`),
  currently disabled. KDE's "battery protection" toggle drives it.
- Tools used: `iasl` (acpica-tools), `bmf2mof` from github.com/pali/bmfdec.
- **Hold test (verified):** `Long_Life` above 80% stops charging but does not
  discharge. At 83% on AC, power went 34 W → 0 W in ~75 s and capacity/energy
  stayed flat for 10 min. This is what `tools/battery-threshold` `hold` relies on.

## IR camera / face unlock (kernel 7.2.8, 2026-10-04)

- The integrated camera (USB `30c9:011c`) has two UVC functions: RGB on
  `video0`/`video1`, IR on `video2`/`video3`. The IR stream is 640×360 8-bit
  greyscale (`GREY`, UVC GUID for D3DFMT_L8).
- Stable IR path: `/dev/v4l/by-path/pci-0000:c3:00.4-usb-0:1:1.2-video-index0`
  (the `by-id` name embeds the camera serial; don't commit it).
- The IR emitter works without `linux-enable-ir-emitter` (its `configure` reports
  "emitter is already working"). Frames alternate emitter on/off: mean brightness
  ~45 lit vs ~6 unlit, so a single grabbed frame can look black.
- dlib 20.0.1 (CPU, OpenBLAS) on this machine: CNN face detection ~0.95 s per
  frame; Howdy end-to-end match ~0.8 s.
- polkit 127 runs `polkit-agent-helper-1` setuid, but for an unconfined user it
  stays in `unconfined_t`, so Howdy needs no SELinux policy changes.

## GPU power and clock limits (kernel 7.3.4, BIOS UACN26WW, 2026-12-01)

- **hwmon `power1_input` exists on two devices; they measure different things.**
  `BAT0` `power1_input` is battery charge/discharge power (~18 W while charging
  at 63% on AC), not CPU power. `amdgpu` `power1_input` (label `PPT`) is the
  whole APU package (CPU + GPU + SoC), not the GPU alone. Look up hwmon devices
  by `name`, never by `hwmonN` number.
- **Under full GPU load the iGPU is clock-limited, not power-limited.** During
  `llama-server` inference: `gpu_busy_percent` 98%, sclk 2894 MHz of 2900 MHz
  max, PPT plateau ~105 W, edge temp ~65 °C.
- `pp_od_clk_voltage` exists, but `OD_RANGE` caps `SCLK` at 600–2900 MHz (= the
  stock maximum), so overdrive offers no headroom above stock.
  `ppfeaturemask=0xfff7bfff`.
- Memory clock was already at its top state (`pp_dpm_mclk` 1000 MHz); `fclk`
  was at 1850 of 2000 MHz.
- In platform profile `performance` (both `amd-pmf` and `lenovo-wmi-gamezone`)
  PPT reaches ~105 W, though the `lenovo-wmi-other` attributes read SPL 55 /
  sPPT 70 / fPPT 81 W. So `performance` probably uses EC-internal limits and the
  attributes apply only in `custom` (unverified). Raising them, or using
  `max-power`, should only matter for combined CPU + GPU loads.
