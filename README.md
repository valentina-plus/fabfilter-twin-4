<h1 align="center">Fabfilter Twin 4 - Dual-Oscillator Synthesizer Plugin on Windows 10/11</h1>

<p align="center"><i>Fabfilter Twin 4 is a software synthesizer that runs inside a digital audio workstation on Windows. It combines two oscillators, two filter engines and a drag-and-drop modulation system in a single window. Producers and sound designers reach for it when they want to build leads, basses, pads and percussion from scratch rather than scrolling through presets.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Twin 4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://valentina-plus.github.io/fabfilter-twin-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Twin 4

Fabfilter Twin 4 is a twin-oscillator synthesizer plugin made by Fabfilter, a company known for its mixing and creative effect plugins. What separates it from many stock synths is the combination of analog-style and wavetable waveform sources in the same oscillator section, two independent filter engines, and a modulation system where you simply drag a source onto a target control. The interface is built around a single resizable window, so routing and modulation are visible at the same time rather than hidden in separate tabs.

The plugin was designed for people producing electronic music and designing sound inside a host application such as a DAW. On Windows it installs as a VST, VST3, AAX or CLAP plugin and appears in the host's plugin browser the next time the host scans its folders. It does not run as a standalone program, so it sits alongside your sequencer, mixer, effects and sample libraries as one instrument in the project. Patch files and presets are stored on disk and can be shared between projects and machines.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core, SSE2 support | Quad-core or better for dense patches |
| RAM | 4 GB | 8 GB or more |
| GPU | Any DirectX 9 capable adapter | Modern discrete or integrated GPU |
| Storage | 200 MB free for plugin and presets | SSD with room for preset libraries |
| Plugin host | A DAW supporting VST3, VST2, AAX or CLAP | 64-bit host with VST3 and CLAP support |

## What It Does

* Generates audio from two oscillators that can each load analog-style waveforms or wavetables.
* Routes each oscillator independently through one of two filter engines, or through both in series.
* Applies modulation by dragging a source such as an LFO or envelope directly onto a knob or slider.
* Shapes amplitude and filter movement with dedicated envelopes and low-frequency oscillators.
* Saves the full patch, including modulation routing, as a preset file you can recall later.
* Scales its window to fit different screen sizes and display setups inside the host.
* Exposes every control to the host for automation, so movements can be recorded and edited in the DAW.

## Why It's Useful

A lot of synths bury their modulation behind menus, which makes it hard to hear what a change will do before you commit to it. Twin 4 lets you drag an LFO onto a cutoff knob and see the connection drawn on screen, so you can build a moving bass line or a breathing pad in a few gestures instead of a chain of submenus. That matters when you are sketching ideas quickly and do not want to lose the musical thought while hunting for a routing page.

The two filter engines with per-oscillator routing are useful when one sound needs two different characters at once. You can send a bright wavetable layer through a resonant filter and a warmer analog layer through a gentler one, then blend them. Doing that with separate synths and a mixer channel costs more tracks and more setup time.

Because Twin 4 runs inside the DAW and stores patches as ordinary files, it fits into an existing project rather than replacing it. You can drop it on a MIDI track, automate its cutoff from the arrangement, and save the preset with the song. Moving a project to another machine is a matter of copying the preset folder along with the session.

## Getting Started

1. Run the installer and choose the plugin formats your DAW supports, typically VST3 and CLAP on a modern Windows setup.
2. Open your DAW and trigger a plugin rescan so the new instrument appears in the browser.
3. Add Fabfilter Twin 4 to a new MIDI or instrument track and play a few notes to confirm audio comes out.
4. Load a factory preset from the preset browser to hear the range of the synth before building from an init patch.
5. Drag an LFO from the modulation section onto the filter cutoff knob, then play again to hear the movement.

## Common Tasks

**Build a moving bass patch.** Start from an init patch, set both oscillators to a saw wave, tune the second oscillator down an octave, then drag an envelope onto the filter cutoff and shorten the decay until the note pulses.

**Layer a wavetable over an analog oscillator.** Switch oscillator one to a wavetable source, leave oscillator two on an analog waveform, and route each through a different filter engine so the two layers keep separate tone.

**Automate a filter sweep in the arrangement.** Right-click the cutoff knob and choose the host automation option, then draw a curve on the automation lane in your DAW to sweep the filter across a section.

**Save and share a patch.** Open the preset menu, choose Save As, give the patch a name, and store it in a folder you can copy to another machine or send to a collaborator.

## FAQ

### Can Twin 4 run without a DAW?
No. It is a plugin and needs a host application that supports VST, VST3, AAX or CLAP to load it and provide MIDI input and audio output.

### Does Twin 4 support MPE or polyphonic aftertouch?
Twin 4 responds to standard MIDI velocity and modulation, and its modulation system can be driven by host automation and MIDI controllers mapped inside the DAW.

### Where are my Twin 4 presets stored?
Presets are saved as files in the location you choose when saving, and the factory library lives in the shared Fabfilter preset folder on your system drive.

### Can I use Twin 4 in more than one project at once?
Yes. The plugin can be loaded on multiple tracks and in multiple open projects, subject to your CPU and the limits of your DAW.

## Notes

Fabfilter Twin 4 is a commercial plugin developed by Fabfilter. Windows, VST, VST3, AAX and CLAP are trademarks of their respective owners. Refer to the vendor's official documentation for licensing terms and the current list of supported hosts.