# Exposure, built by a dark factory

Team: Icharu (solo). Track: exposure, Dark Factory Hackathon
(Starfield Labs x BAND), 14 to 21 December 2026.

Exposure tracks which software an organization's deployments run,
which published advisories that software is exposed to, and which
upgrades to make each day with the maintenance slots available. The
service in each `stage-N/` folder is a complete, buildable service for
that stage, extending the folder before it.

The service code is not hand-written. A band of four coding-agent
seats in BAND Desktop plans, builds, reviews, and packages it from
the stage specifications, with no steering during the submitted run.
This file and `FACTORY.md` are the human-written parts, as the rules
require.

## How to read this repository

- `FACTORY.md` - the seats, the design choices and what they cost, how
  the factory catches bad work, and how to stand it up yourself.
- `mandates/` - one generic mandate per seat, named after the seat.
  Each starts with the harness and model that seat ran.
- `room.json` - the full BAND room session that produced the code,
  downloaded unchanged from the BAND console.
- `usage.json` - model token usage for the run.
- `stage-1/` to `stage-4/` - one folder per completed stage. Each has
  its own `Dockerfile`, `RUN.md`, and source, and builds and runs from
  a clean container with no outbound network.

## Run a stage

Follow that folder's `RUN.md`. In short: build the image, start it
with `-e PORT=<port>` and a port mapping, then talk HTTP to it.
`GET /health` answers once the service is ready.

## Status

This repository is being prepared for the submitted run. Stage
folders, `room.json`, and `usage.json` land here as the band produces
them. Anything not yet present has not happened yet; the run record
in `FACTORY.md` says exactly where things stand.
