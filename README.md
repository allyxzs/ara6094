# Walking & Cycling Mobility Guide · ARA 6094

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6094/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6094/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Walking & Cycling Mobility Guide logo">

**Safety guide for pedestrians and cyclists.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Safety guide for pedestrians and cyclists. The demo is offline and deterministic: same input, same output, every time.

- Be predictable before being brave: signal turns, hold your line, and assume drivers have not seen you until eye contact says otherwise.
- Lights and reflectors are cheap insurance: a white front light, a red rear light and reflective bands on moving ankles.
- The door zone is real: ride a door's width from parked cars, even when the painted lane invites you closer.
- Educational guide only: it does not replace traffic law, a qualified instructor or emergency services. In an emergency, call the emergency services.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60940> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Safety topics to review** = `40.0`
- **Topics already reviewed** = `14.0`
- **Topics reviewed per week** = `2.0`
- **Weeks of review** = `10.0`

Outputs:

- **Still to review**: `26.0`
- **Needed per week**: `2.6`
- **Projected reviewed**: `34.0`
- **Progress so far (%)**: `35.0`

```console
$ ./bin/ara6094 demo
Walking & Cycling Mobility Guide
{"agent":"ara6094","name":"Walking & Cycling Mobility Guide","inputs":[40.0,14.0,2.0,10.0],"result":[26.0,2.6,34.0,35.0]}
$ ./bin/ara6094 calculate 40.0 14.0 2.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6094","port":60940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Lights and reflectors are cheap insurance: a white front light, a red rear light and reflective bands on moving ankles.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
