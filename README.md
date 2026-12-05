# Calibri Engine

A game engine in **Java** that renders to the **terminal**. It is the engine behind *Unkillable Mini*, the first, smaller version of my game *Unkillable*.

Instead of pixels it draws characters: the screen is a 120 × 32 grid where every cell has a character, a foreground colour and a background colour, written out in 24-bit ANSI colour each frame.

## What's in it

- **Renderer.** A character frame buffer with per-cell true colour. The whole frame is built into one string and written in a single call, then the cursor jumps back to the top-left for the next frame. It redraws correctly when the terminal is resized, and clips sprites that sit partly off-screen.
- **Sprites.** Multi-line text drawn at a position with their own colours.
- **Scenes and scripts.** A scene manager running scenes and the scripts attached to them, with a framerate controller holding the game loop steady.
- **Input.** Keyboard input read globally through JNativeHook, so keys work without the terminal waiting for Enter.
- **Game-side systems.** Entities and a player, rooms, an inventory with items and an equipment screen, options, and a disclaimer scene.
- Its own 2D/3D vector and matrix maths.

## Running it

Needs Java 21 and Maven.

```sh
mvn compile exec:java
```

Use a terminal with true-colour support and at least 120 × 32 characters.

## Status

Not feature complete, and no longer developed: *Unkillable* has since moved to Godot. I keep this as a record of where the project started. Today I'd write the renderer differently, but it works.

## License

Apache 2.0. See [LICENSE](LICENSE).
