# Quantum Internet

The designated home of the quantum-internet program in the Aevov estate, and of the
delineation between the quantum internet and the quantum web.

Two programs share the phrase "quantum web" in the external literature. This
repository fixes the boundary:

- **Quantum internet** — the physical-layer program: entanglement distribution,
  teleportation, QKD, repeaters, and a quantum-native protocol stack.
- **Quantum web** — the Wave 5 mesh-native program: QNS naming, HTTQ transport,
  QDR/QDP records, specified in
  [quantum-web-standards](https://github.com/aevov/quantum-web-standards).

They are complementary; neither is a subset of the other.

## Documents

| Document | Description | Status |
|---|---|---|
| [DELINEATION.md](DELINEATION.md) | Quantum internet vs quantum web: scope, criteria table, failure modes, governance, lineage, priority anchors | v1.4 |
| [paper/Quantum-Internet-vs-Quantum-Web-Afolabi-2026.pdf](paper/Quantum-Internet-vs-Quantum-Web-Afolabi-2026.pdf) | The primary source: Afolabi (2026), "The Quantum Internet and the Quantum Web: Two Different Paradigms", June 2026, CC BY 4.0. sha256 `27b0794312850dda7a541d4040a0828aa2c62dcc3aba777bd1adcf02f639e857` | version-locked |

## Position in the wave ladder

The full mapping — the waves of AI, the waves of the web, and the AUF internal
ladder (Wave 3, 3.5, 4, 5, 6.5) with published DOIs — is in
[WAVE-LADDER.md](https://github.com/aevov/quantum-web-standards/blob/main/WAVE-LADDER.md).
The lineage table in DELINEATION.md section 8 shows how the estate progressed from
the Web3 NeuroSymbolic line to the two-layer quantum position: Quantum Mirror
Theory (N² scaling, DOI 10.5281/zenodo.18407686) → Resonance Physics (wave
classification, DOI 10.5281/zenodo.18913463) → Sentience Physics (DOI
10.5281/zenodo.19226422) → Neuroresonance Theory / Wave 3.5 (DOI
10.5281/zenodo.19228432) → Wave 4 (Kuramoto-synchronized collective intelligence)
→ Wave 5 (the quantum web stack) → the two-layer delineation of June 2026.

Those stage theories formalise a position stated as seven papers in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution record
names Ifá cosmology as the root, and the same papers are pages at
[spaces/wpwakanda/philosophy-of-intelligence](https://huggingface.co/spaces/wpwakanda/philosophy-of-intelligence).
The condition set that carries the position into a checkable form is
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence). The derivation runs from the
position to the conditions to the substrate, so this repository is an implementation rung and adds no premise
to that record.

The settlement record that turns a measured coherence contribution into an entitlement is
[aevov/aevcoin](https://github.com/aevov/aevcoin), and it belongs to the application side of the boundary this
repository fixes. Its layer table names the AEV credential as the native form of the third control plane, beside
the `.q` name and HTTQ transport of the second, at
[paper/aevcoin-waterchain.md:275-279](https://github.com/aevov/aevcoin/blob/ff107e81a37c5e64f5a86826f6e00c86d1a5beb2/paper/aevcoin-waterchain.md#L275-L279),
and its record layer is the BIP-340 and ML-DSA-65 signing published in
[aevov/quantum-lattice-cryptography](https://github.com/aevov/quantum-lattice-cryptography). Two limits travel
with that relation. Under the criteria table in DELINEATION.md section 5 a credential is a signed record and not
a transmitted quantum state, so nothing in it accrues to the infrastructure layer, and adding it to the related
repositories table below would place it on the wrong side of the boundary. Separately, no file in this repository
states a supply, an emission rule or a valuation: those belong to that record and to no document here.

## Related repositories (physical layer)

Unpublished repositories are named without a link: the same URL answers 404 to a reader
without access, so the link cannot be followed. The `luci-qip` row
below is read that way.

| Repository | Visibility | Role |
|---|---|---|
| [quantum-web-standards](https://github.com/aevov/quantum-web-standards) | PUBLIC | QNS/QDR/QDP specifications and the wave-ladder context |
| [qns-specification](https://github.com/aevov/qns-specification) | PUBLIC | QNS protocol specification (distribution copy) |
| [qns](https://github.com/aevov/qns) | PUBLIC | Quantum Name Service |
| [httq-proto](https://github.com/aevov/httq-proto) | PUBLIC | HTTQ transport specification |
| [quantum-mirror-theory](https://github.com/aevov/quantum-mirror-theory) | PUBLIC | Quantum Mirror Theory — N² scaling foundation of the infrastructure layer |
| [ResonancePhysics](https://github.com/aevov/ResonancePhysics) | PUBLIC | Resonance Physics / AFT wave classification framework |
| [neuroresonance-theory](https://github.com/aevov/neuroresonance-theory) | PUBLIC | Wave 4 AI — Kuramoto-synchronized collective intelligence |
| [afolabi-unified-framework](https://github.com/aevov/afolabi-unified-framework) | PUBLIC | AUF root repository |
| [quantum-lattice-cryptography](https://github.com/aevov/quantum-lattice-cryptography) | PUBLIC | Hybrid post-quantum record signing (ML-DSA-65 bound to BIP-340); opened to unauthenticated reads 2026-12-09, tip `74742d7`. Renamed from `qnc-native` on 2026-12-10; the old URL answers 301 to this one |
| `luci-qip` | PRIVATE | Luci QIP — quantum internet infrastructure (AFT-v3 transport) |

## Published pages

The delineation this repository fixes is rendered as pages at
[spaces/wpwakanda/quantum-internet](https://huggingface.co/spaces/wpwakanda/quantum-internet), served from
https://wpwakanda-quantum-internet.static.hf.space: an index naming the two programs and the version-locked
paper, a page carrying the criteria table, the three failure modes and the cross-layer interaction, and a
priority page with the eight-row anchor table and where each date is read from. The sibling records for the
application layer are [spaces/wpwakanda/quantum-web](https://huggingface.co/spaces/wpwakanda/quantum-web)
and [spaces/wpwakanda/qns](https://huggingface.co/spaces/wpwakanda/qns); the estate index is
[spaces/wpwakanda/aevov-site](https://huggingface.co/spaces/wpwakanda/aevov-site).

The pages restate DELINEATION.md and this repository's own status rows, and add no claim.
The derivation order the estate records is the position in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution
record names Ifá cosmology as the root, then the condition set in
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) that formalises it, then the
records these pages render.

The governance record those positions produce is published as a Space at
[spaces/wpwakanda/laws-of-sentience](https://huggingface.co/spaces/wpwakanda/laws-of-sentience): six sentences
on machine sentience and sapience, each quoted from one of three PDFs pinned by SHA-256, with the differences
between those copies listed rather than reconciled and resonance defined in the etymological sense the copy
carrying the definition supplies. The derivation runs from that position to the governance record, so the
delineation this repository fixes supplies it no premise and it supplies none to the delineation.

## License

Documents in this repository are released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

© 2026 WPWakanda LLC / Babatope Afolabi. All Rights Reserved.