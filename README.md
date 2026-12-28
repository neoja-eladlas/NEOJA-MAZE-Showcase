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

---

## Modes

- **Maze:** a new maze every round, the same for all four corners. The team pushes open a heavy door, holds floor buttons, lowers a bridge and pushes the ball up a conveyor. How many players each obstacle needs follows how many are connected.
- **Track:** all teams race one lap through four themed worlds with moving hazards: castle gates, a tilting ship deck, sliding targets, a roulette wheel. The second round has other hazards.
- **Arrows:** no characters. Every player holds one or more of eight directions, and the ball follows the sum of everything the team presses. The directions change hands every 25 seconds.
- **Also:** both boards in one game, one or two balls per team, two ball sizes, and four powers: freeze, reversed controls, a slippery floor and darkness.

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

## Technical challenges

All numbers come from automated tests and measurements with bots and simulated phones on one laptop, not from live events.

- **32 players, one physics world.** The server runs the physics at 60 steps a second. In a full real-time maze match, with 32 bots and one big screen each on its own connection, it used on average 11% of one CPU core (Intel Core i7-13650HX) and 116 MB of memory. The most demanding track setup took 22%.
- **Smooth movement with little data.** A snapshot of 32 players and four balls is 281 bytes. In every load run the screen received 29.6 to 29.9 of the 30 snapshots a second, and no player lost the connection. The screen interpolates between them.
- **Crowded WiFi.** A held joystick is repeated every 150 ms, and old input never queues up. A phone that goes silent stops its character after 750 ms, so nobody runs off alone. A test puts 32 phones behind a simulated bad network with freezes of 300 to 500 ms, and nobody is stopped by them.
- **Fair from every corner.** Bots play whole rounds against each other to check the balance. In the last check of the arrows mode, 160 simulated rounds, the four corners won 32%, 28%, 22% and 18% (25% would be perfectly even).
- **Teams of any size.** Players leave, phones lock, and a team may have one player or eight. Obstacles adapt to who is really there, a stuck team gets help, and a returning player continues with the same name, coins and score.
- **Two looks, one game.** "Night arena" and "Classic" are complete sets of models, materials, lights and effects behind one interface. They can be switched in the middle of a match without touching the rules.
- **A commentator that knows when to speak.** Recorded lines are chosen by what happens in the game, with at least 12 seconds between ordinary ones. The same words appear as captions, for noisy halls.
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
    <td align="center"><a href="media/arrows.jpg"><img src="media/arrows.jpg" width="260" alt="Arrows mode"></a><br><sub>Arrows mode</sub></td>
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
- **Music and voice:** recorded audio files, not included here. The sound effects are generated in code.
- **Main libraries:** Three.js, Rapier, Colyseus, Express, Vite.

---

**Elad Laster** · [LinkedIn](https://www.linkedin.com/in/elad-laster1)
