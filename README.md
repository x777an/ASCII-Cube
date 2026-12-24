# CubeFlux

[Open CubeFlux](https://cubeflux-ascii.osx10-10.chatgpt.site/)

CubeFlux is an interactive 3D cube made of ASCII characters. It opens in the green pose shown below, then slowly starts to spin. Drag to turn it yourself, or zoom in to see how individual characters form the faces and edges.

![Glowing green ASCII cube against a dark background](cube-green.png)

## Run locally

Open `index.html` in a browser. The animation works offline without a server, build step, or external libraries.

## Controls

| Action | How to use it |
| --- | --- |
| Rotate | Drag with a mouse or finger, or use the arrow keys. |
| Zoom | Scroll, pinch with two fingers, or press `+` or `-`. |
| Pause or resume | Click the playback button or press `Space`. |
| Adjust rotation speed | Move the slider from 0.2× to 2×. |
| Change color | Select green, turquoise, lilac, pink, or amber. |
| Toggle fullscreen | Press `F` or click the fullscreen button. |
| Reset the cube | Press `R` to restore the initial angle, zoom, speed, and green color. |

## How it works

The HTML, CSS, and JavaScript live in `index.html`. The renderer casts a ray through each character cell and finds the nearest visible face. Lighting, depth, and distance from the edges determine each character and its brightness. Quaternions let the cube rotate smoothly in any direction.

The link preview uses `cube-green.png`. If you host CubeFlux on another domain, update the absolute URLs in the Open Graph and Twitter metadata and the `image_src` link in `index.html`.
