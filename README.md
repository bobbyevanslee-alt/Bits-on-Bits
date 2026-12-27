# Bits on Bits

A Bobby Allen data-art project. The art is determined by the actual source bytes, not a randomized illustration of bits.

## Baseline (December 26, 2026)
- Original supplied file: `bitsonbits(1).html` (24,642 bytes), headed **Bits on Bits - Layer 2 Pattern Generator**. Preserve this exact file as the historical baseline before changing it.
- The carrier text becomes layer 1; a second UTF-8 message selects a color within each carrier-bit palette. The existing UI says layer 2 cannot exceed the carrier byte count; shorter messages receive NUL padding.
- Earlier Agree Differently spine artwork is a historical visual experiment; do not treat a randomized visual as a verified data encoding. Later Republican and Democratic book spines used programmatic encoding tools, per Bobby.

## Next milestones
1. [Complete] Import the original HTML byte-for-byte and record its SHA-256 hash.
2. Document byte order, color palette mapping, dimensions, padding and encoding version.
3. Verify deterministic generation and decoding using small known test vectors, multi-byte UTF-8 and binary edge cases.
4. Add round-trip tests: recovered bytes must equal the exact input; never guess or silently fabricate missing bits.
5. Preserve examples, bugs and prior versions in Git history. Record what is tested versus proposed.

Related work: Font Steganography is maintained separately.


## Current status
Version 1.1 rejects too-small, duplicate and overlapping palettes, clears invalid previews, and blocks invalid output. The Christmas test pattern recovered both text messages from its PNG pixels; the valid v1.1 PNG matched the original byte for byte.

## Contributing
Created by Bobby Allen of Bob’s Weekend Wonders, with ChatGPT assistance. Contributions from developers, researchers and makers are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). Please use a feature branch or fork and submit a pull request for review; do not overwrite the historical original.

## License and attribution
The software source code in this repository (bitsonbits(1).html and Bits_on_Bits_v1.1_Palette_Validation.html) is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The license does not cover Bobby Allen’s separately owned books, artwork, patterns, logos, trademarks, brand identity or other non-code works. Third-party assets and fonts retain their own applicable licenses. This is an independent project, not affiliated with or endorsed by the Apache Software Foundation.
