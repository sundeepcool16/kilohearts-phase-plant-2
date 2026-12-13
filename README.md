<h1 align="center">Kilohearts Phase Plant 2 - Modular Synth Plugin on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-6f42c1?style=flat" alt="Release 2026"></p>

<p align="center"><i>Kilohearts Phase Plant 2 - modular synthesis, sound design, patchable workspace, VST plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Kilohearts Phase Plant 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://sundeepcool16.github.io/kilohearts-phase-plant-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A modular synthesis plugin where oscillators, modulators, and effects connect in one patchable workspace.
* You build custom instruments and sounds by dragging generators and modulators onto the canvas.
* After you finish patching, the plugin saves with your project and renders audio inside your DAW.

## First 3 clicks

1. Click the **+** button in an empty lane to add an Oscillator, then drag its output to the Audio Out module.
2. Click a modulator slot (LFO, Envelope, or Random) and drag its cable onto a parameter knob to assign it.
3. Click the **Effects** tab, drag a filter or reverb module into the chain, then press **Space** to preview with your MIDI keyboard.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New patch |
| Ctrl+S | Save patch |
| Ctrl+O | Open patch |
| Ctrl+Z | Undo last edit |
| Ctrl+Shift+Z | Redo last edit |
| Space | Toggle preview / play |
| Ctrl+D | Duplicate selected module |
| Delete | Remove selected module or cable |
| Ctrl+E | Toggle effects lane |
| Tab | Cycle focus between modules |

## Next steps

* **Build a wavetable patch** - load a wavetable into an Oscillator and modulate its position with an LFO.
* **Set up modulation routing** - stack multiple modulators on one parameter and adjust the amount ring on the knob.
* **Save a preset bundle** - export your patch as a preset so it loads with the same modules and cable routing next time.

## FAQ

### Can I route one modulator to several parameters at once?
Yes. Drag the modulator's cable output onto each target knob; every connection keeps its own amount and polarity.

### Does Phase Plant 2 run as a standalone app or only inside a DAW?
It loads as a VST3 or CLAP plugin inside your DAW, so patching, modulation, and rendering happen on the host's timeline.
​
### How do I keep a patch from clipping when I add more modules?
Watch the output meter on the Audio Out module and trim each oscillator's level knob before the signal reaches the effects chain.

## Notes

Phase Plant is a trademark of Kilohearts AB. This page is an independent quick-start reference and is not affiliated with or endorsed by Kilohearts. Feature names and shortcuts may change between plugin versions.

<!-- m:9267fd802c -->

