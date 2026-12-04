# Kunwar Residence – interactive 3D model

An interactive 3D model of a G+1 residence in Dhangadhi-02, Kailali, built from the architectural drawings (sheets A1–A4) as a single self-contained HTML page using [Three.js](https://threejs.org/).

**Open `index.html` in a browser** (or enable GitHub Pages for this repo) to explore it.

## Features
- Ground and first floors built to the dimensioned structural grid, with walls, doors, windows, stair, light well, balconies and terrace
- Furniture and fittings in every room
- Daylight, golden hour and evening lighting
- Bird's-eye cutaway with a wall-height slider, eye-level walkthrough (WASD / arrow keys), room-by-room focus and a 360° drone view
- Facade designs: As drawn, Terracotta jaali, Travertine & timber, Classical, Charcoal boxes
- Kitchen extension on the open terrace: enclosed or semi-open
- Site: boundary wall, two gate options, parking shelter, septic-zone garden with wall fountain, plants and flowers, roof terrace kitchen garden

## Assumptions
Heights, wall thicknesses, door and window sizes are assumed where the drawings do not give them (1'-6" plinth, 10'-0" floor to floor, 9" outer walls). Facade designs are concepts; any added height, projections or the enclosed terrace (about 130 sq ft of extra built-up area) must be checked with the architect and the municipality.

## Tech
One HTML file. Three.js 0.170 loads from the jsDelivr CDN; every texture is generated in code, so there are no image assets.
