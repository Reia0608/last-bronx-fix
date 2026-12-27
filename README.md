# Last Bronx (PC, 1998) – unofficial fix and training patch

Makes the PC version of Last Bronx run properly on modern Windows, and adds controller support, an in-game command list, a full training mode and online play.

It is a single file, `winmm.dll`, that you put next to the game. It changes the game in memory only; `LB.EXE` itself is not modified.

**You need your own copy of the game. No game files are included.**

## Installation

1. Install the game in a normal folder, for example `C:\Games\Last Bronx`. Avoid `C:\Program Files`: Windows restricts saving there, so your settings and combos may get lost.
2. Download the latest version from the **Releases** page of this repository.
3. Copy `winmm.dll` into the folder that contains `LB.EXE`. Don't rename it, and don't put it in a Windows system folder.
4. Insert the game CD or mount your disc image.
5. Start `LB.EXE`. If Windows offers to install DirectPlay, accept. You can also turn it on under **Turn Windows features on or off > Legacy Components > DirectPlay**.

You only need the DLL. Settings files and the `Local Combos` and `Guest Combos` folders are created automatically.

**Good to know**

- It only supports the version of `LB.EXE` that is 18,253,824 bytes in size. With other versions, most features won't work.
- On the first start it sets recommended display settings and a new controller layout, once. You can change both in the game afterwards.
- **To update:** close the game and replace `winmm.dll` with the new one.
- **To uninstall:** delete `winmm.dll`. Display and controller settings stay as they are.

### Antivirus warnings

Some scanners may flag the file. It uses the name of a Windows file so that the game loads it, and it patches the game in memory. Malware can use the same techniques, so automatic scanners sometimes react to them. If you're unsure, check the file on [VirusTotal](https://www.virustotal.com) before using it.

## Quick key overview

| Key | Function |
|---|---|
| F2, or hold Punch + press Start | Command list |
| F6, or hold Kick + press Start | Free Training menu (in Training mode); suggest online training (in an online match) |
| F7 / F8 | Music volume down / up |
| F10 / F11 | Effects volume down / up |
| Start, ESC or Select | Skip the opening movie |

## Fixes

**Crashes and freezes**
- Crash around the opening movie on modern Windows
- Crash when pressing ESC or Select during a movie

**Display**
- The desktop or taskbar no longer shows through when the title screen appears
- The game no longer minimizes around movies
- No more split-second white flashes in menus, credits and fights

**Speed**
- Fights no longer run too fast
- CD music no longer stalls the game, for example when pausing

**Controls**
- Start now skips the opening movie
- Key Settings no longer shows the false "You can't assign two function to the same button/key" message for Player 2, and catches real duplicates
- A controller that is missing at startup no longer resets that player to Keyboard for good
- The guest in an online match can use the normal Player 1 controls

**Training**
- The input row in combo training no longer drops punches and kicks pressed in a steady rhythm

## Features

### Display and sound
- Picture scaled to your monitor in 4:3 with sharp pixels, without changing the screen mode. Alt+Tab works.
- To turn scaling off, set `Scale=0` under `[Display]` in `lb_display.ini` next to `LB.EXE`. Create the file if it isn't there.
- Separate music and effects volume, saved automatically

### Controllers and arcade sticks
- Support for Xbox (XInput) and DirectInput controllers and sticks. D-pad and left stick both work.
- The first device to press a button becomes Joystick 1, the next one Joystick 2.
- Controllers can be plugged in and out while playing. Until a missing one returns, that player uses the keyboard.
- New default layout, which you can change in Key Settings (F5):

| Button | Action |
|---|---|
| A / Cross, B / Circle | Guard |
| X / Square | Punch |
| Y / Triangle | Kick |
| LB / L1 | P+K |
| RB / R1 | P+K+G |
| LT / L2 | P+G |
| RT / R2 | K+G |
| Start | Start |
| Back / Select | ESC |

### Command list (F2)
- Move lists for all 9 characters, including Red Eye, plus a Secrets page and character profiles
- Inputs shown with the game's own button and arrow symbols
- Portraits and team logos, read from your own game files
- Pauses the fight offline. Online the match keeps running, and your opponent sees a notice.
- **Controls:** Up/Down scroll, Left/Right change category, Guard next character, Guard + Left/Right previous/next character, Punch profile, Kick/F2/ESC close

### Free Training (F6 in Training mode)
Turns combo training into open practice: no attempts or fail timer, life refills, and Start resets positions. You can train on the Player 1 or Player 2 side. Settings are remembered, and you can switch Free Training off to get the original combo training back.

**Dummy**

| Setting | Options |
|---|---|
| Dummy | P2 controls, CPU, Stand, Crouch, Neutral / Back / Forward jump, Run, Forward dash, Backdash, Combat roll, Low backdash, Low forward dash, Move from list, Record, Playback |
| CPU level | 1 to 9 |
| Block | No block, Block all, First attack only, After first attack, Whole string |
| After block | None, Crouch, Neutral jump, dashes, Throw, Combat roll, Taunt, Move from list, Dash + throw, 2x dash + throw |
| After hit | None, Neutral jump, dashes, Combat roll, Move from list |
| Throw break | ON / OFF |
| Wake-up | First roll, second roll, then rising kick (middle or low) or quick get-up |

**On-screen information**
- **Input display:** shows every input
- **Height info:** HIGH, MID, LOW, GROUND, THROW, BREAK and UNBREAKABLE
- **Damage info:** last hit, combo damage and combo hits
- **Frame data:** startup, active frames, recovery, block stun, advantage on hit and on block, and counter hits
- **Hit and hurt boxes:** the game's real collision spheres for either or both players

**Other tools**
- **Combo maker:** build and name your own combos from the move list and show one on screen while you practise. They are saved in `Local Combos`. To use combos from other players, put their files in `Guest Combos`.
- **Change characters:** go back to character select and straight into the next training fight

### Online play
- Direct connection over the internet by exchanging a code. No VPN needed.
- Opens the router port automatically where possible (UPnP)
- Encrypted connection
- Built to stay at full speed at higher ping, where the original game slows down
- Less input delay for the host than in the original game
- Ping, input delay and a connection rating on the character select screen
- Online training: suggest it with F6 during a match. It starts if the other player agrees. Each player chooses their own on-screen information.

**How to connect**

1. Both players need the same version of `winmm.dll`.
2. In the game's network menu, choose **Last Bronx Online (Internet P2P)**.
3. The host sends their code to the guest. Codes are copied automatically, and Ctrl+C copies them again.
4. The guest pastes the code in. If the guest gets a reply code, they send it back to the host.

Some networks may not be able to connect. The connection is direct, so **your opponent can see your IP address**. Only share codes with people you're happy to play with.

## Not fully tested yet

- PlayStation controllers, and arcade sticks in XInput mode
- Ending movies in arcade mode
- 8-bit colour mode together with the scaled picture
- Some training options on the Player 2 side, and online training functions started by the guest

Bug reports are welcome.

## Community

Find opponents, report bugs and share combos on Discord: [https://discord.gg/RUeqNS5NPn]

## License and disclaimer

Free for personal, non-commercial use. Please link to this page instead of re-uploading the file. Provided as is, without any warranty; use at your own risk.

Unofficial fan project, not affiliated with or endorsed by SEGA. Last Bronx and all related names belong to their respective owners. No game files are included. You need your own copy of the game.
