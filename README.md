# Insurance Scenarios · ARA 3946

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Insurance Scenarios logo">

**Local scenario simulator for personal insurance with side-by-side comparison and charts.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local scenario simulator for personal insurance with side-by-side comparison and charts. The demo is offline and deterministic: same input, same output, every time.

- Scenarios compare assumptions side by side; none of them is a promise of return.
- The assumed rate is typed by you: try cautious and optimistic values to see the range.
- Total contributed is your money; the growth part depends entirely on the assumption.
- Fees and taxes are not in this scenario unless you fold them into the rate.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:39460> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Starting amount** = `1500.0`
- **Monthly contribution** = `300.0`
- **Assumed annual rate (%)** = `4.0`
- **Years in the scenario** = `1.0`

Outputs:

- **Final amount in the scenario**: `5227.85`
- **Total contributed by you**: `5100.0`
- **Growth from the assumed rate**: `127.85`
- **Months simulated**: `12.0`

```console
$ ./bin/ara3946 demo
Insurance Scenarios
{"agent": "ara3946", "name": "Insurance Scenarios", "inputs": [1500.0, 300.0, 4.0, 1.0], "result": [5227.85, 5100.0, 127.85, 12.0]}
$ ./bin/ara3946 calculate 1500.0 300.0 4.0 1.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3946","port":39460}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your financial numbers never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational organization tool only: no personalized financial advice, no bank connection, no promise of return, and no product, investment, loan, tax or insurance recommendation for your case. Every number is one you type, rates are assumptions you choose, and scenarios are arithmetic, not forecasts. Real decisions need your own research and, when it matters, a qualified professional and official sources (bank statements, contracts, tax authority, insurer).

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked financial case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
