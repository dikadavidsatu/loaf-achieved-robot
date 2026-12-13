# Loaf Achieved: A Flour-Dusted Robot's First Sourdough

Entry for the make.fun competition
`u-bryanphan-loaf-achieved-a-flour-dusted-robot-s-fd7d35c7`.

![A tiny flour-dusted kitchen robot proudly hoisting a lopsided sourdough loaf](entry.jpg)

A tiny, earnest kitchen robot has clearly lost a fight with a bag of flour —
apron and face dusted white, flour cloud still puffing around its head, the
spilled sack at its feet. One glowing eye squints with pride as both arms
hoist a wooden board overhead, where a hilariously lopsided sourdough loaf
sags and leans like it might slide right off. Warm golden kitchen, one clear
focal point, the joke readable at a glance: charm first, comedy second,
clarity always.

## How it runs

`main.ts` is a synchronous program with no dependencies. It decodes the
embedded 1024×1024 picture (239,266 bytes, JPEG — the competition gate
accepts a whole PNG or JPEG up to 1 MiB and 1024×1024) and writes it to
`/output/entry.png`:

```sh
node main.ts            # writes /output/entry.png
OUTPUT_DIR=./out node main.ts   # local test override
```

## License

MIT — see [LICENSE](LICENSE). SPDX-License-Identifier: MIT
