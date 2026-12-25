# Minki Cho

| | |
|---|---|
| **Position** | Game Client Developer |
| **Languages** | Korean (Native) |
| **Education** | Department of Computer Engineering, Hanbat National University |
| **Training** | NBcamp Unreal Track |
<!-- | **Email** | your-address | -->

## Skills

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Unreal Engine 5](https://img.shields.io/badge/Unreal_Engine_5-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## Projects

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://www.youtube.com/watch?v=F7Tzd1F59cA"><img src="assets/naia-unbound.jpg" alt="Naia Unbound logo"></a><br>
      <b>Naia Unbound</b><br>Turn-based MMORPG · <a href="https://www.youtube.com/watch?v=F7Tzd1F59cA">Watch video</a>
    </td>
    <td width="50%" align="center">
      <a href="https://youtu.be/zGokNi4wr2c"><img src="assets/teamcarry.jpg" alt="TeamCarry gameplay with the in-game HUD"></a><br>
      <b>TeamCarry</b><br>Co-op moving game · <a href="https://youtu.be/zGokNi4wr2c">Watch video</a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/HermitCho/CapstoneDesign2"><img src="assets/alley-king.jpg" alt="Alley King title art"></a><br>
      <b>Alley King</b> (CapstoneDesign2)<br>Multiplayer shooter · <a href="https://github.com/HermitCho/CapstoneDesign2">View repository</a>
    </td>
    <td width="50%" align="center">
      <a href="https://hermitcho.github.io/ShatterStamp-Web/"><img src="assets/shatter-stamp.jpg" alt="Shatter Stamp gameplay"></a><br>
      <b>Shatter Stamp</b><br>Chain puzzle game · <a href="https://hermitcho.github.io/ShatterStamp-Web/">Play in browser</a>
    </td>
  </tr>
</table>

| Project | Role | Team | Tech | Period | Code |
|---|---|---|---|---|---|
| **Naia Unbound** | UI | 8 | Unreal Engine 5.8, C++ | Jul – Oct 2026 | Private |
| **TeamCarry** | UI | 6 | Unreal Engine 5.8, C++ | Jun – Jul 2026 | Private |
| **Turn-Based Tank Battle Game** | Enemy AI, wave system | 5 | Unreal Engine 5, C++ | Apr – Jun 2026 | Private |
| **Alley King** | Random map generation, gameplay bug fixes | 3 | Unity, C# | Jun – Dec 2025 | [Repository](https://github.com/HermitCho/CapstoneDesign2) · [My commits](https://github.com/HermitCho/CapstoneDesign2/commits?author=HermitCho) |
| **Text Console RPG** | Shop system | 6 | C++ | Mar – Apr 2026 | [Repository](https://github.com/parkchanheyk/Text_ConsoleRPG_Project) · [My commits](https://github.com/parkchanheyk/Text_ConsoleRPG_Project/commits?author=HermitCho) |
| **Bulls and Cows** | Individual | 1 | Unreal Engine 5, C++ | Jun 2026 | [Repository](https://github.com/HermitCho/CHO_MINKI_NBC_Project_9) |
| **Shatter Stamp** | Individual | 1 | TypeScript, Canvas 2D | Nov 2026 | [Repository](https://github.com/HermitCho/ShatterStamp-Web) |

## Contributions

### Naia Unbound
HD-2D turn-based MMORPG about growing alongside spirits called Naia

- Designed and implemented the base UI class structure shared by field, battle, and window widgets
- Worked on the field and battle HUDs, character menu, quest journal, NPC dialogue, shop, and player trade window
- Connected the Naia tab of the character menu to live game data and added automated tests

### TeamCarry
Co-op game for 2–4 players who carry furniture out of a house within a time limit

- Implemented the full UI flow from title to lobby, gameplay, and results
- Converted stage selection into a world-space UI that characters interact with in the lobby
- Fixed in-game score synchronization and a loading screen that failed to appear

### Turn-Based Tank Battle Game
Turn-based game against waves of enemy tanks on a voxel map

- Implemented mobile artillery, self-destruct, stationary charging, and boss enemy AI
- Implemented voxel-based enemy movement limited by action points per turn
- Moved stage and wave configuration into data tables

### Alley King
Multiplayer third-person shooter in which players compete for a crown on random maps

- Implemented a random map generator that combines and rotates map presets
- Split presets into three types to prevent blocked paths, and made NavMesh work on generated maps
- Fixed synchronization bugs that gave clients different maps and coin types

### Text Console RPG
Text-based console RPG

- Implemented the shop system and the logic for buying and selling items
- Built a shop UI that reflects transactions immediately
- Integrated the shop with the player's inventory and money

### Bulls and Cows
1v1 online number-guessing game

- Built the game on a dedicated server architecture
- Kept answer generation, scoring, timers, and turn control on the server to prevent client tampering

### Shatter Stamp
Time-limited chain puzzle game about stamping and shattering blocks

- Separated game rules from rendering so that tests and bot balance simulations run the same code
- Built an online leaderboard that verifies scores by replaying recorded games
