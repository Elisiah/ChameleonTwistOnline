# CT-Online

Chameleon Twist Online is a modification to the Chameleon Twist Recomp by @Rainchus.
The system includes:
- a modified rom of my creation which allows online games to handle expected interactions
- an online packet format designed to keep bandwidth low [Write-up coming soon]
- peer-to-peer hosted lobbies through Epic Online Services API

## Requirements
- Windows 10 or 11 (64-bit)
- Your own Chameleon Twist JP ROM: .z64, .v64 and .n64 all work.
  The ROM is not included.

## Setup
1. Download `CTNet_v0.3.1.zip` from Releases and extract it anywhere.
2. Double-click `PLAY.bat`.
   - The first time, it may install the Microsoft Visual C++ runtime.
     Windows will ask for permission: press Yes.
3. In the launcher, click Select ROM and choose your Japanese Chameleon Twist ROM.
   The game patches it to the multiplayer version by itself.
   You only have to do this once.
4. Start the game.

## Playing online
Press Escape to open the menu, then go to the Lobby tab.

- **Nickname:** letters, numbers and spaces, up to 12 characters.
- **Look / Colour:** select a costume to be viewed as online.
- **Hosting:** press Create new lobby, then send your friend the join code
  (code hidden by default).
- **Joining:** type the friend's code in to join their lobby.

### Modes
- **Co-op:** play through the main game together with collision on [In testing]
- **Battle:** currently relaunches both player's recompilations to simulate one player "owning the console" - may be hard to leave and go back to a normal lobby
- **Race:** click Race to set up the lobby, then when everyone is in you may "Start Race"
  Race mode handles up to 16 players, all playing their own world where the visuals of other runners can be seen on screen.

## Troubleshooting
- If the game crashes, send `ctnet_eos.log`, `ctnet_eos.prev.log` and
  `ctnet_crashes.log` from the game folder to my discord or make an *issue*.
- Everyone needs the same version so make sure your version is the same, current name *v0.3.1*.
