# Quantum Internet vs Quantum Web: A Delineation

Repository: quantum-internet. Status: specification, v1.0, 2026-12-09.
Author: Babatope Afolabi. Publisher: WPWakanda LLC / Aevov AI Technologies.

---

## 1. Why this document exists

The phrase "quantum web" is used for two different programs in two different
literatures, and the conflation produces false claims in both directions: quantum-
web work dismissed as "not real quantum", and quantum-internet work credited with
solving naming and transport for a web populated by AI agents.

This document fixes the delineation. It is the companion to WAVE-LADDER.md in the
quantum-web-standards repository (section 7 positions the quantum-web substrate
against the quantum-internet literature); this repository is the designated home of
the quantum-internet side of the boundary.

Two programs, two names, fixed here:

- **Quantum internet** — the physical-layer program: entanglement distribution,
  teleportation, quantum key distribution, repeaters, and a quantum-native protocol
  stack over quantum channels.
- **Quantum web** — the Wave 5 mesh-native program: native naming (QNS `.q` /
  `.quantum`), native transport (HTTQ), and quantum-aware state (QDR/QDP), specified
  for an agent-populated web running on classical infrastructure with
  post-quantum cryptography.

They are complementary. Neither is a subset of the other.

---

## 2. The quantum internet program (physical layer)

### 2.1 Scope

The quantum internet program concerns the distribution and use of entanglement as a
network resource:

- Entanglement (EPR pair) distribution across nodes, direct and multi-hop via
  entanglement swapping.
- Entanglement purification to restore fidelity.
- Quantum state teleportation over shared entanglement plus classical bits.
- Quantum key distribution (BB84, E91) with eavesdrop detection via QBER.
- Fidelity-aware quantum routing and quantum repeaters extending range.
- A protocol stack distinct from the classical one: application (quantum apps),
  transport (reliable entanglement delivery), network (entanglement routing), link
  (EPR generation and purification), physical (optical fiber, free-space links).

### 2.2 External literature

- Wehner, Elkouss, Hanson, "Quantum Internet: a vision for the road ahead",
  arXiv:1804.00209 (2018) — the field-defining vision paper.
- Briegel, Dür, Cirac, Zoller, "Quantum Repeaters: From Quantum Networks to the
  Quantum Internet", quant-ph/9803056 (1998) — the repeater architecture the field
  is built on.
- Pirandola et al., "Advances in Quantum Cryptography", arXiv:1908.05698 (2020) —
  the QKD security survey.
- Illiano et al., "Quantum Internet Protocol Stack: a Comprehensive Survey",
  arXiv:2202.10894 (2022) — argues the classical protocol stack cannot be adapted
  to quantum-network requirements; a purpose-built stack is necessary.
- Caleffi, "Quantum Internet Architecture: unlocking Quantum-Native Routing via
  Quantum Addressing", arXiv:2507.19655 (2025) — entanglement-defined addressing.
- Kumar et al., "Quantum Internet: Technologies, Protocols, and Research
  Challenges", arXiv:2502.01653 (2025).
- IETF Quantum Internet Research Group, draft-van-meter-qirg-quantum-network-
  architecture — the standards-track context.

### 2.3 Internal artifact

The internal implementation vehicle is the Quantum Web Framework (APL-based): an
APL framework for quantum internet infrastructure, entanglement distribution, and
quantum networking protocols, held in the `quantum-web/` directory of the private
`cr8OS-complete-quantum` repository. Its structure: core primitives
(quantum_network, quantum_state, quantum_channel), protocols (entanglement
distribution, teleportation, entanglement swapping, purification), routing
(shortest-path and fidelity-aware), security (BB84/E91 QKD, eavesdrop detection),
and examples including a large-scale quantum internet simulation.

Its roadmap, stated as predictions, not measurements:

- Phase 6A, Optical Quantum Web (Q3 2026): 50-node network, 0.98 entanglement
  fidelity, 100 kHz entanglement rate, 500 km max distance.
- Phase 7, Photonic Quantum Internet (Q4 2027): 100+ nodes, 0.995 fidelity,
  1 MHz entanglement rate, 1000 km, on-chip photonic routers.
- Phase 8, Global Quantum Internet (2028+): satellite nodes, global entanglement
  distribution, quantum blockchain, blind quantum computing networks.

Status discipline: the roadmap figures are `predicted`. No phase above is measured
on hardware as of 2026-12-09. The framework code is not reproduced in this public
repository; the private repository is named as the location of record.

### 2.4 What the quantum internet program does not claim

It does not claim to solve web naming, web transport for document- and agent-scale
traffic, or application-layer state. Those are the quantum web program's scope.

---

## 3. The quantum web program (Wave 5, mesh-native)

### 3.1 Scope

The quantum web program concerns the web's own layers, rebuilt natively for a web
whose primary actors increasingly include AI agents (the external "agentic web" /
"internet of agents" framing, and the AI–web coevolution result of Abou Ali et al.,
MDPI BDCC 10(7):235, 2026):

- Naming: QNS — `.q` / `.quantum` domains resolved mesh-natively to
  Content-Identified Pointers, outside the hierarchical DNS authority.
- Transport: HTTQ — Hyper-Text Transport Quantum, identity routing with
  quantum-resistant signing, a new transport rather than an HTTP variant.
- Records and framework: QDR (domain record format) under QDP (the umbrella
  architecture).
- Post-quantum transition of the signing layer: the hybrid binding of FIPS 204
  ML-DSA-65 to the BIP-340 Schnorr signature already carried by records
  (`qnc-native`, private), so a record's two signature halves cannot be combined
  across records.

Public specifications: the quantum-web-standards repository (QNS Protocol v1.0,
QDR Format v1.0, QDP Framework v0.1, WAVE-LADDER.md, REFERENCES.md). Related
public specification: qns-specification.

### 3.2 Relationship to the external quantum-internet literature

Two external results motivate design choices here, at the architecture level only:

- Illiano et al. (arXiv:2202.10894): because the classical stack cannot be adapted,
  a purpose-built transport is necessary — the position HTTQ takes.
- Caleffi (arXiv:2507.19655): native addressing as a routing primitive — the
  structural parallel for QNS resolution. The entanglement-level detail of that
  paper is not adopted; QNS is a mesh-native naming layer, and the correspondence
  is architectural.

### 3.3 What the quantum web program does not claim

"Quantum-native" describes the protocol and state design — native naming, native
transport, quantum-aware state organization — not operation on quantum hardware.
No entanglement-level hardware operation is claimed by the quantum-web
specifications. Component implementation status is graded in each component's own
repository (for example `qnc-native` states plainly that its compute is not yet
quantum-native).

---

## 4. Delineation criteria

| Criterion | Quantum internet | Quantum web |
|---|---|---|
| Layer | Physical and link layers; quantum-native protocol stack | Web layers: naming, transport, records, applications |
| Information unit | Qubit, entanglement as link resource | Signed records, domains, content-identified pointers |
| Hardware requirement | Quantum channels: fiber, free-space, photonic nodes | Classical infrastructure; post-quantum cryptography |
| Security basis | Information-theoretic (QKD), no-cloning | Post-quantum signatures (ML-DSA-65 bound to BIP-340), mesh-native routing |
| Naming | Not in scope; addressing is entanglement-defined in the literature | QNS `.q` / `.quantum`, mesh-resolved |
| Primary actors | Quantum nodes, repeaters, end hosts | Humans and AI agents on the web |
| Public specs | This repository (delineation and program scope) | quantum-web-standards, qns-specification |
| Wave-ladder position | Cross-rung infrastructure program; intersects Wave 5 at the predicted phases | Wave 5 of the AUF ladder |
| Status of forward claims | Roadmap phases 6A–8 predicted, no hardware measurement as of 2026-12-09 | Specifications published; implementation graded per repository |

---

## 5. Where the programs meet

The intersection is a direction, not a current dependency:

1. The quantum web runs today on classical infrastructure with post-quantum
   cryptography. It does not require the quantum internet to exist.
2. If entanglement distribution reaches the scale of the internal roadmap's
   predicted phases, quantum web transport (HTTQ) and naming (QNS) can ride over
   quantum links as an additional substrate — entanglement-defined routing
   (arXiv:2507.19655) would sit below the QNS resolution path, not inside it.
3. QKD-derived keys can feed the quantum web's transport signing as an additional
   key source. The current signing path is specified and graded in `qnc-native`
   without any QKD dependency.

Stated as a rule for quoting either program: a claim that the quantum web "is" the
quantum internet, or that the quantum internet "solves" web naming, is a category
error under this delineation.

---

## 6. Priority anchors

- quantum-web-standards repository: public, created 2026-04-02; wave-ladder and
  reference documents added 2026-12-09 (commit fd790ed).
- qns-specification repository: public, created 2026-02-13.
- qnc-native repository: private, created 2026-12-07; hybrid ML-DSA-65/BIP-340
  binding with per-claim test and mutation-check evidence in its README.
- quantum-web-standards WAVE-LADDER.md section 7 carries the first published
  statement of this delineation (2026-12-09); this repository extends it into the
  designated quantum-internet home.
- The internal APL framework of section 2.3 lives in `cr8OS-complete-quantum`
  (private), in its `quantum-web/` directory; the design paper
  `papers/quantum-web-architecture.md` sits beside it in the same repository.
- Zenodo theory records of the wave ladder: DOIs listed in WAVE-LADDER.md section 5.

---

## 7. Repository map

| Artifact | Location | Visibility |
|---|---|---|
| This delineation | quantum-internet (this repository) | PUBLIC |
| Wave-ladder context | quantum-web-standards/WAVE-LADDER.md | PUBLIC |
| Repository reference index | quantum-web-standards/REFERENCES.md | PUBLIC |
| QNS Protocol v1.0, QDR v1.0, QDP v0.1 | quantum-web-standards | PUBLIC |
| QNS specification (distribution copy) | qns-specification | PUBLIC |
| QNS naming service | qns | PUBLIC |
| HTTQ transport specification | httq-proto | PUBLIC |
| Hybrid post-quantum record signing | qnc-native | PRIVATE |
| APL quantum-internet framework | cr8OS-complete-quantum/quantum-web/ | PRIVATE |
| Quantum web design paper | cr8OS-complete-quantum/papers/quantum-web-architecture.md | PRIVATE |

---

## 8. Document history

- v1.0, 2026-12-09: initial delineation. Quantum internet and quantum web defined
  as complementary programs; criteria table fixed; intersection stated as a
  direction with no current dependency; priority anchors recorded.