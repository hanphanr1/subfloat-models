# SubFloat Models

Pre-converted **OPUS-MT** (`CTranslate2 4.9.2`, `int8` quantised) local translation packs for [SubFloat](https://github.com/hanphanr1/subfloat) (`v0.1.x`).

Model weights are distributed as GitHub Release assets under pinned release tags (never committed to git history). Each release provides:
- **Individual pack files** (`opus-mt-<pair>--<file>`), downloaded directly by SubFloat's resumable SHA-256-verified downloader into `<models>/opus-mt-<pair>/`.
- **Pack archives** (`opus-mt-<pair>-ct2-int8.tar.gz`) for manual or offline installation.
- **`MANIFEST.json`** containing exact byte sizes, SHA-256 digests, upstream pinned revisions, and release URLs.

## Release `models-opus-mt-v1`

- **Compatible SubFloat versions:** `v0.1.x`
- **Converter:** `ctranslate2==4.9.2`, `--quantization int8`, SentencePiece models (`source.spm`, `target.spm`) copied unchanged.

### Pack archives

| Pack | Upstream model & pinned revision | Licence | Archive size (bytes) | Archive SHA-256 |
|---|---|---|---:|---|
| `opus-mt-en-vi` | [`Helsinki-NLP/opus-mt-en-vi@989c9fb9ec`](https://huggingface.co/Helsinki-NLP/opus-mt-en-vi/tree/989c9fb9ec63987901022baf0182dcec3e149be6) | Apache-2.0 | 64,806,489 | `82555678b7812517439867d83ff000045571907e7c6dcc7bea643ca9b0321910` |
| `opus-mt-vi-en` | [`Helsinki-NLP/opus-mt-vi-en@c8d2853e77`](https://huggingface.co/Helsinki-NLP/opus-mt-vi-en/tree/c8d2853e77f5fae31124d993e0b35176b1c8914e) | Apache-2.0 | 62,191,691 | `c08b655e1efe41b743ab8e7880eb7360830c97640ed6917fbe017b6882aada3d` |
| `opus-mt-ja-en` | [`Helsinki-NLP/opus-mt-ja-en@0770961a39`](https://huggingface.co/Helsinki-NLP/opus-mt-ja-en/tree/0770961a39ba6bd66305b149c3f4110bcafca2e6) | Apache-2.0 | 64,740,365 | `339e503cacb81508ff4eba54e13c45c010aab85482e5575aeb67332c1fd8c7e0` |
| `opus-mt-ko-en` | [`Helsinki-NLP/opus-mt-ko-en@e42d1f41b6`](https://huggingface.co/Helsinki-NLP/opus-mt-ko-en/tree/e42d1f41b66194e6d10512f8a27bebc1f4f5097e) | Apache-2.0 | 68,213,644 | `7e0145e3c83c620204ba79801d76e88592702d4864a1e8df8d6cd9161e931ab0` |
| `opus-mt-zh-en` | [`Helsinki-NLP/opus-mt-zh-en@cf10909547`](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en/tree/cf109095479db38d6df799875e34039d4938aaa6) | CC-BY-4.0 | 70,735,349 | `95b7919fa56f09c433da5c7f54fc4dcff40a2215ee5a4edfb5d7c3609d5c3a6f` |

### Individual pack files

| Pack | File | Release asset | Size (bytes) | SHA-256 |
|---|---|---|---:|---|
| `opus-mt-en-vi` | `config.json` | `opus-mt-en-vi--config.json` | 223 | `8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af` |
| `opus-mt-en-vi` | `model.bin` | `opus-mt-en-vi--model.bin` | 73,683,315 | `1d18bc1c4fa11ac7535cf62e9e4cf2fc437666368e9c2e15263fee0dea101b26` |
| `opus-mt-en-vi` | `shared_vocabulary.json` | `opus-mt-en-vi--shared_vocabulary.json` | 935,068 | `5f2a279e57b170f567fb605bd44fb40f8ed22f73a06648eefa9b877831e95a3e` |
| `opus-mt-en-vi` | `source.spm` | `opus-mt-en-vi--source.spm` | 808,612 | `fdd9ab486ca8ea060967105e30db7d8928729c78a67448711d2dd7c3153b37cd` |
| `opus-mt-en-vi` | `target.spm` | `opus-mt-en-vi--target.spm` | 756,198 | `fb8ad63c818f073c246952c91b2cb1f16aa30728bf51b5c179b8481bc0e20bb5` |
| `opus-mt-vi-en` | `config.json` | `opus-mt-vi-en--config.json` | 223 | `8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af` |
| `opus-mt-vi-en` | `model.bin` | `opus-mt-vi-en--model.bin` | 73,711,395 | `5e2c12db02a70df47266bda2bec237a05cbbadc02e636d59603647d05b5ec379` |
| `opus-mt-vi-en` | `shared_vocabulary.json` | `opus-mt-vi-en--shared_vocabulary.json` | 936,003 | `1a261fb75cbe05d3f184b74199aecb8c764859d1324dd3203f080f3c181b4db5` |
| `opus-mt-vi-en` | `source.spm` | `opus-mt-vi-en--source.spm` | 756,168 | `9deb4f9e7bebd3876f4bf238a9eb52f2f95a1fba2210a4a8239167c55c15e67d` |
| `opus-mt-vi-en` | `target.spm` | `opus-mt-vi-en--target.spm` | 808,853 | `629182070d11db929990c603779345a11743b749f6586f224829303fa979c138` |
| `opus-mt-ja-en` | `config.json` | `opus-mt-ja-en--config.json` | 223 | `8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af` |
| `opus-mt-ja-en` | `model.bin` | `opus-mt-ja-en--model.bin` | 77,339,435 | `94ea549b9aaca8b4899d8406f8323c1c558874534ba629659af9874c63bbdf63` |
| `opus-mt-ja-en` | `shared_vocabulary.json` | `opus-mt-ja-en--shared_vocabulary.json` | 1,208,862 | `c6e7f9988e5fe15c59ed331ce2d7c3dd551e70add8efc09f839f5a48168da4d6` |
| `opus-mt-ja-en` | `source.spm` | `opus-mt-ja-en--source.spm` | 781,853 | `d0b5c3b10b5959f056ff2c86e2f2356129242ff1fc72d3a4a34d6a8c0eee4e57` |
| `opus-mt-ja-en` | `target.spm` | `opus-mt-ja-en--target.spm` | 801,883 | `35d89c704e270d441fade716a3931d49c43179400682edcca7f180694982a2f6` |
| `opus-mt-ko-en` | `config.json` | `opus-mt-ko-en--config.json` | 223 | `8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af` |
| `opus-mt-ko-en` | `model.bin` | `opus-mt-ko-en--model.bin` | 79,567,635 | `777822da53524112be3b198dfbe59026d4de04f68175d1ba1ddfd9d0361c4cca` |
| `opus-mt-ko-en` | `shared_vocabulary.json` | `opus-mt-ko-en--shared_vocabulary.json` | 1,405,962 | `598510ee69f4cbdaeed42f5a583f0a1260b175199a277ef79b2504ffac1565de` |
| `opus-mt-ko-en` | `source.spm` | `opus-mt-ko-en--source.spm` | 841,805 | `c9496f7c2be9aecb84c751ae9f35a875915dde8e3892f652a5c76811ab2a0f49` |
| `opus-mt-ko-en` | `target.spm` | `opus-mt-ko-en--target.spm` | 813,126 | `f1531ac8576fe64267dfca0dc33950a6e9a2d3fd9e05346558ad7ea5ee0e65bf` |
| `opus-mt-zh-en` | `config.json` | `opus-mt-zh-en--config.json` | 223 | `8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af` |
| `opus-mt-zh-en` | `model.bin` | `opus-mt-zh-en--model.bin` | 79,567,635 | `e4955858cae9542bef37424a9b79720e3db2f32501fe62264c0cd3eac6319777` |
| `opus-mt-zh-en` | `shared_vocabulary.json` | `opus-mt-zh-en--shared_vocabulary.json` | 1,303,998 | `acbf13516c56af2bb78ebdb770c2e4648fd8232ddd17af75298119cbfa7ee33d` |
| `opus-mt-zh-en` | `source.spm` | `opus-mt-zh-en--source.spm` | 804,677 | `e27a3a1b539f4959ec72ea60e453f49156289f95d4e6000b29332efc45616203` |
| `opus-mt-zh-en` | `target.spm` | `opus-mt-zh-en--target.spm` | 806,530 | `6a881f4717cd7265f53fea54fd3dc689c767c05338fac7a4590f3088cb2d7855` |

## Release `models-opus-mt-v2`

- **Pack:** `opus-mt-tc-big-en-vi`, the higher-quality English→Vietnamese pack ("Offline Enhanced"). `opus-mt-en-vi` from `models-opus-mt-v1` stays the light pack.
- **Upstream:** [`Helsinki-NLP/opus-mt-tc-bible-big-deu_eng_fra_por_spa-aav@aec1379639`](https://huggingface.co/Helsinki-NLP/opus-mt-tc-bible-big-deu_eng_fra_por_spa-aav/tree/aec137963e3ab577a43692b5f0ebbefa285898c3), a multilingual transformer-big model (FLORES-200 devtest eng→vie: 42.4 BLEU, chrF 0.598), downloaded from the upstream repository at the pinned commit.
- **Converter:** `tools/scripts/export-opus-mt-tc-big-en-vi.py` in `hanphanr1/subfloat` (`ctranslate2==4.9.2`, `transformers==4.57.6`, `--quantization int8`); vocabulary **unpruned**; SentencePiece models copied unchanged. A second run from scratch reproduced every file byte for byte.
- **Output language:** the pack serves several Austro-Asiatic target languages; SubFloat selects Vietnamese with the source prefix token `>>vie<<` (vocabulary id 1398), which needs the `subfloat_ct2` native library ABI 2 or later.
- **Compatible SubFloat versions:** `v0.1.x` with native ABI 2. Older builds ignore this pack and keep using `opus-mt-en-vi`.
- **Manifest:** [`MANIFEST-models-opus-mt-v2.json`](MANIFEST-models-opus-mt-v2.json) (also attached to the release as `MANIFEST.json`).

### Pack archive

| Pack | Licence | Archive | Size (bytes) | SHA-256 |
|---|---|---|---:|---|
| `opus-mt-tc-big-en-vi` | Apache-2.0 | `opus-mt-tc-big-en-vi-ct2-int8.tar.gz` | 217,973,288 | `0ee7e48ed54b40e40d2c83d5dc7a6e85b897b9d453b5297d0c57cef7a05f348d` |

### Individual pack files

| Pack | File | Release asset | Size (bytes) | SHA-256 |
|---|---|---|---:|---|
| `opus-mt-tc-big-en-vi` | `config.json` | `opus-mt-tc-big-en-vi--config.json` | 223 | `8f6496adfc930cbfecbe8281112197705c488fab47d34b4829b06d7f478909af` |
| `opus-mt-tc-big-en-vi` | `model.bin` | `opus-mt-tc-big-en-vi--model.bin` | 241,076,707 | `08aead1e2cb5ef7bf638d7cd652fa9d87555b69928acc16081ff484c61d8281d` |
| `opus-mt-tc-big-en-vi` | `shared_vocabulary.json` | `opus-mt-tc-big-en-vi--shared_vocabulary.json` | 1,330,901 | `300956372650967f42f1d77fb4b8d5ebfd768735f583ae2e0c37407299a21862` |
| `opus-mt-tc-big-en-vi` | `source.spm` | `opus-mt-tc-big-en-vi--source.spm` | 803,648 | `42cc250d301ef587fcb7af9c7c5d4651ccb4f9a69deb0ebcc29f9e55e3bb8ca6` |
| `opus-mt-tc-big-en-vi` | `target.spm` | `opus-mt-tc-big-en-vi--target.spm` | 888,156 | `cb53816a56d71f4a8b3ccf5f3e6ada62b1107acae9c90b7b4c792108a9bc520e` |

## Verification

Every asset in `models-opus-mt-v1` and `models-opus-mt-v2` is verified against its release `MANIFEST.json` by SHA-256. SubFloat verifies each downloaded file's exact byte size and full SHA-256 digest before atomically installing the pack directory.

## Licensing and Attribution

See [`NOTICE.md`](NOTICE.md) and [`LICENSE`](LICENSE) for full upstream attributions and licence terms (Apache-2.0 and CC-BY-4.0).
