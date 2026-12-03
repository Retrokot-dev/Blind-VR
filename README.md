[English](README.md) | [Русский](README.ru.md)

# Blind VR

- **Type:** solo project, test demo
- **Tech stack:** Unreal Engine 5
- **Platform:** PCVR

## Description

A small test demo made in Unreal Engine 5. In VR, the player moves around a black room where all objects are invisible: they only appear where they are touched. The player's hands are physical and, on collision with objects, paint only the points of contact, while rays from the player's capsule shoot downward and paint the floor.

## Demo

<a href="LINK">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>


## Features

- All objects are invisible and get "painted" only at the points where a touch occurred, not the whole mesh at once.
- The player's hands are physical: they do not pass through objects, bend correctly on collision and paint the points of contact.
- The player's real hands are not stopped by anything, so the player can move them through an object, while the physical hands stop at its surface. To avoid desync and confusion about where the real hands are in the game space, a second, "ghost" pair is added: it is not physical and shows their real position.
- Visualization of the propagation of the clock's ticking sound with rings.

## Running the game

Download the archive from the Releases section of this repository, unpack it, connect the VR headset in PCVR mode and run the executable VR_WithInteraction.exe.