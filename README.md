# XENO bench

Reproducible benchmarks on real corpora: the numbers behind the XENO claims,
plus the ones still missing.

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## What is here

| Script | What |
|---|---|
| `bench_py.py` | BF16 codec vs zlib -9 / lzma on the same bytes (bit-exact asserted) |
| `bench_js.mjs` | Node: XENO v7 tiers vs raw BF16->F32 conversion |
| `bench_video.py` | screen-video codec vs FFV1 / utvideo / x264rgb |

## Current numbers (2C/4T i7-7660U)

```
gaussian BF16 weights : XENO 66.17% | zlib-9 79.46% | lzma 71.76%
uniform random BF16   : XENO 100.05% (raw escape)
screen video          : 3.60% of raw vs FFV1 16.2%
web point cloud T2    : 577 KiB of 768 KiB BF16, decode at parity with reuse
```

## What is still missing (honest)

- **Real model corpora**: Qwen2.5-0.5B, Llama-3.2-1B in BF16/safetensors.
- **End-to-end perplexity / loss** for the Q6/Q8 formats (the notebook cell was
  never executed).
- A public 3DGS / ScanNet / Mixamo shootout versus Draco / Meshopt / Oodle.
- GPU benchmarks (blocked: no GPU here).

## Notes

- Ratios and `memcmp` are machine-independent; GB/s are not.
- Every benchmark asserts bit-exactness before printing a ratio.

## Verified here (Windows, Python 3.10.4, numpy 2.2.6, Node 24.13.0)

- `bench_py.py` runs (with `PYTHONPATH` pointing at the xenocodec repo for
  `xeno_py`): gaussian `XENO 66.17% | zlib-9 79.46% | lzma 71.76%`, uniform
  random `100.05%`, every roundtrip bit-exact. The `proof.png` row is skipped
  when `data/proof.png` is absent (it used to raise `FileNotFoundError`).
- `bench_js.mjs` is **blocked**: it imports `./xeno_decode.js`, which is not in
  this repository (`ERR_MODULE_NOT_FOUND`).
- `bench_video.py` is **blocked**: it loads a sibling `player.py` (not in this
  repo; the one in xeno-video imports `xeno_video.dll`, which is not shipped)
  and needs a video file.

## License

MIT.
