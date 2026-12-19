# Cap customizer – Richardson 258

A web mock-up tool for the Richardson 258 Umpqua rope cap: pick a colorway, choose where the decoration goes, and preview direct embroidery (flat or 3D puff), leather patches (genuine or faux, debossed) and embroidered or woven patches on a real 3D model of the cap.

**Live page:** https://krpitts78.github.io/cap-customizer-models/

## Run it on your computer

It is a plain web page with no build step. Serve the folder with any static server, for example:

```
npx http-server -p 5173 -c-1
```

then open http://localhost:5173/.

## What's in here

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, 3D view, decoration drawing and controls |
| `cap258.glb` | 3D model of the cap, exported from Blender |
| `cap258.json` | The 18 stock colorways |
| `threads.js` | Thread colors from the wholesale-caps.com thread color chart |
| `logo.js` | Default test logo |
| `fabric-258.png` | Fabric weave texture |
| `samples/richardson/` | Richardson patch sample photos (the woven patch texture comes from one) |
| `vendor/` | three.js (3D library) |
