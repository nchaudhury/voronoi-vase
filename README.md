# Voronoi Vase Studio

https://nchaudhury.github.io/voronoi-vase/

Design a 3D-printable Voronoi vase in your browser and download it as an STL. Everything runs locally in the page: no sign-up, no uploads, no server.

![Voronoi Vase Studio](preview.png)

## What it does

- **Draw the shape.** Click and drag spline points to set the profile; the curve is revolved into a vase. A second curve sets wall thickness along the height.
- **Tune the pattern.** Number of cells, line width, hole rounding, evenness, and a size gradient from bottom to top. Shuffle the seed for a new pattern.
- **Close the edges.** With no rim, cells the top edge would cut are removed, so every cell is closed.
- **Wrap the bottom.** The pattern can continue under the base, round a filleted corner. Or choose a solid floor with the same rounded corner, or an open bottom.
- **Look around.** Drag to rotate, scroll or pinch to zoom. Press **R** to reset the view and **O** to start or stop orbiting.
- **Pick up where you left off.** Your last vase is kept in your browser and loads on your next visit.
- **Export.** Download a binary STL in millimetres, Z up, ready for any slicer.

The cells are placed on the actual 3D surface, so they keep their size in millimetres over bulges and necks. Every export is a single closed, manifold mesh.

## Printing tips

- Keep line width at 1.2 mm or more for a 0.4 mm nozzle.
- A Voronoi bottom has holes over open air: use supports, or raise the foot ring so the first layer has a solid band to sit on.
- Fine quality gives smoother hole edges and a larger file.

## Running it

Open `index.html` in any modern browser. It loads three.js and fonts from public CDNs, so it needs an internet connection.
