# Glint

**Light, tuned.**

Glint is a free, lightweight Windows tray utility for controlling display brightness
and audio volume: all monitors, all apps, one flyout. Built by **P4inz Interactive Labs**.

---

## Features (v1.0.0-alpha)

- Per-monitor brightness sliders in a tray flyout, including external monitors
  (via DDC/CI) and the laptop's internal panel (via WMI).
- Multi-monitor support with hot-plug detection: plug/unplug a monitor and the
  flyout updates automatically.
- Brightness sync: optionally move all displays together, each clamped
  independently so relative brightness differences are preserved.
- Brightness presets: save the current levels across all displays and recall
  them with one click; presets are renameable inline.
- Master volume + per-app volume mixer built into the same flyout.
- Global hotkeys for brightness and volume up/down (remappable in
  `settings.json` for this release).
- Dark, minimal UI with a cyan accent. No light theme, no clutter.
- Zero telemetry. Glint makes no network requests and collects no data, ever.

---

## Requirements

- Windows 10 or Windows 11, 64-bit.
- A display connected via a cable that supports DDC/CI for external-monitor
  brightness control (most modern monitors do; some budget/older monitors or
  certain docking-station/adapter setups don't expose it). If a monitor doesn't
  support DDC/CI, Glint shows it in the flyout with a "not supported" note instead
  of a non-functional slider. It won't crash or hang.

---

## Building from source

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```
BUILD.bat
```

This runs:

```
dotnet publish src\Glint.App\Glint.App.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

and assembles a clean output folder at `dist\Glint\` containing `Glint.exe`
(self-contained, no .NET install required on the target machine) plus the
license and notice files.

### Running

Just run `Glint.exe`. It starts minimized to the system tray, left-click the
tray icon to open the flyout, right-click for the menu (Open / Exit).

Logs are written to `%AppData%\Glint\logs\`. Settings are stored in
`%AppData%\Glint\settings.json`.

---

## Privacy

Glint collects no data, makes no network requests, and includes no telemetry,
ads, or analytics of any kind. Everything, settings, presets, logs, stays on
your PC in `%AppData%\Glint\`.

---

## Roadmap

This is a **v1.0.0-alpha** build (Session 1). Planned next:

- HDR / SDR brightness handling for HDR displays
- Time-based brightness scheduling
- Per-application brightness/volume profiles
- Start with Windows toggle
- Scroll-to-adjust on the tray icon (pending verification of platform support)

---

## License

MIT, see [LICENSE.txt](LICENSE.txt). Third-party components are listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

---

## Credits

Built by **P4inz Interactive Labs**.

---

<!-- SUPPORT-BLOCK:START -->
<div align="center">

### Support my work

I make these tools on my own and keep them free. If one helped you, you can chip in by UPI. Any amount.

<a href="https://p4inz-code.github.io/donate/"><img src="https://raw.githubusercontent.com/p4inz-code/donate/main/qr.svg" alt="UPI QR code. Scan it with any UPI app." width="200"></a>

`9321614988@jio`

On your phone? [Open the donation page](https://p4inz-code.github.io/donate/).

Outside India, or prefer a card?

<a href="https://buymeacoffee.com/p4inz"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-p4inz-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a>

</div>
<!-- SUPPORT-BLOCK:END -->

## More from P4INZ

- [Kanvaz](https://atharvapatil.tech/kanvaz/): Your references, connected.
- [BeamDrop](https://atharvapatil.tech/beamdrop/): Send files to your phone over your own Wi-Fi.
- [MINK](https://atharvapatil.tech/projects/mink/): A programming language that compiles to one native Windows .exe.
- [Project Ascent](https://atharvapatil.tech/ascent/): A climber, a rotten tower, and levels that re-roll every time you die.
- [Painz Browser](https://atharvapatil.tech/painz-browser/): A browser that keeps quiet.

All projects are on [atharvapatil.tech/work](https://atharvapatil.tech/work/), the portfolio is [atharvapatil.tech](https://atharvapatil.tech/), the code is at [github.com/p4inz-code](https://github.com/p4inz-code) and email is [atharva.patil.cg@gmail.com](mailto:atharva.patil.cg@gmail.com).
