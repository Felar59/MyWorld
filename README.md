# 🌍 MyWorld

A terraformer and isometric world editor written in **C** using the **CSFML** library. Built as part of the Epitech curriculum, MyWorld lets you generate, explore, and sculpt a procedurally created 3D-looking map in real time.

---

## 📋 Description

MyWorld displays an isometric map that you can navigate and edit interactively. You can raise or lower terrain, rotate and zoom the view, save your creations, and reload them later. The map is generated using a **Perlin noise** algorithm to produce natural-looking landscapes.

---

## 🎯 Goals

- Display a procedurally generated isometric map
- Edit the terrain at runtime (raise/lower ground)
- View the map from different angles
- Save and load maps

---

## 🚀 Getting Started

### Build

```bash
make
```

This produces a `my_world` executable in the project root.

### Run

```bash
./my_world
```

For help:

```bash
./my_world -h
```

---

## 🎮 Controls

| Input | Action |
|---|---|
| `⟵ ⤒ ⤓ ⟶` / Arrow Keys | Rotate around the map |
| `Scroll` | Zoom + - on the map |
| `A` | Bursh Raise |
| `Z` | Bursh Lower |
| `E` | Bursh Smooth |

---

## 🏗️ Project Structure

```
MyWorld/
├── assets/       # Textures and graphical resources
├── lib/          # External or utility libraries
├── save/         # Saved map files + Settings
├── src/          # Source files
├── my_world.c    # Entry point
└── Makefile      # Build system
```

---

## 🔧 Makefile Rules

| Command | Description |
|---|---|
| `make` | Build the `my_world` executable |
| `make clean` | Remove build artifacts (keep the executable) |
| `make fclean` | Remove all generated files including the executable |
| `make re` | Full rebuild (`fclean` + `make`) |

---

## 📤 Return Values

| Code | Meaning |
|---|---|
| `0` | Everything ran successfully |
| `84` | An error occurred (bad environment, init failure, etc.) |

---

## 📦 Dependencies

- [CSFML](https://www.sfml-dev.org/download/csfml/) — C binding for the SFML multimedia library

---

## 👤 Author

**Félix Lecuyer & Louis Gerard** — [github.com/Felar59](https://github.com/Felar59) / [github.com/Mutnak](https://github.com/Mutnak98)
