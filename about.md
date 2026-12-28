# About Wickra Playground

Run one StrategySpec live, side by side, byte-identical in Rust, JS, Go and Python — entirely in your browser, with no backend.

## What it does

The playground takes one `StrategySpec` and runs it four times over the same candles: compiled to WebAssembly from Rust, driven from JavaScript over that WASM, driven from Go over it, and driven from Python through Pyodide. It then shows the four reports side by side.

## Why it exists

Cross-language consistency is easy to assert and hard to show. Four independent runtimes producing the same report, live and in front of you, is the demonstration — not a paragraph in a README.

## Where it runs

The app itself is at [play.wickra.org](https://play.wickra.org). This site is
the page about it; the playground is the thing, and it runs entirely in the
browser tab you open it in.

## Open source

The app is a TypeScript front-end you can build and host yourself, from
[wickra-lib/wickra-playground](https://github.com/wickra-lib/wickra-playground). License:
[MIT](https://github.com/wickra-lib/wickra-playground/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-playground/blob/main/LICENSE-APACHE).

## Disclaimer

Four matching reports show that the languages agree, not that the strategy is worth running.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.
