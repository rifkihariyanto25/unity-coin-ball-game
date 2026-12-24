# Coin Collecting Ball Game

A simple 3D game made with Unity. The player moves a ball to collect coins until a winning message appears.

## Features

- Ball movement based on Rigidbody physics
- A camera that follows the player
- Rotating coins and a score that increases when coins are collected
- A winning message after 28 coins are collected

## Tech Stack

- Unity 5.6.7f1
- C#

## Project Structure

| Path | Contents |
|---|---|
| `Assets/Script/PlayerController.cs` | Ball movement, score, and win condition |
| `Assets/Script/CameraController.cs` | Follow camera |
| `Assets/Script/Rotator.cs` | Coin rotation |

## Getting Started

1. Install Unity 5.6.7f1 or a compatible version.
2. Open this repository folder as a Unity project.
3. Open the scene `Assets/Scene/GamePTS.unity`, then press Play.
4. Move the ball with the arrow keys or WASD.
