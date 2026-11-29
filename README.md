[English](README.md) | [Русский](README.ru.md)

# Dinohilation

***This project is no longer maintained. Bugs are possible.***

- **Type:** team project (game jam "Alternative History")
- **My role:** player (movement, stamina), help with setting up the UI, sounds and scene transitions
- **Tech stack:** Unity 2022.3.20f1, Blender
- **Platform:** Windows

## Description

A game demo made during the "Alternative History" game jam. In this version of history, dinosaurs went extinct because of a volcanic eruption, but not all of them and not everywhere. The player is the only survivor of their squad and has to call for help through a radio tower and evacuate by helicopter while fighting off dinosaurs.

## Controls

- WASD – Move
- Space – Jump
- Shift – Run
- 1 – Main weapon
- 2 – Secondary weapon
- E – Interact
- R – Reload
- X – Use medkit
- Left mouse button – Fire
- Right mouse button – Aim

## Demo

<a href="https://youtu.be/ym_jI2ImCrU">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Screenshots

| ![Map](img/map.png) | ![Dinosaurs attack](img/dinosaurs.png) |
|---|---|
| Location | Dinosaurs attack |
| ![Radio tower](img/radio-tower.png) | ![Helicopter](img/helicopter.png) | 
| Radio tower | Helicopter |

## What I worked on

- **First-person player:** movement (walking, running, jumping) and mouse look. Mouse sensitivity is taken from the saved settings, and a separate check detects whether the player is standing on the ground. When the player enters the end zone, the win screen starts.
- **Stamina:** running spends stamina, and it recovers while the player isn't running. If stamina runs out, running is blocked until it recovers. The current value is shown on an on-screen indicator.
- **UI, sounds and scene transitions:** helped with setting them up.

## Retrospective

- **Jumping:** The jump feels unnatural: the ascent is too abrupt and the fall is too fast. The cause is that vertical movement is calculated without accumulating velocity. A smoother jump would need vertical speed calculated with gravitational acceleration.
- **Intro video loading:** Occasionally the Unity scene is visible for a second while the video loads. This could probably be fixed by showing a black screen until the video is ready to play.
- **Stamina balance:** The stamina pool is too large, so the player can run for too long. The values need tuning.

## Assets and credits

This project is non-commercial. Rights to third-party materials belong to their authors.

- [WaterWorks – Simple water/ocean/river system for URP + reflection + refraction](https://assetstore.unity.com/packages/3d/environments/waterworks-simple-water-ocean-river-system-for-urp-reflection-re-206909) – GapperGames Studios
- [Flooded Grounds](https://assetstore.unity.com/packages/3d/environments/flooded-grounds-48529) – Sandro T
- [3D model of AK-74M](https://assetstore.unity.com/packages/3d/props/guns/3d-model-of-ak-74m-58358) – Sargis Ter-Grigoryan
- [Heliport Helipad helicopter Airport Airplane](https://sketchfab.com/3d-models/heliport-helipad-helicopter-airport-airplane-a3e49574ef3b4026985beef784c5e562) – Mehdi Shahsavan, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Terminal (Free)](https://sketchfab.com/3d-models/terminal-free-2814841f1341478590b682987df57236) – NinKorr3D, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Medkit_low](https://sketchfab.com/3d-models/medkit-low-d7ef295b68684fa39c1477b79879e890) – 3dmodelsst, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Mi-8](https://sketchfab.com/3d-models/mi-8-5e5e57ef66994c6196a5f5d6b9f50403) – tiunov.se
- [FN 502 Tactical .22 LR](https://sketchfab.com/3d-models/fn-502-tactical-22-lr-5a76832978704be7950e3841be9ab1e4) – raimeiyonke, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Tyranno](https://sketchfab.com/3d-models/tyranno-a54f6868a63e4c729556d387aa090a43) – seth the yutyrannus, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [RAPTOR](https://sketchfab.com/3d-models/raptor-8006437bad054736a2d4ba37515c2d8d) – seth the yutyrannus, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Allosaurus skin 1](https://sketchfab.com/3d-models/allosaurus-skin-1-a119843e62b947d89d1f322a5e4120b5) – seth the yutyrannus, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- Input System – Unity Technologies

The list of assets may be incomplete.

If you are the author of any asset and would like to clarify the attribution or have the material removed from the build, please contact me via Issues in this repository.

## Running the game

Download the archive from the Releases section of this repository, unpack it and run the game's executable. A Windows PC is required.
