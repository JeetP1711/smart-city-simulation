# CITYNEXUS

An interactive smart city in the browser. Explore the city, switch its connected systems on and off, and see how the city responds.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

## Explore

| Screen | What it shows |
| --- | --- |
| City view | The animated city, with overlays for mobility, energy, water, environment, waste, health and safety |
| City OS | One status panel for all systems |
| Simulation | Switches for traffic, energy, water, waste, safety and environment |
| Before and after | A conventional city compared with a connected one |
| People | What changes for a student, a worker, a family, a senior and others |
| Timeline | Six phases, from today's city to a future one |

## How it works

The city is drawn on an HTML canvas by a custom renderer in `src/engine/CityRenderer.ts`. React manages the screens, controls and the state of each system, and the renderer redraws the city from that state.

## Getting started

```bash
git clone https://github.com/JeetP1711/smart-city-simulation.git
cd smart-city-simulation
npm install
npm run dev
```

The dev server opens on `http://localhost:3000`. Build with `npm run build`.

The workflow in `.github/workflows/deploy.yml` builds the site for GitHub Pages on every push to `main`. It needs Pages enabled in the repository settings.

## Project structure

```text
src/
  App.tsx         Screen navigation
  components/     One component per screen
  engine/         Canvas city renderer
```

## Note on data

An educational visualization. All figures and city data are simulated.

---

Built by [Jeet Patel](https://github.com/JeetP1711)
