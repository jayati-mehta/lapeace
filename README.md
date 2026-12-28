<img src="assets/icon.svg" width="64" height="64" alt="">

# La Peace - Making AI Speech Recognition Fairer

A public website about English speech recognition and Mississauga language communities, built with React, TypeScript and Vite.

## Sheridan Datathon 2026

La Peace is a collaborative project exploring English speech recognition across Mississauga language communities, with a research dashboard and Call Check interface.

**Team:** Jayati Mehta, Bahar Hakimpour, Murtada Lakhdar and Hisham Ahmad.

- [Original team repository](https://github.com/MurtLK/lapeace)
- [Live website](https://lapeace-tau.vercel.app/)

This portfolio fork preserves the original team's work and attribution. The project is a team achievement, not an individual implementation.

## Run the website

```sh
npm --prefix web ci
npm run dev
```

Open [the homepage](http://127.0.0.1:5173/). Open dashboard opens the LAPEACE research workspace as a full page. `npm run dev` starts both Vite on port 5173 and the Node backend on port 8787.

The integrated dashboard comes from `origin/hisham/wire-site`; the backend comes from `origin/hisham/backend`. See [dashboard setup](docs/dashboard/INTEGRATION.md). Transcript analysis works from bundled CSV files. All 468 recordings have bundled, compressed web previews with source attribution. Census has a bundled snapshot. Provider credentials stay on the backend. Live Call Check requires separate server-side configuration.

## Portfolio fork dashboard guidance

The overview separates group mean bars from individual recording variation and includes the recording count, metric definitions and a data driven summary of the current selection. The original team scoring, datasets, audio provenance, review workflow and project attribution remain unchanged. This is an enhancement in Jayati's portfolio fork, not a change to the original team repository.

## Verification

```sh
npm run typecheck
npm test
npm run build
```

See the [PRD](docs/frontend/PRD.md), [frontend specification](docs/frontend/spec.md) and [design direction](DESIGN.md). 

## Vercel

Import this repository using its root directory. Build settings and dashboard refresh routing are in `vercel.json`. See [deployment setup](docs/dashboard/VERCEL.md) for the optional backend connection and offline limits.
