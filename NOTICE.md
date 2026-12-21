# BirdBox Live licensing notice

Copyright (c) 2025-2026 BirdNET-Team

This file explains which license applies to which part of BirdBox Live, in this
repository and in the app as it is deployed. The license texts themselves
([LICENSE](LICENSE), and the license files of the models named below) are
authoritative.

## Summary

- **BirdBox Live's own code is MIT.** Source code, scripts, styles, pages,
  translations and documentation written by BirdNET-Team and contributors are
  licensed under the [MIT License](LICENSE), unless the table below says otherwise.
- **The models are not part of this repository.** `scripts/fetch-models.mjs`
  downloads them at build time, from pinned sources, checked by SHA-256, and the
  build serves them with the app (`models/` on the deployed site). Each keeps its
  own license:
  - **BirdNET+ V3.0** (audio model, labels, common names): Apache License 2.0,
    with an acceptable use policy.
  - **BirdNET+ Geomodel V4.0**: Apache License 2.0, with an acceptable use policy.
  - **BirdBox 2.3 (Just-Bird-N)**: Apache License 2.0 (see BirdBox's
    [licensing notice](https://github.com/birdnet-team/BirdBox/blob/main/NOTICE.md)).
- **No AGPL-3.0.** Since BirdBox 2.3, no part of the app, models included, is under
  the AGPL-3.0, so the deployed app is not either. Each part keeps its own license.

Earlier revisions keep the terms they were published with. Up to v0.4.36 the app
served BirdBox 2.2's YOLO11 weights, licensed under the AGPL-3.0, which applied to
the deployed app as a whole. Revisions before the switch to BirdNET+ V3.0 contained
the BirdNET V2.4 models. Neither is part of the app any more, and this notice does
not cover them.

## License by path

| Path | License | Notes |
|---|---|---|
| Everything authored by BirdNET-Team and contributors not listed below (`public/`, `src/`, `scripts/`, `tests/`, `.github/`, configuration) | MIT | |
| Files in `public/js/birdbox/` and `public/js/birdnet/`, and `scripts/fetch-models.mjs`, ported from other BirdNET-Team projects | MIT | Each file says where it comes from: the [BirdNET website](https://github.com/birdnet-team/birdnet-website) (MIT), [BirdNET Live](https://github.com/birdnet-team/birdnet-live-app) (MIT) and BirdBox's demo (MIT). All Copyright (c) BirdNET-Team. Code only: none of them contains model weights. |
| `models/v3/` on the deployed site | Apache-2.0, with an acceptable use policy | BirdNET+ V3.0, BirdNET Live's build, from [birdnet-live-app](https://github.com/birdnet-team/birdnet-live-app) at the commit pinned in `scripts/fetch-models.mjs`. See its [`MODEL_LICENSE`](https://github.com/birdnet-team/birdnet-live-app/blob/main/MODEL_LICENSE) and [`ACCEPTABLE_USE.md`](https://github.com/birdnet-team/birdnet-live-app/blob/main/ACCEPTABLE_USE.md). The model is unchanged; `labels.json` and `names/` are its labels and common names, rearranged. |
| `models/geo/` on the deployed site | Apache-2.0, with an acceptable use policy | BirdNET+ Geomodel V4.0, from its [release v4.0](https://github.com/birdnet-team/geomodel/releases/tag/v4.0); see `LICENSE-MODELS.md` and `ACCEPTABLE_USE.md` there. The model is unchanged; `index.json` maps its outputs to the audio model's labels. |
| `models/birdbox/` on the deployed site | Apache-2.0 | BirdBox 2.3 (Just-Bird-N, FP16, ONNX), from [BirdBox](https://github.com/birdnet-team/BirdBox) release v2.3.0, at the commit pinned in `scripts/fetch-models.mjs`: a DEIM-D-FINE-N detector, fine-tuned by BirdNET-Team from the Apache-2.0 COCO checkpoint of [DEIM](https://github.com/Intellindust-AI-Lab/DEIM) (Copyright (C) INTELLINDUST INFORMATION TECHNOLOGY (SHENZHEN) CO., LTD. and all its affiliates). Changes: `scripts/fetch-models.mjs` takes the two streaming graphs stored in the model out as two files (`*.spectrogram.onnx`, `*.detect.onnx`), the second taking each window's noise floor as an input, with the weights unchanged. Served next to them: BirdBox's `NOTICE.md` and `LICENSE-APACHE-2.0`, unchanged, and `MODIFICATIONS.txt`, which states these changes. |
| `models/sample/BirdNET_soundscape_32kHz.flac` on the deployed site | MIT | Example soundscape `birdnet_analyzer/example/soundscape.wav` of [BirdNET-Analyzer](https://github.com/birdnet-team/BirdNET-Analyzer) (Copyright (c) 2024 birdnet-team, MIT License), resampled from 48 kHz to 32 kHz, as the BirdNET website ships it. |
| `public/js/colormaps.js` | ISC | The spectrogram's colormaps, as tables of colors taken from [d3-scale-chromatic](https://github.com/d3/d3-scale-chromatic) (Copyright 2010-2024 Mike Bostock, ISC License, stated in the file). |
| `vendor/` on the deployed site | Their own licenses | Copied from `node_modules` at build time: [Bootstrap](https://github.com/twbs/bootstrap) (MIT), [Bootstrap Icons](https://github.com/twbs/icons) (MIT), [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT). |
| Species photos | Each photo's own license | Not part of the app: loaded while the app runs from the BirdNET Species Metadata API (`birdnet.cornell.edu`), which crops and resizes them. Most are Creative Commons licensed (from iNaturalist and Wikimedia Commons), others © Macaulay Library. The app shows each photo's author, license and source under it, from the taxonomy of BirdNET Live (`models/v3/credits.json`). |
| The recording used by `tests/e2e/smoke.test.mjs` | Public domain | Not part of the repository: [Fringilla coelebs.ogg](https://commons.wikimedia.org/wiki/File:Fringilla_coelebs.ogg) by Oona Räisänen, downloaded by the test. |

## Third-party dependencies

The build and the tests use npm packages that are not part of this repository and
keep their own licenses (`package.json`): besides the ones in `vendor/` above,
notably Eleventy, Playwright and D3 (whose colormaps `tests/colormaps.test.mjs` checks
`public/js/colormaps.js` against).
