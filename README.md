# Space Probe Survival Simulator

Launch from Earth, choose one of nine destinations, and follow a space probe through warp transit and a close approach. The cockpit tracks distance, hull integrity, and separate clocks for the probe and Earth.

[Launch the simulator on GitHub Pages](https://yassinecherbib.github.io/eya-space-project/)

## What to try

| Destination | What to watch |
| --- | --- |
| **M87\*** | Compare the two clocks as the probe approaches the black hole. |
| **Magnetar** | Watch for signal interference and hull damage during the approach. |
| **Wormhole** | Travel through an animated tunnel and emerge near Andromeda. |
| **White hole** | Press and hold the approach control to push against the simulated repulsion. |
| **Kepler-452b** | Reach the arrival screen and inspect the planet profile. |

Choose **Launch Mission** to open the destination selector. After a successful approach, use **Return to Earth** to choose another target. If the probe loses its signal, use **Reboot System** to restart.

## Run locally

Open [`index.html`](index.html) in a modern browser. The simulator uses vanilla JavaScript, Canvas 2D, and Web Audio. Launching a mission also starts the synthesized cockpit audio. There is no install or build step.

## How it is built

A single HTML file contains the destination definitions, mission state machine, heads-up display, canvas effects, and audio. Each destination supplies its own distance, visual treatment, and approach behavior. The simulator combines astronomy-inspired scenarios with speculative destinations and simplified physics designed for play.

[Simulator source](index.html) · [Original implementation plan](space-probe-implementation-plan.md) · [Expanded destination plan](space-probe-new-objects-plan.md)
