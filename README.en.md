[Türkçe](README.md) | English

<div class="sag">
    <th><img alt="GitHub License" src="https://img.shields.io/github/license/suleymangunel/SIMan?style=plastic&label=License"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Language-C Sharp-red?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/OS-Windows Mobile-black?style=plastic"></th>
</div>

# SIMan

I wrote SIMan in 2007 to manage SIM card contacts on Windows Mobile phones. It reads the contacts on the SIM and on the
phone, copies them in either direction, and backs up the SIM's phonebook to a plain text file.

## What it does

- **Reads both phonebooks.** You can look at the SIM, the phone, or both on the same screen.
- **Copies between SIM and phone.** Either the contacts you tick or all of them at once. When copying to the SIM, I
  shorten names to the length the card supports.
- **Deletes contacts** you tick, from the SIM or from the phone.
- **Backs up and restores the SIM.** The backup goes to `\rehber.txt` on the phone ("rehber" is Turkish for phonebook).
  It's just a name on one line and the number on the next, so you can open and edit it anywhere.
- **Shows what the card can hold:** phonebook size, how much of it is used, the longest name and number it accepts, and
  its SMS storage.

**Be careful with restore:** it doesn't add to what's on the SIM. It writes over the card's entries starting from the
first one, then clears the rest. Take a backup first.

## Screens

SIMan running in the Windows Mobile emulator. I used a stand-in for the SIM card, and the contacts are made up.

| SIM contacts | SIM and phone | Copy menu | Card capacity | About |
|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/screens/sim.png" alt="Contacts stored on the SIM" width="176"> | <img src="docs/screens/sim-and-phone.png" alt="SIM and phone contacts on the same screen" width="176"> | <img src="docs/screens/copy-menu.png" alt="Menu for copying between SIM and phone" width="176"> | <img src="docs/screens/capacity.png" alt="Phonebook size, name and number limits, SMS storage" width="176"> | <img src="docs/screens/about.png" alt="The About screen: Süleyman Günel and a disclaimer" width="176"> |

## How I built it

It's C# on .NET Compact Framework 2.0, for Windows Mobile Smartphone. .NET had no ready-made way to reach the SIM
phonebook, so I call the SIM Manager functions in `cellcore.dll` directly through P/Invoke. Phone contacts go through
Microsoft's PocketOutlook library. The menus are in Turkish.

| Path | What's in it |
|---|---|
| [`SIMan/SIMan/SIM.cs`](SIMan/SIMan/SIM.cs) | The wrapper around the native SIM functions |
| [`SIMan/SIMan/Form1.cs`](SIMan/SIMan/Form1.cs) | The screen and everything it does |
| [`SIMan/SIManInstaller`](SIMan/SIManInstaller) | Installs it from a PC through ActiveSync |
| [`SIMan/SIManSETUP`](SIMan/SIManSETUP) | The CAB package for the phone |

If you want to talk to a SIM card from .NET Compact Framework, start with `SIM.cs`. It's short, and you can take it as it
is.

## Licence

MIT. Use it however you like, the details are in [`LICENSE`](LICENSE).

I'm Süleyman Günel. If you're curious about my other handheld work from the Windows Mobile days, have a look at
[OnlineBillingMobileClient](https://github.com/suleymangunel/OnlineBillingMobileClient).
