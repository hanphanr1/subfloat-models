# Third-Party Notices and Attribution

This repository distributes pre-converted **OPUS-MT** translation model packs for SubFloat.
The documentation and manifest metadata in this repository are released under the MIT Licence (see `LICENSE`).
The model weights themselves remain under their respective upstream open licences listed below.

## OPUS-MT Translation Models

The original translation models were created by the **Language Technology Research Group at the University of Helsinki**
(Jörg Tiedemann and the OPUS-MT contributors) and published under `Helsinki-NLP/opus-mt-*`.

| Pack | Upstream Model | Pinned Revision | Licence |
|---|---|---|---|
| `opus-mt-en-vi` | <https://huggingface.co/Helsinki-NLP/opus-mt-en-vi> | `989c9fb9ec63987901022baf0182dcec3e149be6` | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) |
| `opus-mt-vi-en` | <https://huggingface.co/Helsinki-NLP/opus-mt-vi-en> | `c8d2853e77f5fae31124d993e0b35176b1c8914e` | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) |
| `opus-mt-ja-en` | <https://huggingface.co/Helsinki-NLP/opus-mt-ja-en> | `0770961a39ba6bd66305b149c3f4110bcafca2e6` | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) |
| `opus-mt-ko-en` | <https://huggingface.co/Helsinki-NLP/opus-mt-ko-en> | `e42d1f41b66194e6d10512f8a27bebc1f4f5097e` | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) |
| `opus-mt-zh-en` | <https://huggingface.co/Helsinki-NLP/opus-mt-zh-en> | `cf109095479db38d6df799875e34039d4938aaa6` | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) |

### CC-BY-4.0 Attribution and Statement of Changes

- **Attribution:** "OPUS-MT" models © Language Technology Research Group at the University of Helsinki, licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) (for `opus-mt-zh-en`) and [Apache License 2.0](https://spdx.org/licenses/Apache-2.0.html) (for `opus-mt-en-vi`, `opus-mt-vi-en`, `opus-mt-ja-en`, `opus-mt-ko-en`).
- **Changes made:** The original PyTorch/Transformers model weights were converted to the [CTranslate2](https://github.com/OpenNMT/CTranslate2) (`v4.9.2`, MIT Licence) binary format and quantised to `int8` (`--quantization int8`). The SentencePiece tokeniser files (`source.spm`, `target.spm`) are redistributed unchanged. No fine-tuning or training-data modifications were performed.
- **Academic reference:** Jörg Tiedemann and Santhosh Thottingal, *"OPUS-MT — Building open translation services for the World"*, Proceedings of the 22nd Annual Conference of the European Association for Machine Translation (EAMT 2020), pp. 479–480.

## Conversion Toolchain

- **CTranslate2** (`v4.9.2`) — MIT Licence, Copyright (c) 2018– SYSTRAN; Copyright (c) 2019– The OpenNMT Authors.
- **SentencePiece** — Apache-2.0 Licence, Copyright Google LLC.
