# Somewhere Blue

A first-person 3D world to wander around in, somewhere between dreamcore and Frutiger Aero. Nothing to win and nowhere to be.

**[Play it in your browser](https://tomokifaizuru.github.io/somewhere-blue/)**

![The Meadow](screenshot.jpg)

## Places

The Meadow, the Pool Rooms, Clearview City, the Playground, a Bed on a Cloud, the Hallway, Quiet Street, the Long Beach, the Aquarium and ten small islands. Glowing doors link the main places, and duck boats cross the water between them.

## Controls

| Key | Action |
|---|---|
| WASD | Walk |
| Mouse | Look |
| Shift | Run |
| Space | Jump, hold to glide |
| E | Use things |
| M | Change the sky |
| N / B | Music / sounds |
| C | Handheld or steady camera |
| V | Filter: off, VHS, CRT |
| F | Full screen |
| H | Hide all UI |
| Esc | Free the mouse |

On a phone: joystick on the left, drag to look, Float button to jump and glide.

## Run it on your computer

The game loads its sound files, so it needs a small local server. In this folder:

```
python -m http.server 8000
```

Then open http://localhost:8000. There is no build step. It needs an internet connection, because three.js and the font load from the web.

## Credits

- Piano samples: Salamander Grand Piano by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), edited and arranged into the song
- Recorded sounds: Kenney, OpenGameArt and Freesound, CC0, edited and layered
- 3D engine: [three.js](https://threejs.org), MIT
