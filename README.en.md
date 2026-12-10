# X-IT Mouse

[Français](README.md) · **English** · [Español](README.es.md) · [Deutsch](README.de.md)

**Free, portable mouse remapping for Windows — per physical mouse, no account, no telemetry, ~4 MB.**

X-IT Mouse tells your mice apart: each *physical* mouse (via Raw Input) gets its own button mapping, its own profiles per application, an actions ring, gestures, a HyperShift layer, and a full macro editor (simple key, combo, press down, hold — fixed duration or *until you release the button* —, release, click, delay, text, repeat/auto-fire). No installer, no sign-up, no cloud: unzip, run, delete the folder to uninstall.

![Buttons screen — G502 X Plus](images/boutons-g502.png)
![Macro editor](images/editeur-macros.png)

---

## Why this one?

- **4 MB**, portable: a single exe, no installer, no service.
- **No account, no telemetry, no network connection.** The configuration is a local file, on your machine.
- **Profiles per application AND per mouse**, with automatic switching based on the active program.
- **Deep macros**: simple key, combo, press down, hold (fixed duration or until you release the button), release, click, delay, typed text, haptic vibration; repeat modes (once, N times, while held, toggle) and a Test button.
- **Actions ring** (with folders and programs), **gestures** in 5 directions, **HyperShift layer**.
- Dark interface (currently in French), with a clickable photo of the mouse: click a name and the button lights up; click the button and the name gets selected.

## Download

See the **Releases**: unzip `X-IT-Mouse-1.02.zip`, run `IxItMouse.exe`. The README file inside the archive covers everything, including the warnings below.

## Requirements and known limits (the honest list)

- **Windows 10/11 64-bit** only.
- Basic remapping: any mouse. **Full diverting** of the special buttons (Back, Forward, Gestures, ring): a Logitech **HID++** mouse on a Bolt or Lightspeed receiver. Developed and tested on **MX Master 4** and **G502 X Plus**; other HID++ models may work, with no guarantee.
- Virtual gamepad: the **ViGEmBus** driver is required (separate).
- The exe is **not signed**: SmartScreen will warn on first launch ("More info" → "Run anyway"). Keyboard/mouse hook tools sometimes attract antivirus attention — that is the normal mechanism of remapping.
- Some games ban macros and auto-fire: use at your own risk in competitive play.
- Memory usage measured on the author's machine: about 180 MB while running.

## Roadmap (short)

- Prove more HID++ models as feedback comes in.
- English translation of the interface (the tool is French first).
- Fixes as bugs are reported.

## Bugs and ideas

Open an **issue** on this repository: mouse model, receiver, Windows version, and what you expected versus what happened.

## License

**Free** software. The archive may be redistributed **intact** (unmodified). Provided **without any warranty**, as is. The source code is not published.

*X-IT Mouse is not a Logitech product and is not affiliated with Logitech.*
