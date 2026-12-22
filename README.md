# Sun pillar

A sun pillar is the vertical streak of light that sometimes stands over a low Sun in winter. This page shows where it comes from: flat ice crystals fall almost level and reflect the Sun towards you.

**[Open the simulation](https://astronomer-alkor.github.io/sun-pillar/)** and move the slider. It works on a phone too.

![The same scene with crystals tilted by 0.5 and by 6 degrees](preview.jpg)

*Left: the tilt spread is 0.5°. Right: 6°. The more the crystals wobble, the taller the pillar.*

## How it works

The pillar is not drawn. Its shape, width and height are nowhere in the code.

There are up to 800,000 crystals in the air. In every frame the vertex shader reflects the line of sight off the face of each one and checks whether the reflected ray hits the disc of the Sun. If it does, the crystal flashes, with a brightness that depends on the Fresnel reflection of ice, the visible area of the face and the distance. All those flashes add up to the pillar.

- The Sun is 1.2° above the horizon, and its disc has its real angular size.
- Tilts are Gaussian. The slider sets their standard deviation, from 0.5° to 6°.
- If the GPU is slow, the number of crystals drops and the total light stays the same.
- 520 crystals are drawn larger than life, so that you can see their shape.

It is one HTML file with WebGL 2 and no dependencies. To run it locally, open `index.html`.

The simulation was written by Claude Opus 5.6 from a single prompt. The English version and the larger slider for phones were added later.

## License

[MIT](LICENSE)
