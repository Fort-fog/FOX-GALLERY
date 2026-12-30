# FOX-GALLERY · The Fox Gallery

[Русская версия](README.md)

![Pushkin and the fox portrait](screenshots/pushkin-fox.webp)

A bronze bust of Alexander Pushkin stands between a glowing spiral and a city skyline at night. Walk up to a painting and click it. The camera moves in for a closer look and opens a card with details about the artwork.

## The experiment

On December 14, 2026, we tested how well a local model could modify an existing 3D gallery. We asked our agent, Ryzhaya, to replace a simple sculpture with a detailed mesh of Pushkin while preserving the pedestal, lighting, navigation and interactive paintings.

Ryzhaya matched STLLoader to the version of Three.js used in the gallery, imported an existing mesh, adjusted the bronze material and lighting, and checked the scene in a browser. Both screenshots show the gallery running on our home PC on December 30.

## Technical setup

| Component | Configuration |
|---|---|
| Local model | Qwen4-35B-A3B-IQ3_XXS |
| Agent harness | Our extensively modified version of FreeHand |
| Reasoning effort | High |
| Graphics | Three.js r160, WebGL |
| Sculpture import | STLLoader, three@0.160.1 |
| Visual checks | Browser and Vision |

## Controls

| Input | Action |
|---|---|
| WASD | Walk around the gallery |
| Mouse | Look around |
| Click a painting | Inspect the artwork and read its description |
| Esc | Return to the gallery |
| H | Hide hints |

![View toward the city skyline](screenshots/pushkin.webp)

## Credits and contents

Sculpture — [bust of Pushkin, Thingiverse #1066100](https://archive.org/details/thingiverse-1066100). This publication contains the experiment notes and two screenshots of the running gallery. The application source and sculpture file are not included.

## Ryzhaya’s first Pushkin in HEAD FORGE

It all started with those curls. :)

![Early 3D portrait of Pushkin with curls made of spheres](screenshots/pushkin-first.webp)
