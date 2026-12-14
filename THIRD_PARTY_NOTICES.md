# Third-Party Notices

`diri-reflex` is proprietary software (see `LICENSE`). Official model bundles
distributed for use with `diri-reflex` incorporate weights derived from the
following third-party open-source component:

## SigLIP (`google/siglip-base-patch16-256`)

- **Upstream**: https://huggingface.co/google/siglip-base-patch16-256
- **Copyright**: Copyright 2024 Google LLC / The Big Vision Authors
- **License**: Apache License, Version 2.0 (`licenses/Apache-2.0.txt`)

### Modifications Made for `diri-reflex` Model Bundles
Pursuant to Section 4(b) of the Apache License, Version 2.0, the following
modifications were made when exporting the pre-compiled CoreML model bundles
(`diri_ane_vision_int8.mlmodelc`, `diri_ane_text.mlmodelc`, and `vocab.tsv`):

1. Extracted the dense 16x16 spatial patch representation from the SigLIP ViT-B/16
   encoder and projected each spatial patch through the MAP attention head value
   and MLP projection path into the shared 768-dimensional image-text embedding
   space.
2. Fused positive/negative text embedding dot-product scoring (`pos_emb - 0.45 * neg_emb`)
   into the CoreML MLProgram graph to output a `[1, 16, 16]` spatial similarity map.
3. Converted both vision and text encoders to Apple CoreML MLProgram (FP16) and
   applied linear weight quantization (W8A16 INT8) via `coremltools` for Apple
   Neural Engine execution.
4. Extracted the SentencePiece token table into `vocab.tsv` for native tokenization.

The original SigLIP weights and model architecture remain governed by the Apache
License, Version 2.0.
