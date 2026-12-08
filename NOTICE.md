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

## OPUS-MT tc-bible-big Translation Model (`models-opus-mt-v2`)

| Pack | Upstream Model | Pinned Revision | Licence |
|---|---|---|---|
| `opus-mt-tc-big-en-vi` | <https://huggingface.co/Helsinki-NLP/opus-mt-tc-bible-big-deu_eng_fra_por_spa-aav> | `aec137963e3ab577a43692b5f0ebbefa285898c3` | [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) |

- **Attribution:** `opus-mt-tc-bible-big-deu_eng_fra_por_spa-aav` was developed by the **Language Technology Research Group at the University of Helsinki** (OPUS-MT, released 2024-05-29) and is licensed under the [Apache License 2.0](https://spdx.org/licenses/Apache-2.0.html). Its training data comes from [OPUS](https://opus.nlpl.eu/) (Tatoeba Challenge v2023-09-26), back-translations and the JHU Bible corpus.
- **Funding acknowledgement (from the upstream model card):** The work is supported by the [HPLT project](https://hplt-project.org/), funded by the European Union's Horizon Europe research and innovation programme under grant agreement No 101070350, with computational resources from [CSC -- IT Center for Science](https://www.csc.fi/), Finland, and the [EuroHPC supercomputer LUMI](https://www.lumi-supercomputer.eu/).
- **Changes made:** The upstream PyTorch/Transformers weights were converted to the CTranslate2 (`v4.9.2`, MIT Licence) binary format and quantised to `int8`; the vocabulary was not pruned. The SentencePiece tokeniser files (`source.spm`, `target.spm`) are redistributed unchanged. No fine-tuning or training-data modifications were performed.
- **Academic references:** Jörg Tiedemann, Mikko Aulamo, Daria Bakshandaeva, Michele Boggia, Stig-Arne Grönroos, Tommi Nieminen, Alessandro Raganato, Yves Scherrer, Raúl Vázquez and Sami Virpioja, *"Democratizing neural machine translation with OPUS-MT"*, Language Resources and Evaluation 58, 713–755 (2023), doi:10.1007/s10579-023-09704-w; Jörg Tiedemann and Santhosh Thottingal, *"OPUS-MT — Building open translation services for the World"*, EAMT 2020; Jörg Tiedemann, *"The Tatoeba Translation Challenge — Realistic Data Sets for Low Resource and Multilingual MT"*, WMT 2020.

## Conversion Toolchain

- **CTranslate2** (`v4.9.2`) — MIT Licence, Copyright (c) 2018– SYSTRAN; Copyright (c) 2019– The OpenNMT Authors.
- **SentencePiece** — Apache-2.0 Licence, Copyright Google LLC.
- **Transformers** (`v4.57.6`, conversion of `models-opus-mt-v2` only) — Apache-2.0 Licence, Copyright The Hugging Face Team.
