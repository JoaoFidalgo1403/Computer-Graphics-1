# Computer Graphics 1: Crane

First project for the **Computer Graphics (CG)** course at Instituto Superior Técnico, 2023/2024.

An interactive 3D **tower crane** built with **Three.js**. You drive the crane with the keyboard, lower its claw onto objects scattered on the ground, and once an object is grabbed the crane carries it to the container and drops it in automatically.

<p align="center">
  <img src="docs/crane.gif" alt="Operating the crane" width="560">
</p>

## Course Objectives

- Learn the basics of interactive computer graphics
- Understand how synthetic images are created from 3D scenes
- Master the elementary geometric transformations and every stage of the 3D viewing pipeline
- Design and build interactive graphics applications

## What It Does

- **Hierarchical model:** the crane is built only from boxes and cylinders, organised as a tree of parts (base, rotating top with jib and counterweight, trolley, cable, hook and four-fingered claw). Moving a part moves everything attached to it.
- **Articulated movement:** the top rotates, the trolley slides along the jib, the hook goes up and down (with the cable stretching to follow) and the claw opens and closes, each within its limits.
- **Random scene:** objects (a torus knot, a torus, a dodecahedron, an icosahedron and boxes) are placed at random positions within reach of the crane, without overlapping each other or the container.
- **Collision detection:** the claw and the objects have spherical hitboxes. The hook stops when it touches an object the wrong way, and grabs it when the claw closes around it.
- **Automatic delivery:** once an object is caught, an animation lifts it, turns the crane, slides the trolley to the container and releases it there.
- **Six cameras:** front, side and top (orthographic), an isometric view in both orthographic and perspective projection, and a camera on the hook looking down.
- **Wireframe mode** and an on-screen panel that lights up the keys being pressed.

## Controls

| Key | Action |
|---|---|
| `1` to `6` | Front, side, top, orthographic isometric, perspective isometric and hook camera |
| `7` | Toggle wireframe |
| `Q` / `A` | Rotate the crane |
| `W` / `S` | Move the trolley along the jib |
| `E` / `D` | Raise / lower the hook |
| `R` / `F` | Open / close the claw |

## Running

The project is a static web page. Serve the folder with any local web server and open it in a browser:

```bash
python3 -m http.server
# then open http://localhost:8000
```

## Repository Structure

```
index.html     # Page, on-screen key panel and Three.js import
js/crane.js    # Scene, crane model, cameras, controls, animations and collisions
```
