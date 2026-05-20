# paperanywhere-sim

Desktop simulator for paperanywhere. Runs the device runtime
([`paperanywhere-runtime`](https://github.com/paperanywhere/firmware/tree/main/crates/runtime))
against a virtual UC8179 panel rendered into an egui window. Same byte-
exact protocol the firmware would emit, so anything that works here
works on a real reTerminal — and vice versa.

## Run

```bash
cargo run --release
```

Connects to the backend at `http://localhost:8080` by default. Override
with environment variables:

```bash
PA_BACKEND_URL=http://10.0.1.109:8080 PA_DEVICE_TOKEN=... cargo run
```

## Architecture

The sim consumes the same shared crates the firmware does, via git deps:

| Crate | Source | Role |
|---|---|---|
| `paperanywhere-ports` | [firmware](https://github.com/paperanywhere/firmware/tree/main/crates/ports) | trait surface (WifiLink / HttpTransport / NvsStore / EpaperPanel / …) |
| `paperanywhere-runtime` | [firmware](https://github.com/paperanywhere/firmware/tree/main/crates/runtime) | the polling state machine the firmware drives |
| `paperanywhere-panel-uc8179` | [firmware](https://github.com/paperanywhere/firmware/tree/main/crates/panel-uc8179) | UC8179 driver (used here against fake SPI/GPIO transports) |
| `paperanywhere-boot-screen` | [firmware](https://github.com/paperanywhere/firmware/tree/main/crates/boot-screen) | SVG → panel-native bytes rasteriser |
| `paperanywhere-compositor` | [firmware](https://github.com/paperanywhere/firmware/tree/main/crates/compositor) | status-bar + main-region layered framebuffer |

Local impls under `src/`:
- `ports.rs` — `SimWifi`, `SimHttp` (reqwest), `SimNvs` (JSON file), `SimSleeper`, `SimFirmwareUpdater`
- `panel.rs` — `VirtualPanel` (fake SPI + GPIO that recovers the UC8179 framebuffer into the egui canvas)
- `app.rs` — the egui application (panel surface + status side panel + log console)

## Sibling-checkout dev

If you have `paperanywhere/firmware` cloned next to this repo (e.g.
inside `paperanywhere/devenv`), point cargo at the local copy instead
of fetching from github on every `cargo update`:

```toml
# in this repo's Cargo.toml (or .cargo/config.toml as a patch override)
[patch."https://github.com/paperanywhere/firmware"]
paperanywhere-ports        = { path = "../firmware/crates/ports" }
paperanywhere-runtime      = { path = "../firmware/crates/runtime" }
paperanywhere-panel-uc8179 = { path = "../firmware/crates/panel-uc8179" }
paperanywhere-boot-screen  = { path = "../firmware/crates/boot-screen" }
paperanywhere-compositor   = { path = "../firmware/crates/compositor" }
```

Edits to the shared crates then hot-reload in the sim build without
needing a push to firmware/main.

## License

MIT OR Apache-2.0
