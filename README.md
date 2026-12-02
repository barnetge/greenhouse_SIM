# Greenhouse Effect Simulator

An interactive, browser-based simulation of how greenhouse gases and clouds trap infrared light and warm Earth's surface. Everything is in one file, `index.html`: no build step and no dependencies.

## Run locally

Open `index.html` in any browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel via GitHub

1. Create a new repository on GitHub and push these files to it:
   ```bash
   git init
   git add .
   git commit -m "Greenhouse effect simulator"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/greenhouse-sim.git
   git push -u origin main
   ```
2. In Vercel, choose **Add New → Project** and import the repository.
3. Leave **Framework Preset** set to **Other**. Leave the build command empty and the output directory as the default (the project root).
4. Click **Deploy**. Every push to `main` redeploys automatically.

## Files

- `index.html`: the whole app (HTML, CSS and the JavaScript simulation)
- `vercel.json`: optional Vercel settings (clean URLs, basic headers)

## Following a photon

Click any red wavy infrared photon in the picture, or press **Highlight an infrared photon**, to follow one photon. Its path is drawn in white, and each time a molecule or cloud catches it a numbered marker appears. If it falls back to the ground, it becomes heat and the trail carries on from the next infrared photon the ground gives off. A star marks where it finally escapes to space, and the bar under the picture sums up the trip: how many times it was caught, how many trips back to the ground, and how long it took.

## How the model works

- Sunlight photons enter from the top. Clouds reflect about half the ones that pass through them; the rest reach the ground and add to its heat.
- The ground emits infrared photons at a rate proportional to its stored heat (which corresponds to σT⁴).
- Infrared photons that pass near a CO₂ or H₂O molecule may be absorbed and re-emitted in a random direction. Clouds absorb and re-emit most infrared that passes through them.
- The ground's heat follows the average energy balance of those photon rules: sunlight absorbed in, infrared that finally escapes out. The averages (share of sunlight reaching the ground, share of infrared sent back down) were pre-computed from 60,000 simulated photons for every mix of molecules and clouds, so the temperature is steady instead of jumping with each photon. Temperature is T = 255 K × (H / H₀)^¼.
- Calibration: bare ground with no greenhouse gases comes out at −18 °C. Today's settings (430 ppm CO₂, 50% water vapour, 30% cloud) give 15.0 °C, matching Earth's 2025 average surface air temperature of 14.97 °C (Copernicus/ERA5). Pre-industrial CO₂ (280 ppm) gives about 13.6 °C.
- The simulation starts already settled at the temperature for the current settings.

This is a teaching model, not a climate forecast.
