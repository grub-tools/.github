# grub

A simple, local-first calorie tracker. No accounts, no cloud, no subscriptions.

grub stores everything in a local SQLite database and uses [OpenFoodFacts](https://openfoodfacts.org) — a free, community-maintained food database — so your data stays on your machine, where it belongs.

## What it does

- Scan barcodes to look up nutrition info via OpenFoodFacts
- Track meals across breakfast, lunch, dinner, and snacks
- Get daily summaries for calories, protein, carbs, fat, and fiber
- Cache foods locally for offline use
- Define recipes in [Cooklang](https://cooklang.org) format
- Run a local REST API for mobile app access
- Pipe JSON output into your own scripts and tools

## Install

```sh
cargo install grub
```

## Projects

| Repository | Description |
|---|---|
| [grub](https://github.com/grub-tools/grub) | Main repo — Rust workspace with the core library, CLI, and website |

The `grub-core` library crate is also [published on crates.io](https://crates.io/crates/grub-core) for use in your own projects.

## Contributing

Contributions are welcome! Check out the [contributing guide](https://github.com/grub-tools/grub/blob/main/CONTRIBUTING.md) to get started.

## License

grub is open source under the [MIT License](https://github.com/grub-tools/grub/blob/main/LICENSE).
