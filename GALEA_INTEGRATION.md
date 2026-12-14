# IMMERSE Galea task release

Release `2026-12-14.3` was deployed from `0968a6b`. It includes the [single-target SSVEP block task](02_SSVEP_block/README.md), upstream commit `daa3b41`, and Yiran’s Galea UDP and LSL integration from `0ac143b`. The original four experiments remain available in the lab launchers.

## Start the shared release

1. Sign in to your Windows account and open `C:\Users\Public\Documents\GaleaPilot\Launchers`.
2. Run **Check Environment.cmd**, then **Open My Task Workspace.cmd**. The launcher creates a copy in your Documents folder under `GaleaPilot\Task Releases\2026-12-14.3\EEG-benchmark`. Older release folders remain available.
3. Use **SSVEP Block Practice.cmd** for the four-trial rehearsal and **SSVEP Block Main.cmd** for the 32-trial run. **SSVEP Main.cmd** opens the four-target experiment.

The lab PC’s `Galea-Experiment-Guide.html` in the public GaleaPilot folder covers power, Wi-Fi, electrode contact, recording, and troubleshooting. The release manifest and code-only Git bundle are available through **Shared Task Release** in the same folder.

## Physical monitor check

Both SSVEP tasks, Face/N170, and Flanker default to a **69.73 cm active screen width** and a **60 cm eye-to-screen distance** on the primary Dell U3225QE. EOEC draws its instructions in pixels. Use `--display-width-cm` and `--viewing-distance-cm` for a different measured setup. Varjo Workspace requires its own geometry measurement.

The Windows desktop was **3840 × 2160 at 150% scaling**. The fullscreen PsychoPy window and framebuffer were **2560 × 1440**. Degree conversion uses the width of that fullscreen task grid.

| Width configured in the preview | Ruler reading across the circle | Angle at 60 cm |
| --- | --- | --- |
| 55 cm | About 8.0 cm | About 7.6° |
| 69.731 cm | About 6.29 cm | About 6.0° |

The check used the static center stimulus with the same PsychoPy circle and window setup as SSVEP Block. The corrected preview rendered 230 pixels across in the PsychoPy framebuffer. The result verifies center size on this monitor. Peripheral angles and physical stimulus timing were outside the check.

## Record EEG and verify markers

1. In the original Galea GUI, start the **Marker** widget receiver at `127.0.0.1:12340`. Confirm it shows **Stop Receiver** and begin the EEG recording before the first trial.
2. Run a main launcher to send UDP and LSL markers. Practice sends neither. For XDF, select both the Galea EEG stream and `GaleaPsychoPyMarkers` in LabRecorder before starting trials.
3. Compare the recording’s nonzero marker values with the task events in order. A completed Block Main run has 32 events using codes 12, 15, 20, and 1 for static. If a trial is interrupted, an onset may be present in EEG before the task saves a completed row.

The local block dry run matched all 32 events across UDP, LSL, and the task table. The 27 existing unit tests and nine launcher design checks passed for the deployed monitor settings. A live EEG recording with the new block task remains to be verified.
