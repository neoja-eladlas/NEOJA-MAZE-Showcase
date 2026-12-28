# NEOJA MAZE — Showcase

A live **multiplayer game for up to 32 people in one hall**. The court is on a big screen, and every player joins by scanning a QR code: no app, the phone's browser is the controller.
Four teams of up to eight work together to push their team's basketball through a maze and into the hoop in the middle, against each other and against the clock.

> **The source code is private and belongs to Neoja.** This repo is a showcase only.

<p align="center"><img src="media/gameplay.gif" width="800" alt="Four teams racing on the track"></p>

---

## How a match works

1. **Lobby:** players scan the code on the big screen and type a name, or pick their name when the teams were set in advance. Phones show each player's team at once.
2. **Two rounds, up to two minutes each.** With the default settings a whole game takes less than five minutes, so a group can play again right away.
3. **On the way:** obstacles that need teamwork, coins, pits, and powers to use against other teams.
4. **Score:** speed, tasks and coins, shown live. The second round counts double.
5. **Ceremony:** the ranking and personal awards, on the big screen and on the phones.

A game box that opens on screen starts the match, and a short how-to-play video explains the rules. The video isn't a recording: the game draws it live. The interface is in Hebrew, right to left.

<table>
  <tr>
    <td align="center"><a href="media/box-opening.jpg"><img src="media/box-opening.jpg" width="400" alt="The game box opens"></a><br><sub>The game box opens, and the board comes out of it</sub></td>
    <td align="center"><a href="media/how-to-play.jpg"><img src="media/how-to-play.jpg" width="400" alt="A how-to-play scene"></a><br><sub>How to play, with captions. Here: “Only together will you get through”</sub></td>
  </tr>
</table>

---

## Modes

- **Maze:** a new maze every round, the same for all four corners. The team pushes open a heavy door, holds floor buttons, lowers a bridge and pushes the ball up a conveyor. How many players each obstacle needs follows how many are connected.
- **Track:** all teams race one lap through four themed worlds with moving hazards: castle gates, a tilting ship deck, sliding targets, a roulette wheel. The second round has other hazards.
- **Arrows:** no characters. Every player holds one or more of eight directions, and the ball follows the sum of everything the team presses. The directions change hands every 25 seconds.
- **Also:** both boards in one game, one or two balls per team, two ball sizes, and four powers: freeze, reversed controls, a slippery floor and darkness.

<table>
  <tr>
    <td align="center"><a href="media/track-night.jpg"><img src="media/track-night.jpg" width="400" alt="The track in the Night arena look"></a><br><sub>The track in the Night arena look: red goes through the castle gate, yellow is right behind</sub></td>
    <td align="center"><a href="media/arrows.jpg"><img src="media/arrows.jpg" width="400" alt="Arrows mode"></a><br><sub>Arrows mode: each player holds directions, and the ball follows the sum</sub></td>
  </tr>
</table>

---

## Gameplay

<p align="center"><img src="media/maze-night.gif" width="800" alt="A team opens the heavy door and pushes its ball through"></p>
<p align="center"><sub>Five players open the heavy door while the others bring the ball</sub></p>

### Teamwork obstacles (maze)

| Obstacle | Round | What the team does |
|---|---|---|
| **Heavy door** | 1 | 60% of the team push it together for 3 seconds |
| **Floor buttons** | 1 | 1 to 3 buttons, by team size, all pressed at the same time |
| **Bridge** | 2 | 1 or 2 players hold it down at the handle while the ball crosses |
| **Conveyor** | 2 | 60% of the team push the ball together against the belt |

Each one is worth 10 points for the team. The numbers follow the players who are connected. A team that is stuck for 25 seconds gets help, and 12 seconds later the obstacle is fully open.

<table>
  <tr>
    <td align="center"><a href="media/team-push.jpg"><img src="media/team-push.jpg" width="400" alt="A team pushing its ball"></a><br><sub>Five players push the ball together while two others collect coins</sub></td>
    <td align="center"><a href="media/heavy-door.jpg"><img src="media/heavy-door.jpg" width="400" alt="A team at the heavy door"></a><br><sub>The heavy door: some players push it, the others keep the ball close</sub></td>
  </tr>
</table>

### Hazards (track)

| World | First track round | Second track round |
|---|---|---|
| **RISK**, a castle | Two gates that open in turn | Two heavy logs swinging on chains |
| **PARTY**, a pirate ship | A tilting deck, and a cannon that blows everything back | Waves across the deck, with dry gaps |
| **SHARPSHOOTER**, basketball | Two sliding targets | Three launchers that shoot basketballs across the way |
| **CASINO** | A roulette wheel in the floor | Giant rolling dice |

A hazard never closes the way completely. Getting the ball through a world is worth 5 points.

### Powers

Players buy powers with the coins they collected, up to 10 in the wallet, and use them on another team. These are the default prices and times; all of them can be changed.

| Power | Price | Lasts | Effect on the other team |
|---|---|---|---|
| **Freeze** | 5 coins | 3 s | Nobody can move |
| **Reversed controls** | 5 coins | 4 s | Every joystick works backwards |
| **Slippery floor** | 5 coins | 5 s | An oil puddle in front of the ball, with almost no grip |
| **Darkness** | 7 coins | 6 s | The lights go out around them |

After an attack a team is safe for 15 seconds, and a team that is clearly last can't be attacked after the first 30 seconds.

<table>
  <tr>
    <td align="center"><a href="media/frozen.jpg"><img src="media/frozen.jpg" width="400" alt="A frozen team"></a><br><sub>Frozen: the green team can only wait for 3 seconds</sub></td>
    <td align="center"><a href="media/launch.jpg"><img src="media/launch.jpg" width="400" alt="A player launched into the air"></a><br><sub>Launched: number 33 flies back while the team keeps pushing</sub></td>
  </tr>
</table>

### Shove, launch and treasure

| | When | What it does |
|---|---|---|
| **Shove** | Free, recharges in 10 s | An opponent slides away, falls, and is up again after 2 seconds |
| **Launch** | Free, recharges in 30 s | Throws an opponent into the air, to land 3 to 4 cells back on their way |
| **Treasure** (track) | Twice a round | A beam of light, and 3 seconds later 10 coins drop about equally far from all teams |

Shoving can never take down more than a quarter of a team at once (always at least one player), and whoever was hit is protected for a while.

---

## Everything is configurable

The big screen has a settings menu with **71 settings**, so each event can have its own game.

| Group | Settings | What can be changed |
|---|---:|---|
| **Mode and control** | 3 | Maze, track or both; characters or arrows; whether the arrows change hands |
| **Board and balls** | 4 | Maze size, ball size, one or two balls per team, inner walls on the track (off, easy, challenging) |
| **Rounds** | 6 | 1 to 4 rounds, 1 to 4 minutes each; box opening, pits, coins and gates on or off |
| **Teamwork obstacles** | 4 | Each one on or off |
| **Track hazards** | 8 | Each one on or off |
| **Powers** | 12 | Each one on or off, its price (1 to 10 coins) and how long it lasts (1 to 10 s) |
| **Shove and launch** | 5 | Each one on or off, recharge times, how strong a shove is |
| **Physics** | 16 | Weight, friction and speed of the ball, pushing force, how the characters move; kept separately for each ball size |
| **Sound** | 7 | Volume of everything, music, effects, how-to-play voice and commentator; mute; how much the commentator talks |
| **Display** | 4 | Look (Night arena or Classic), graphics quality, size of the names, long or short how-to-play video |
| **WiFi** | 2 | Name and password for the WiFi QR code in the lobby |

- **Saved:** changes stay in the browser of that screen, and every page has a reset to the defaults.
- **From the next game:** mode, control, board, rounds, hazards, and which powers and actions are on.
- **Live, even in the middle of a match:** obstacles, prices and timings, physics, sound, look, graphics and WiFi. The game is paused while the menu is open.
- **Safe:** the server checks every value and keeps it within its range.

<table>
  <tr>
    <td align="center"><a href="media/menu-game.jpg"><img src="media/menu-game.jpg" width="400" alt="Settings menu, game page"></a><br><sub>Game page: mode, control, balls, sizes, rounds and time</sub></td>
    <td align="center"><a href="media/menu-powers.jpg"><img src="media/menu-powers.jpg" width="400" alt="Settings menu, advanced page"></a><br><sub>Advanced page: prices and durations of the powers, shove and launch</sub></td>
  </tr>
</table>

---

## Tech stack

| Area | Technologies |
|---|---|
| **Big screen** | TypeScript, Three.js, Vite, Web Audio; plain DOM and CSS for the interface |
| **Phones** | TypeScript in the browser, no framework; multi-touch joystick and buttons, vibration |
| **Server** | Node.js, TypeScript, Express, Colyseus (WebSocket rooms), Rapier 2D physics (WebAssembly) |
| **Shared** | One package with the maze generator, rules, tuning values and network protocol, used by the server and both clients |
| **Testing** | Node's test runner, server-side bots, network bots, Playwright with a real Chrome |
| **Running it** | One double-click on a Windows PC in the hall, or a Docker image |

---

## Architecture

```mermaid
flowchart LR
    PHONES["Up to 32 phones<br/>browser controllers"]
    TV["Big screen<br/>Three.js"]
    ORG["Event system"]

    subgraph Server["Node.js server"]
        ROOMS["WebSocket rooms<br/>Colyseus"]
        GAME["Match rules<br/>teams · rounds · score"]
        PHYS["Physics, 60 steps a second<br/>Rapier 2D"]
        BOTS["Bots"]
        API["HTTP API"]
    end

    PHONES -->|"joystick and buttons"| ROOMS
    ROOMS -->|"personal state"| PHONES
    ROOMS --> GAME
    BOTS --> GAME
    GAME <--> PHYS
    ROOMS -->|"30 binary snapshots a second"| TV
    ORG -->|"teams and names"| API
    API --> GAME
    GAME -->|"results"| ORG
```

The server decides everything: movement, collisions, coins, powers and score. Phones only send what the player wants to do, and the big screen only draws.

---

## Backend

- **Authoritative server.** One Node.js process runs the whole game in fixed steps, 60 a second, and sends the big screen 30 binary snapshots a second. If the computer is briefly late, the loop catches up in the same fixed steps. After a long stall the game slows down instead of jumping.
- **Matches and rooms.** Every big screen has its own room, and one server can run several. Four matches at once took 28% of one CPU core in a test. Matches live in memory only, so a restart ends them.
- **HTTP API.** The event system sends teams and names (up to 32 players, up to 8 in a team) and gets back a join code and a personal link for each player. It can ask for the state of a match at any time. After each game the server sends the results, and tries again up to five times if nobody answers. Every request needs a key.
- **Reconnecting.** A player whose phone locked or lost the network comes back as the same player, with the same team, coins and score. Characters of players who left or fell asleep go off the court until they return.
- **Checked input.** Phones send at most 20 inputs a second. The server checks and limits every value, ignores messages it doesn't know, and disconnects a phone that floods it.
- **Rate limits and password.** Wrong join codes and wrong passwords are limited per minute. The big screen, which controls the game, is protected by a password. Without one, it only opens on the server's own computer.
- **Bots.** They fill empty places so that a small group can play too, and they play whole matches in the tests. Separate network bots connect like real phones.
- **Where it runs.** On a Windows PC in the hall, started and stopped with a double-click, or as a Docker image. A health check tells whether the server is up.

---

## Technical challenges

All numbers come from automated tests and measurements with bots and simulated phones on one laptop, not from live events.

- **32 players, one physics world.** The server runs the physics at 60 steps a second. In a full real-time maze match, with 32 bots and one big screen each on its own connection, it used on average 11% of one CPU core (Intel Core i7-13650HX) and 116 MB of memory. The most demanding track setup took 22%.
- **Smooth movement with little data.** A snapshot of 32 players and four balls is 281 bytes. In every load run the screen received 29.6 to 29.9 of the 30 snapshots a second, and no player lost the connection. The screen interpolates between them.
- **Crowded WiFi.** A held joystick is repeated every 150 ms, and old input never queues up. A phone that goes silent stops its character after 750 ms, so nobody runs off alone. A test puts 32 phones behind a simulated bad network with freezes of 300 to 500 ms, and nobody is stopped by them.
- **Fair from every corner.** Bots play whole rounds against each other to check the balance. In the last check of the arrows mode, 160 simulated rounds, the four corners won 32%, 28%, 22% and 18% (25% would be perfectly even).
- **Teams of any size.** Players leave, phones lock, and a team may have one player or eight. Obstacles adapt to who is really there, a stuck team gets help, and a returning player continues with the same name, coins and score.
- **Two looks, one game.** "Night arena" and "Classic" are complete sets of models, materials, lights and effects behind one interface. They can be switched in the middle of a match without touching the rules.
- **A commentator that knows when to speak.** Pre-made voice lines are chosen by what happens in the game, with at least 12 seconds between ordinary ones. The same words appear as captions, for noisy halls.
- **Testing without 32 people.** 247 automated tests cover the rules, the physics and the network, including a full game with 32 simulated phones. A browser test also draws both looks and checks that every player is really in the picture.

---

## My role

I came up with the idea and led it as product owner, designer and tester:

- **Idea and game design:** the modes, the teamwork obstacles, the powers, scoring and the flow of an event.
- **Product decisions:** what to build next, what to change after trying it, and what to leave out.
- **Specifications and testing:** I wrote the requirements for each stage, played the builds, and reported what felt wrong.
- **AI-assisted development with Claude Code:** the code was written by Claude Code from my specifications and feedback, in small steps, each one checked with automated tests.

---

## Screenshots

*Invented names, and the QR codes are blurred. Click any image to view it full size.*

<table>
  <tr>
    <td align="center"><a href="media/lobby.jpg"><img src="media/lobby.jpg" width="260" alt="Lobby"></a><br><sub>Lobby</sub></td>
    <td align="center"><a href="media/maze.jpg"><img src="media/maze.jpg" width="260" alt="Maze with 32 bots, night arena look"></a><br><sub>Maze, 32 bots (Night arena)</sub></td>
    <td align="center"><a href="media/track.jpg"><img src="media/track.jpg" width="260" alt="Track with 32 bots, classic look"></a><br><sub>Track, 32 bots (Classic)</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="media/two-balls.jpg"><img src="media/two-balls.jpg" width="260" alt="Two balls per team"></a><br><sub>Two balls per team</sub></td>
    <td align="center"><a href="media/track-night-board.jpg"><img src="media/track-night-board.jpg" width="260" alt="The whole track, night arena look"></a><br><sub>The whole track (Night arena)</sub></td>
    <td align="center"><a href="media/power.jpg"><img src="media/power.jpg" width="260" alt="A power in use"></a><br><sub>A power in use</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="media/awards.jpg"><img src="media/awards.jpg" width="260" alt="Player award"></a><br><sub>Player award</sub></td>
    <td align="center"><a href="media/phone.jpg"><img src="media/phone.jpg" width="260" alt="Phone controllers"></a><br><sub>Phones: joystick, teamwork, arrows</sub></td>
    <td align="center"><a href="media/ranking.jpg"><img src="media/ranking.jpg" width="260" alt="Final ranking"></a><br><sub>Final ranking</sub></td>
  </tr>
</table>

---

## Credits

- **Characters and animations:** [Universal Base Characters](https://quaternius.com/packs/universalbasecharacters.html) and [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) by Quaternius (CC0), adapted for the game.
- **Textures:** wood, stone, paving, planks and metal from [ambientCG](https://ambientcg.com) (CC0).
- **Fonts:** Noto Sans Hebrew and Rubik (SIL Open Font License 1.1).
- **Music and voices:** generated with [ElevenLabs](https://elevenlabs.io), not included here. The sound effects are generated in code.
- **Main libraries:** Three.js, Rapier, Colyseus, Express, Vite.

---

**Elad Laster** · [LinkedIn](https://www.linkedin.com/in/elad-laster1)
