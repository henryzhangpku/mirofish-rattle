# MiroFish in Rattle · Market simulation lab

**[How far can a rumor travel?](https://henryzhangpku.github.io/mirofish-rattle/)**

Seed an opinion in a network of 100 simulated investors. Watch neighboring groups influence each other across 30 rounds. Runs in your browser without registration, installation or API keys. [Open the interactive lab →](https://henryzhangpku.github.io/mirofish-rattle/)

## Try an experiment

Set peer influence to zero. The initial group cannot grow. Then raise influence to 100% and watch the boundary move. Copy a scenario link or download all 31 observations as CSV.

## Model and limits

A ring of 100 simulated people starts with one contiguous group of believers. In each simultaneous round, a skeptic adopts if the fraction of believers among six nearby neighbors times the influence setting reaches their fixed personal threshold (12–45%). Believers stay convinced. The rules are deterministic. No LLM, actual news, or price forecast is involved.

The [Rattle source and test](src/model.rt) use [Anthropic’s Rust dialect](https://github.com/anthropics/rattle/tree/main/rattle/tests/dialect). The build removes the dialect attribute and compiles with rustc to WebAssembly. Native Rattle compilation and formal verification have not been established.

## Rebuild

Install a current Rust toolchain, then run

```sh
rustup target add wasm32-unknown-unknown
./build.sh
```

This runs the model test and rebuilds docs/model.wasm. Serve docs/ over HTTP to preview locally. The first and second controls accept integer values from 1 to 50 and 0 to 100, respectively.

## Credits

[ 666ghj/MiroFish ](https://github.com/666ghj/MiroFish) inspired the topic. [Anthropic’s Rattle](https://github.com/anthropics/rattle) provides the language design. This independent educational model is an original implementation of a small example. It does not reproduce the upstream platform, use its code or imply endorsement. Fictional data only. No trades or live models.

[Awesome Rattle Finance](https://github.com/henryzhangpku/awesome-rattle-finance) · [Browse all labs](https://henryzhangpku.github.io/awesome-rattle-finance/) · [Apache 2.0](LICENSE)
