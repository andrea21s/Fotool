<p align="center"><img src="img/logo.png" width="120" alt="Fotool logo"></p>

<h1 align="center">Fotool</h1>
<p align="center"><b>Camera and lens simulator: from light to pixels</b><br>
<a href="https://andrea21s.github.io/Fotool/">andrea21s.github.io/Fotool</a></p>

Fotool works like a camera: you look through a viewfinder and turn dials. Pick a body, a teleconverter and a lens, change focal length, aperture and shutter speed, and instantly see the photo and a 100% crop, with diffraction, lens aberrations, motion blur and noise.

It includes the JuzaPhoto database: over 1,400 cameras and 1,500 lenses and teleconverters, with compatibility between mounts, adapters and sensors.

> The interface is in Italian.

## Sections

- **Mirino (Viewfinder)**: the photo, with the exposure data below it and a dial for each choice.
  - Four illustrated scenes set in Apulia: a hill town with its bell tower, a portrait, the Moon and a sunset against the light. The closer you zoom, the more detail appears.
  - The dials carry the theory: diffraction zones and the sharpest f-stop on the aperture dial, blur warnings on the shutter dial, compatibility on the lens dial.
  - A one-line tip suggests the change that improves the photo most, and applies it when tapped.
- **Provini (Contact sheet)**: press the shutter to save a setup, then compare up to four side by side. A verdict says which one shows more detail, less noise and less blur, and why.
- **Manuale (Manual)**:
  - *Lessons*: nine plain-language chapters, each with a small simulator or animation: focal length, aperture, shutter speed, aberrations, pixels, sensor size, sensors and pixels, "reach", and how it all works together.
  - *Optical bench*: how the light from a point reaches the pixels: the Airy disk, the diffraction-limited aperture, critical sampling and the sharpest f-stop, plus a guided demo.
- **Corredo (Kit)**: your own bodies and lenses, with a table showing what mounts on what, and the full JuzaPhoto catalogue with search, filters, sorting and links to the original pages.

## How it works

It is a single HTML page: no server, no install. It runs on phones, tablets and desktops, portrait or landscape, in light and dark mode. Your kit and shots are saved in the browser.

The calculations use basic optics:
- diffraction (Airy disk), resolving power and pixel sampling (Nyquist);
- a simple model of lens aberrations;
- exposure with auto ISO, plus photon and read noise;
- motion blur from the Moon drifting across the sky and from handheld shooting with stabilisation;
- atmospheric turbulence (seeing) for long lenses, in the Moon scene and in the Manual.

They are estimates meant to show differences, not lab measurements.

Camera and lens data: [JuzaPhoto](https://www.juzaphoto.com).
