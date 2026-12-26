# Super Mario Bros. in Java

![World 1 with Mario, a Goomba, a floating coin, and a green pipe](world-1.png)

Jump for the coin above the bricks, land on the enemy below, and keep moving toward the castle. This Java desktop platformer spans two side-scrolling worlds, with animated pixel art, breakable blocks, power-ups, and a camera that follows Mario across the map. Play solo or connect two game clients through the multiplayer server.

## Two worlds to explore

World 1 opens under a bright blue sky. Reaching the castle takes Mario into World 2, where the sky turns dark, the bushes turn gold, and a turtle patrols the opening stretch. Find the princess to finish the game.

![World 2 with a dark sky, golden bushes, and a turtle beside the brick platform](world-2.png)

*Both previews show the opening of a level, rendered from the project’s maps and sprites with its camera and HUD.*

## Gameplay

- **Blocks and coins.** Jump into blocks from below to collect coins or uncover power-ups. The HUD tracks score, coins, world, and remaining lives.
- **Power-ups and enemies.** Grow with a mushroom, gain fireballs with a flower, and kick turtle shells across platforms.
- **Scrolling and zoom.** The camera follows Mario as he moves right. Zoom in for a closer look at the sprites or pull back to see the next jump.

## Controls

| Action | Key |
| --- | --- |
| Move left or right | A / D |
| Jump | W |
| Crouch | S |
| Shoot a fireball in fire form | Space |
| Pause or resume | Esc |
| Restart the game | R |
| Zoom in or out | Up / Down arrows |

## Run locally

Use a desktop JDK. In an IDE, open the repository, mark `src/main/java` as a source root, and set the working directory to the repository root so the game can find `Files/`. Create the `Files/map/` directory before launching `org.example.SuperMarioBros.App`. The app writes both level maps there at startup.

For macOS or Linux, the equivalent terminal commands are:

```bash
mkdir -p build/classes Files/map
find src/main/java -name '*.java' > build/sources.txt
javac -d build/classes @build/sources.txt
java -cp build/classes org.example.SuperMarioBros.App
```

Choose **Single Player** from the menu to start.

### Two-player setup

After compiling, start the relay server in a separate terminal:

```bash
java -cp build/classes org.example.SuperMarioBros.Network.Server
```

Launch the game on each player’s machine. In both menus, enter the server’s IP address and choose **Multi Player**. For two clients on the same computer, use the default address `127.0.0.1`. The server waits for two connections on TCP port 6666 before relaying game updates.

## Inside the project

The game uses Java Swing for the menu and Java2D with triple buffering for the 1280 × 720 game window. The two map creator classes place terrain, enemies, items, and scenery. The model handles collisions and player state, while the view draws the background, characters, and HUD in layers. The `Docs/` directory includes the project’s UML design files.
