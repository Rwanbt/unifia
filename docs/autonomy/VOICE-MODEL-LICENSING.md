<!-- SPDX-License-Identifier: MIT -->
# Voice model licensing and release evidence

Updated 2026-11-29. Scope: source-level compliance review, not legal advice or binary qualification.

## Policy

Unifia core is MIT; preserve OpenCode's original copyright and applicable third-party notices. Code, weights, codec, tokenizer and conditioning assets may have different rights. Use the actual pinned upstream license, not a family name or runtime license. A downloadable or free model is not necessarily commercially licensed. No NC model may be included in the default or commercial distribution without separate permission. Optional user-managed noncommercial use must respect upstream access terms, license and attribution; separate download or consent never expands rights.

## Inventory

[Artifact registry](../../packages/voice-host/models/registry.json) records integrity and runtime compatibility. [Licensing inventory](../../packages/voice-host/models/licensing.json) records rights and release obligations, including candidates. It is documentation, not runtime enforcement; the existing schema and download behavior are unchanged. Keep both inventories synchronized; candidate entries are never promoted without verified revisions, hashes and component terms.

- Pocket TTS (Kyutai): MIT code, CC BY 4.0 weights ([model card](https://huggingface.co/kyutai/pocket-tts)); Android pack includes modified ONNX/INT8 weights. The current Estelle conditioning WAV requires independent provenance and voice-rights verification. The previous CML-TTS prompt is not the 1.1.0 pack.
- PocketTTS.cpp: MIT ([upstream](https://github.com/VolgaGerm/PocketTTS.cpp)); preserve vendored license and patch provenance.
- Gradium xn-ptts: MIT OR Apache-2.0 ([upstream](https://github.com/gradium-ai/xn-ptts)); not an adopted runtime in this change.
- Phonon 31M English: Apache-2.0 ([model card](https://huggingface.co/gradium/phonon-31m-en)); all 40M checkpoints including [multilingual](https://huggingface.co/gradium/phonon-40m-multilingual) are CC BY-NC 4.0. Multilingual lacks Italian, a required Unifia language. [Standalone voice catalog](https://huggingface.co/gradium/phonon-voices) is Apache-2.0; that does not change model terms or establish consent for arbitrary voice use. The 40M model is a candidate only.

## Release gate (pending verification; not implemented as CI here)

- [ ] Verify pinned upstream license text, copyright and any access terms for each exact distributed artifact, including voices/codecs/tokenizers, conversions and source revisions.
- [ ] Include complete applicable licenses and notices, attributions and modification statements in actual installers, APKs, CLI packages and model archives; inspect existing public releases and correct affected distributions.
- [ ] Confirm every installed model has immutable revision, SHA-256, size and rights metadata. Remaining Pocket per-language hashes are not invented.
- [ ] Verify no restricted or unknown-rights model is shipped or selected automatically in commercial/default release artifacts.
- [ ] Add automated release checks and inspect resulting artifacts on each platform before declaring compliance.

Porting, provider selection, dependency changes and physical qualification are deferred. Existing voice runtime and model packages are unchanged. See [#872](https://github.com/Rwanbt/unifia/issues/872), [#937](https://github.com/Rwanbt/unifia/issues/937), [#117](https://github.com/Rwanbt/unifia/issues/117).
