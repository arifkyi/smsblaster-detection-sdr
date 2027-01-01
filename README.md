<p align="center">
  <img src="Telecom%20Signal%20Detection%20Banner.png" alt="smsblaster-detection-signaling" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/python-3.8%2B-blue.svg?logo=python&logoColor=white" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/shell-bash-green.svg?logo=gnubash&logoColor=white" alt="Shell: Bash">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey.svg" alt="Platform: macOS | Linux">
  <a href="https://www.youtube.com/@RifkyTheCyber"><img src="https://img.shields.io/badge/YouTube-Rifky%20The%20Cyber-red.svg" alt="YouTube: Rifky The Cyber"></a>
</p>

# smsblaster-detection-signaling

Phone-based SMS blaster / fake BTS (IMSI catcher) detection at the **signaling layer**, no heavy SDR required on the detection side.

It reads the control-plane GSMTAP that [**SCAT**](https://github.com/fgsect/scat) emits from a rooted Qualcomm phone, lets **tshark** do the LTE RRC/NAS decoding, and alerts on the fingerprints a rogue base station leaves behind: reject causes, TAC and cell-identity anomalies, 2G/3G downgrades, repeated IMSI/IMEI identity requests (harvesting), and serving-cell RSRP spikes. An optional siren hook sounds a physical alarm (TP-Link smart plug) on CRIT.

> **YouTube:** https://www.youtube.com/@RifkyTheCyber
> **Video walkthrough:** https://youtu.be/utow-YUMqOU

[![SMS Blaster Detection: Android Phone, Even on 5G NSA](https://img.youtube.com/vi/utow-YUMqOU/maxresdefault.jpg)](https://youtu.be/utow-YUMqOU)

---

## What it detects

| Signal | Severity | Notes |
|---|---|---|
| New PLMN / TAC / Cell ID / EARFCN | INFO (baseline) / WARN (new) | identity tracking |
| TAC = 0 | CRIT | reserved/invalid TAC in SIB1 |
| Low TAC (lab-like) | tag on the line | e.g. TAC 7; real macro TACs are large |
| NAS reject causes 7, 11-15 | CRIT | steering / downgrade causes |
| Repeated reject (same cause) | CRIT | sliding window counter |
| 2G / 3G redirect (Connection Release) | CRIT | classic blaster downgrade |
| Repeated IMSI / IMEI identity request | WARN then CRIT | IMSI harvesting |
| Serving RSRP spike | WARN / CRIT | fake BTS out-powering the real cell |

Every alert line is tagged with the current `EARFCN:<n>` so you can read the frequency off the screen and feed it to a direction-finding rig.

---

## Repository layout

```
smsblaster-detection-signaling/
├── smsblaster_detection_signaling.py   # the detector (reads GSMTAP via tshark)
├── siren_hook.sh                       # optional siren trigger (--alert-cmd target)
├── Tplinkcomprehensivescript.py        # TP-Link HS100/HS110 LAN control (on/off/toggle/sysinfo)
└── README.md
```

`smsblaster_siren.latch` is created automatically by the siren hook at runtime (in the same folder). It is not a source file; delete it with `--reset`.

**Pre-setup assumption:** keep all three scripts in one directory. The siren hook resolves both the TP-Link script and its latch file relative to its own location, so nothing breaks when you move the folder, as long as the three files stay together.

---

## Requirements

- A **rooted Qualcomm** phone with the diagnostic port exposed over USB
- **SCAT** running and emitting GSMTAP (default: `127.0.0.1:4729`)
- **Wireshark / tshark** 2.6+ (the detector drives tshark; it auto-finds a working one and falls back to the Wireshark.app bundle on macOS)
- **Python 3**
- (optional) a TP-Link HS100/HS110 smart plug on the LAN for the siren

The detector itself needs **no SDR**. The SDR is only for running your own test cell on the bench, or later for direction-finding.

---

## Quick start

**1. Start SCAT** (it sends GSMTAP to loopback and prints text). Your USB address and interface are device-specific:
```
sudo scat -t qc -u -a <BUS>:<DEV> -i <IFACE>
# <BUS>:<DEV>  from `lsusb`  (e.g. 020:002)
# <IFACE>      the diagnostic interface number for your phone (often 0 or 2)
# example:     sudo scat -t qc -u -a 020:002 -i 0
```

**2. Run the detector** on the loopback. macOS loopback is `lo0` (Linux is `lo`).

Plain (good for a first demo):
```
sudo python3 smsblaster_detection_signaling.py --iface lo0 \
  --tshark /Applications/Wireshark.app/Contents/MacOS/tshark
```

Recommended (tuned repeated-reject escalation):
```
sudo python3 smsblaster_detection_signaling.py --iface lo0 \
  --tshark /Applications/Wireshark.app/Contents/MacOS/tshark \
  --reject-count 2 --reject-window 300
```

With the siren (sounds on CRIT):
```
sudo python3 smsblaster_detection_signaling.py --iface lo0 \
  --tshark /Applications/Wireshark.app/Contents/MacOS/tshark \
  --reject-count 2 --reject-window 300 \
  --alert-cmd ./siren_hook.sh
```

Offline (replay a saved capture instead of live):
```
python3 smsblaster_detection_signaling.py --pcap mycapture.pcapng \
  --tshark /Applications/Wireshark.app/Contents/MacOS/tshark
```

> On macOS, pass `--tshark` explicitly. A broken `/usr/local/bin/tshark` (missing `libwireshark` dylib) is common; pointing at `/Applications/Wireshark.app/Contents/MacOS/tshark` avoids it. Under `sudo`, shell aliases do not apply, which is the other reason to pass the full path.

---

## Detection modes: first-sighting vs expected-value

The banner line `expected : (none - first-sighting mode)` tells you which identity mode is active.

### First-sighting mode (default, no `--expect-*` flags)

The detector does not know what your real cell should be. It takes the **first value it sees** for each of PLMN, TAC, Cell ID, EARFCN as the **baseline** (`[INFO]`), then flags every genuinely new value afterwards as `[WARN] ... (not seen before)`. It is cataloguing as it goes.

**When does the baseline `[INFO]` get written?** As soon as the first SIB1 carrying that field crosses the loopback, usually within a second or two of a cell being read. If the phone is idle and only **paging** is flowing (no SIB1), the baseline waits until a SIB1 appears. That is why a freshly started run can sit quiet for a moment before the four INFO lines print: it has not seen a SIB1 yet, only paging.

Note: first-sighting trusts whatever comes first. If your fake BTS is the first cell seen, it becomes the "normal" baseline and the real network gets flagged as new. For hunting a known environment, use expected-value mode.

### Expected-value mode (`--expect-*` flags)

Tell it what the cell **should** be, and anything that differs fires `[CRIT] ... MISMATCH` immediately, no baseline step:
```
sudo python3 smsblaster_detection_signaling.py --iface lo0 \
  --tshark /Applications/Wireshark.app/Contents/MacOS/tshark \
  --expect-mcc_mnc 001/01 --expect-tac 0x0007 --expect-earfcn 3000
```

> The reject / RSRP / redirect / IMSI-harvest detectors fire the same in **both** modes. The `--expect-*` flags only change how **identity** is reported (baseline-then-new vs matched-against-expected).

---

## Output format

```
timestamp   [SEVERITY]  event-type            detail ...   EARFCN:<n>
```

Example:
```
16:06:56  [WARN] new PLMN               901 [multi-PLMN SIB, 15 digits] (not seen before)  EARFCN:3000
```

- **timestamp** - the packet's capture time (HH:MM:SS, local), not when it printed.
- **SEVERITY** - `INFO` (baseline), `WARN` (notable), `CRIT` (threat).
- **event-type** - `new PLMN`, `new TAC`, `RSRP spike`, `TAU Reject`, `Identity Request`, `2G/3G Redirect`, etc.
- **detail** - the specifics; may include a value, a marker like `[SUSPICIOUS: low TAC, lab-like]`, a counter tally `[2 in 300s, 2 total]`, or a note.
- **EARFCN:\<n\>** - the current serving EARFCN, tagged on every line for direction-finding handoff.

---

## Full argument reference

| Argument | Default | What it does | Example |
|---|---|---|---|
| `--iface <if>` | (required*) | Live capture interface. macOS loopback = `lo0`, Linux = `lo`. | `--iface lo0` |
| `--pcap <file>` | (required*) | Offline mode: replay a saved capture instead of live. | `--pcap test.pcapng` |
| `--tshark <path>` | auto-detect | Path to a working tshark. Recommended on macOS. | `--tshark /Applications/Wireshark.app/Contents/MacOS/tshark` |
| `--expect-mcc_mnc <m/n>` | none | Expected PLMN; mismatch fires CRIT. | `--expect-mcc_mnc 001/01` |
| `--expect-tac <t>` | none | Expected TAC (decimal or `0xHEX`); mismatch fires CRIT. | `--expect-tac 0x0007` |
| `--expect-earfcn <n>` | none | Expected EARFCN; mismatch fires CRIT. | `--expect-earfcn 3000` |
| `--expect-eci <n>` | none | Expected Cell ID (ECI); mismatch fires CRIT. | `--expect-eci 1234567` |
| `--reject-count <n>` | 5 | Repeated rejects of one cause within the window that escalate to CRIT. | `--reject-count 2` |
| `--reject-window <s>` | 120 | Sliding window (seconds) for the repeated-reject counter. Also used for the IMSI-request counter. | `--reject-window 300` |
| `--rsrp-jump <dB>` | 15 | Serving-RSRP jump vs recent average that flags WARN; CRIT at 1.5x. | `--rsrp-jump 20` |
| `--no-rsrp` | off | Disable RSRP (MeasurementReport) power detection entirely. | `--no-rsrp` |
| `--tac-min <n>` | 100 | TAC below this is tagged lab-like/suspicious (TAC 0 is always CRIT). | `--tac-min 100` |
| `--imsi-count <n>` | 2 | Repeated IMSI/IMEI identity requests within the window that escalate to CRIT. | `--imsi-count 3` |
| `--alert-cmd <path>` | none | Command run on every WARN/CRIT (the siren hook). | `--alert-cmd ./siren_hook.sh` |
| `--debug` | off | Print the tshark command and its stderr. | `--debug` |
| `--print-cmd` | off | Print the tshark command it would run, then exit. | `--print-cmd` |

*`--iface` and `--pcap` are mutually exclusive; exactly one is required.

### Tuning notes

- **Bench demo:** `--reject-count 2 --imsi-count 2` makes the siren trip readily on repeated events. Good for showing the alarm on camera.
- **Field hunting:** raise `--reject-count` (e.g. 5+). Cause 10 (implicitly detached) is common on healthy networks, so a low count will cry wolf.
- **RSRP:** the value comes from the RRC MeasurementReport serving cell, quantized to 1 dB. It only flows when the phone is in a connected state long enough for the network to configure measurements.

---

## Siren hook (`siren_hook.sh`)

Optional physical alarm via a TP-Link HS100/HS110 smart plug on the LAN (local port 9999, no cloud dependency). The detector fires it fire-and-forget on WARN/CRIT; a dead or unplugged siren never stalls detection.

**Behavior:**
- Gates to **CRIT** by default (set `SIREN_ON=WARN` to also fire on WARN).
- Sends an explicit **ON**, never toggle (idempotent, so repeats are harmless).
- **Latches:** sounds once per episode, then holds until you `--reset`. This is deliberate, so a transient blaster that leaves does not auto-silence the alarm.

**Arm it:**
```
--alert-cmd ./siren_hook.sh
```

**Silence / acknowledge after an event** (use `sudo` because the detector ran under sudo, so the latch is root-owned):
```
sudo ./siren_hook.sh --reset
```

**Manual plug control** (test the plug independent of the hook):
```
python3 Tplinkcomprehensivescript.py <PLUG_IP> 1   # ON
python3 Tplinkcomprehensivescript.py <PLUG_IP> 0   # OFF
python3 Tplinkcomprehensivescript.py <PLUG_IP> 2   # TOGGLE
python3 Tplinkcomprehensivescript.py <PLUG_IP> 3   # GET_SYSINFO
```

**Config (env vars or edit the top of the hook):**

| Variable | Default | Notes |
|---|---|---|
| `SIREN_IP` | `192.168.1.3` | Plug IP on the LAN. |
| `TPLINK` | same dir as the hook | Path to `Tplinkcomprehensivescript.py`. |
| `SIREN_ON` | `CRIT` | `CRIT` or `WARN`. |
| `SIREN_LATCH` | same dir as the hook | Latch file path. |

**Path handling (important under sudo):** the detector runs as root, and root's `$HOME` is `/var/root`, not yours. So the hook resolves both the TP-Link script and the latch **relative to its own directory** (`SCRIPT_DIR`), which works the same with or without sudo. Keep the three scripts together and it just works. If you ever move the TP-Link script elsewhere, set `TPLINK` to an absolute path (a commented example line is kept in the hook for reference).

> If you set `TPLINK` as a shell env var, note that plain `export TPLINK=...` does **not** survive `sudo` (sudo resets the environment). Either pass it inline, `sudo TPLINK=/abs/path python3 ...`, or rely on the same-directory default.

---

## Limitations and false positives

Read this before trusting an alert. The tool surfaces signals; correlating them is still your job.

- **Reject causes 14/15 are not unique to blasters.** A legitimate network rejects an unprovisioned or roaming-denied SIM (e.g. a foreign test eSIM) with the same causes. What makes it a blaster signal is the company it keeps: a reject on a new, unexpected cell, or alongside a 2G/3G downgrade.
- **A single IMSI request can be legitimate** (genuine first attach, expired GUTI, roaming). The *repeated* request, especially with no authentication following, is the harvesting signal.
- **A low TAC is suggestive, not proof.** It tags the line; it does not escalate on its own.
- **RSRP is serving-cell, 1 dB buckets, event-driven.** It reflects what the phone is camped on, sampled in bursts, not a continuous precise measurement.
- **Correlation is the real verdict.** A rogue cell usually shows several of these at once (low TAC + reject + IMSI request + RSRP spike on the same new cell). Reading them together is stronger than any single line. (Multi-signal correlation is on the roadmap.)

---

## Roadmap

- NAS + RRC null-cipher (EEA0) detection
- Reject-plus-new-cell correlation into a single verdict
- SIB6/7 reselection-priority downgrade detection
- Incomplete-SIB detection
- DF-target callout block + captured-IMSI display (masked)
- EARFCN to MHz conversion (3GPP band table) for direct DF tuning

---

## Disclaimer

For research and defensive detection only. Running your own test cell (fake BTS) transmits on licensed spectrum and is regulated. Do it cabled/attenuated or in a shielded environment, on a test PLMN with your own SIMs. You are responsible for complying with local law.

---

## License

MIT. Add a `LICENSE` file to the repo for the badge above to link to.

---

## Support

If this is useful to you, you can support the work:

**[☕ Support on Ko-fi](https://ko-fi.com/rifkythecyber)**

Or scan the QR code below:

<img src="https://github.com/user-attachments/assets/a6529b25-06eb-4072-9077-6682aad0807a" alt="Donate" width="200">

**YouTube:** https://www.youtube.com/@RifkyTheCyber
