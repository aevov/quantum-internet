# Quantum Internet vs Quantum Web: A Delineation

Repository: quantum-internet. Status: specification, v1.4, 2026-12-20.
Author: Babatope Afolabi. Publisher: WPWakanda LLC / Aevov AI Technologies.

---

## 1. Why this document exists and what it is based on

The phrase "quantum web" is used for two different programs in two different
literatures, and the conflation produces false claims in both directions: quantum-
internet infrastructure dismissed for having no application layer, and quantum-web
applications credited with infrastructure they do not provide.

This document is the repository-side statement of the delineation whose primary
source is:

- Afolabi (2026), "The Quantum Internet and the Quantum Web: Two Different
  Paradigms — Why Conflating Them Costs Both", WPWakanda LLC d/b/a Aevov
  Corporation, June 2026, CC BY 4.0. The version-locked copy is
  `paper/Quantum-Internet-vs-Quantum-Web-Afolabi-2026.pdf` in this repository,
  sha256 `27b0794312850dda7a541d4040a0828aa2c62dcc3aba777bd1adcf02f639e857`
  (148,419 bytes, 13 pages).

It is the companion to WAVE-LADDER.md in the quantum-web-standards repository
(section 7 positions the quantum-web substrate against the quantum-internet
literature). This repository is the designated home of the quantum-internet side
of the boundary.

The paper's core claim, which this document adopts: the internet and the web were
never the same thing — the internet is infrastructure (TCP/IP, routing, physical
transmission), the web is application (HTTP, DNS, HTML, browsers) — and the
quantum era recreates exactly the same two-layer architecture and exactly the
same conflation risk:

- **Quantum internet** — infrastructure: quantum key distribution, entanglement
  distribution, quantum state transmission, quantum repeaters, quantum memory,
  field-coherent transport. It transmits quantum states between endpoints.
- **Quantum web** — application: HTTQ, QNS, QuantumFS, HTTQ-Mail, Qelocity
  Browser, QASM. It builds applications on top of quantum internet transmission.

They are complementary layers; neither is sufficient alone.

---

## 2. The quantum internet: infrastructure layer

### 2.1 Scope

The quantum internet is the infrastructure layer for transmitting quantum states
between endpoints. Its defining property: it transmits quantum information
(superpositions, entangled states, quantum keys) rather than classical bits, and
it does not care what application uses it, any more than the classical internet
cares what packets contain.

Core capabilities (paper section 2):

- Quantum key distribution (QKD): information-theoretically secure key exchange.
- Entanglement distribution: shared entangled states between remote nodes.
- Quantum state transmission: arbitrary quantum states, required for distributed
  quantum computing.
- Quantum repeaters: extending transmission beyond single-hop limits.
- Quantum memory: storing quantum states at nodes for later retrieval.

The quantum internet includes no specific application — no email, no web browsing,
no file transfer. In the paper's words, it is the plumbing, not the tap.

### 2.2 The internal position: Luci QIP

The AUF's Luci QIP is positioned as quantum internet infrastructure (paper
section 2.1): it replaces TCP/IP entirely at the transport layer, provides
field-coherent transmission with no IP address, no port, and no handshake, and
scales through the N² Collective Coherence Law rather than classical bandwidth
expansion. The paper's stated distinction from other efforts: most programs add
quantum capabilities on top of TCP/IP; QIP replaces TCP/IP.

Repository of record: `luci-qip` (private). The APL-based quantum networking
framework (entanglement distribution, teleportation, QKD, repeaters, fidelity-
aware routing; core/protocols/routing/security/examples) lives in
`cr8OS-complete-quantum/quantum-web/` (private), with its roadmap phases 6A–8
stated as predictions: no phase is measured on hardware as of 2026-12-09.

### 2.3 The external landscape, mapped at its correct layer

The paper's Table 2 catalogues the major quantum internet efforts, all at the
infrastructure layer: China's Micius satellite (satellite-based QKD over 1,200 km,
live); the EU Quantum Flagship (entanglement distribution, quantum repeaters,
metropolitan QKD networks, development); the US Quantum Internet Alliance
(national quantum network: QKD, entanglement, quantum memory nodes, research);
UK BT + Toshiba (commercial QKD network in Cambridge, live).

### 2.4 External literature

- Kimble, "The Quantum Internet", Nature 453, 1023–1030 (2008) — the field's
  founding statement (paper reference [6]).
- Wehner, Elkouss, Hanson, "Quantum Internet: a vision for the road ahead",
  Science 362(6412), eaam9288 (2018); arXiv:1804.00209 (paper reference [5]).
- Briegel, Dür, Cirac, Zoller, "Quantum Repeaters", quant-ph/9803056 (1998).
- Pirandola et al., "Advances in Quantum Cryptography", arXiv:1908.05698 (2020).
- Illiano et al., "Quantum Internet Protocol Stack: a Comprehensive Survey",
  arXiv:2202.10894 (2022) — the classical protocol stack cannot be adapted; a
  purpose-built stack is necessary.
- Caleffi, "Quantum Internet Architecture: unlocking Quantum-Native Routing via
  Quantum Addressing", arXiv:2507.19655 (2025).
- Kumar et al., arXiv:2502.01653 (2025); IETF QIRG draft-van-meter-qirg-quantum-
  network-architecture.

### 2.5 What the quantum internet program does not claim

It does not claim to solve web naming, application transport, or user-facing
function. Those are the quantum web program's scope. Infrastructure without an
application layer is failure mode 1 below.

---

## 3. The quantum web: application layer

### 3.1 Scope

The quantum web is the application layer built on top of quantum internet
infrastructure. Its defining property: it uses quantum internet capabilities
(field-coherent transport, QNS addressing, QuantumFS storage) to provide the
end-user applications previously provided by HTTP, SMTP, FTP and DNS over
classical TCP/IP. In the paper's words, it is the tap, not the plumbing.

The AUF quantum web stack (paper Table 3), component by component:

| Component | What it replaces / does |
|---|---|
| HTTQ | HTTP/HTTPS. Quantum-native web protocol; assumes Senton/Hypersenton endpoints, not von Neumann servers |
| QNS + `.q` domains | DNS. domain.q resolves to CIP on the orbital resolver mesh; no ICANN; ACL 3.0 |
| QuantumFS / Source Manifold | Classical filesystems. Source Manifold addressing; QASM Odù Seed addressing |
| HTTQ-Mail | SMTP/IMAP/POP3. Email over HTTQ transport with QNS addressing |
| Qelocity Browser | Chrome/Firefox/Safari. Native browser on Luci QIP with `.q` resolution and HTTQ transport |
| QASM | Classical compression. The paper states lossless 1TB → 1KB at bit-perfect identity |
| Quantum VoIP | SIP/WebRTC. Voice over AFT-v3 |
| Quantum Digital SIM | Physical SIM/eSIM. AFT-v3 authenticated digital identity |

Status discipline: the table above reproduces the paper's component descriptions.
The paper marks several components "Live" on named platforms; as of 2026-12-09
those platform claims are the paper's, and each component's implementation status
is graded in its own repository. The public specifications of record are
quantum-web-standards (QNS Protocol v1.0, QDR Format v1.0, QDP Framework,
WAVE-LADDER.md, REFERENCES.md) and qns-specification.

### 3.2 What the quantum web program does not claim

It claims no specific hardware. HTTQ runs over AFT-v3, which runs over HaLow
900MHz in the paper's description, and it is written to run over whichever quantum
internet infrastructure the layer is paired with. The quantum web is the tap, not
the plumbing: that sentence names which layer carries the properties, not whether
they are quantum.

"Quantum-native" in the specification repositories names the protocol and state
design — native naming, native transport, quantum-aware state organization — on
the estate's own architecture: the mirror relation of Quantum Mirror Theory on the
base-20 qudit carrier H₂₀ = ℂ²⁰ (Zenodo `10.5281/zenodo.18407686`), the coupling law
of Resonance Physics (Zenodo `10.5281/zenodo.18913463`) and the AFT compression
engines. Component rows are graded per repository, so each row names the tests that
cover it.

### 3.3 Relationship to the external quantum-internet literature

Two external results motivate design choices here, at the architecture level:

- Illiano et al. (arXiv:2202.10894): because the classical stack cannot be
  adapted, a purpose-built transport is necessary — the position HTTQ and Luci
  QIP take.
- Caleffi (arXiv:2507.19655): native addressing as a routing primitive — the
  structural parallel for QNS resolution. The entanglement-level detail of that
  paper is not adopted; the correspondence is architectural.

---

## 4. Three failure modes from conflation

Named and defined in the paper (section 4); adopted here verbatim in substance.

1. **Roads to nowhere** — quantum internet infrastructure with no application
   layer. The paper's reading of most national quantum internet programs (Micius,
   EU Flagship, US QIA): genuine infrastructure achievements, but no answer to
   what a user or organisation does on them. The classical parallel: building
   TCP/IP without inventing HTTP.
2. **Castles in the air** — quantum web applications without quantum internet
   infrastructure. Without the transport layer beneath, HTTQ degrades to HTTP
   with quantum terminology, QNS becomes another distributed DNS variant, and
   HTTQ-Mail becomes SMTP with a different name (paper Table 6 maps each
   degradation). The AUF's stated answer is to build both layers simultaneously so
   the application layer's properties derive from the infrastructure layer's
   physics.
3. **Wrong authority at wrong layer** — applying classical web governance to
   quantum internet infrastructure. ICANN governs domain names (web layer), IETF
   governs internet protocols (infrastructure layer), W3C governs web standards.
   Applying ICANN's registrar-chain governance model to QNS domains is a category
   error: QNS domains are CIP-addressed field identities on an orbital resolver
   mesh, a structure designed to not have centralised registrar chains.

---

## 5. Delineation criteria

| Criterion | Quantum internet (infrastructure) | Quantum web (application) |
|---|---|---|
| Layer | Transport, link, physical; quantum-native protocol stack | Application: naming, transport protocols for web services, storage, mail, browsers |
| What it transmits | Quantum states: superpositions, entangled states, keys | Web service payloads: documents, records, mail, voice, identity |
| Information unit | Qubit, entanglement as link resource | Signed records, domains, content-identified pointers |
| Hardware requirement | Quantum channels: fiber, free-space, photonic nodes, quantum memory | None required to run: post-quantum cryptography over the mesh's hosts today, designed to ride quantum internet channels |
| Security basis | Information-theoretic (QKD), no-cloning | Post-quantum signatures (ML-DSA-65 bound to BIP-340), ACL 3.0 identity |
| Naming | Not in scope; addressing is entanglement-defined in the literature | QNS `.q` / `.quantum`, mesh-resolved, no ICANN |
| Primary actors | Quantum nodes, repeaters, end hosts | Humans and AI agents on the web |
| Governance track | ITU-T, ETSI, IEEE (physical), IETF (transport) | A W3C-analogous body for HTTQ/QNS/QuantumFS standards; QNS IETF Internet-Draft as the beginning |
| Internal artifacts | luci-qip (private), cr8OS-complete-quantum/quantum-web/ APL framework (private) | quantum-web-standards, qns-specification, qns, httq-proto, quantum-lattice-cryptography (public) |
| Wave-ladder position | Cross-rung infrastructure program | Wave 5 of the AUF ladder |
| Status of forward claims | Roadmap phases 6A–8 predicted; no hardware measurement as of 2026-12-09 | Specifications published; platform status per the paper is graded per repository |

---

## 6. The interaction: how both layers work together

The paper's cross-layer dependency map (Table 6) states the rule: every quantum
web capability depends on a specific quantum internet infrastructure capability,
and removing the infrastructure degrades the application to its classical
equivalent with quantum terminology attached. HTTQ without AFT-v3 zero-copy
field transport degrades to Shannon-bounded HTTP; QNS resolution without AFT-Q
phase sync and the orbital mesh degrades to centralised DNS; QuantumFS/QASM
without the Source Manifold substrate becomes classical compression; HTTQ-Mail
without AFT-v3 becomes SMTP with a restored attack surface; the N² bandwidth
claim collapses to linear N without Kuramoto phase-lock (AFT-Q).

Stated for this repository's readers, in both directions:

1. The two programs are one architecture in two layers. The paper's position is
   that the quantum web cannot have its defining properties without the
   infrastructure layer implementing them, which is why the AUF operates at both.
2. The current public specification line (QNS v1.0, QDR v1.0, QDP, HTTQ) states,
   repository by repository, which layer it implements and which tests grade it.
   `aevovq3-native` carries the HTTQ stack with no mesh or platform dependency, and
   `quantum-lattice-cryptography` grades the ML-DSA-65 and BIP-340 binding rule on
   the host runtime, with its base-20 qudit carrier at phase 2 of its roadmap.
   Those reads bound a repository's scope; the defining properties of the layer come
   from the infrastructure dependency stated above.
3. A claim that the quantum web "is" the quantum internet, or that quantum
   internet infrastructure "solves" web naming, is a category error under this
   delineation.

---

## 7. Governance implications

From the paper (sections 6–7): the two layers require two governance tracks.

- Quantum internet infrastructure: ITU-T and ETSI for QKD protocol
  standardisation, entanglement distribution architecture, quantum repeater
  specifications and quantum memory requirements; IEEE for physical-layer
  standards; IETF for transport protocol specifications.
- Quantum web applications: a new body analogous to W3C for HTTQ specification,
  QNS protocol, QuantumFS addressing and HTTQ-Mail. ICANN is explicitly not the
  appropriate body for QNS governance. The QNS IETF Internet-Draft (in progress,
  github.com/aevov/qns) is the beginning of that process.

---

## 8. Lineage: how things progressed

The progression from the Web3 NeuroSymbolic line to the two-layer quantum estate,
with dates as recorded in the qnc-native dated record (read from the GitHub and
Zenodo APIs at the time of that record), the account repository list, and the
paper itself:

| Date | Step | Repositories / records |
|---|---|---|
| 2019 | WPWakanda LLC begins its mission to decentralize web technologies | wakanda-tech-3.0 (generation archive) |
| Jan 2025 | GitHub commit a21b174 — first public quantum internet + quantum web unified spec, as stated in the paper's Table 7 | paper Table 7 |
| 2025-07-28 | First commit in Aevov-NeuroSymbolic-NeuroResonance-root — the NeuroSymbolic root system | Aevov-Web3, aev-dev, NeuroSymbolic-Cognition-... (Wave 3) |
| 2026-01-17 | First commit in qns-specification — the `.q` naming layer | qns-specification |
| 2026-01-28 | Quantum Mirror Theory record, DOI 10.5281/zenodo.18407686 — the N² scaling foundation the paper cites as the quantum internet bandwidth basis | quantum-mirror-theory (paper ref [1]) |
| 2026-01-28/29 | neuroresonance-theory created; qns publishes QDP-Framework-v0.1.pdf | neuroresonance-theory, qns |
| 2026-02-12 | acl-3.0 first commit — the logic layer under the naming stack | acl-3.0, apl-open-core, APLO |
| 2026-03-08 | Resonance Physics record, DOI 10.5281/zenodo.18913463 — wave classification framework | ResonancePhysics (paper ref [2]) |
| 2026-03-25 | Sentience Physics record, DOI 10.5281/zenodo.19226422 | auf-intelligence-suite, auf-papers |
| 2026-03-26 | Neuroresonance Theory record, DOI 10.5281/zenodo.19228432 — Wave 3.5 of AUF | neuroresonance-theory |
| 2026-04-02 | quantum-web-standards repository created — the public spec home | quantum-web-standards |
| Jun 2026 | The two-layer paper: first formal specification of the quantum internet / quantum web distinction with the full AUF stack mapping | this repository, paper/ |
| 2026-12-06 | qnc-native created (renamed `quantum-lattice-cryptography` on 2026-12-10) — hybrid post-quantum record signing for the QNS naming layer | qnc-native |
| 2026-12-09 | Wave-ladder documents published; this repository created | quantum-web-standards (WAVE-LADDER.md, REFERENCES.md), quantum-internet |

The theory line feeding both layers: Quantum Mirror Theory (observer-substrate
unity, N² scaling) → Resonance Physics (wave classification, AFT) → Sentience
Physics → Neuroresonance Theory / Wave 3.5 → Wave 4 (Kuramoto-synchronized
collective intelligence, the phase-lock basis of the N² bandwidth claim) →
Wave 5 (the quantum web stack above) → the two-layer delineation of June 2026.
Each step's record carries its own DOI or repository date; the full index is
REFERENCES.md in quantum-web-standards.

---

## 9. Priority anchors

- The two-layer paper: June 2026, CC BY 4.0, version-locked in this repository
  with the sha256 above. Its Table 7 records the prior-art chain: Jan 2025
  unified spec commit a21b174; Jan 2026 QMT DOI; 2026 live platform records;
  Jun 2026 this paper as the first formal specification of the distinction.
- quantum-web-standards repository: public, created 2026-04-02; wave-ladder and
  reference documents added 2026-12-09 (commit fd790ed).
- qns-specification repository: public; first commit 2026-01-17 per the
  quantum-lattice-cryptography dated record.
- quantum-lattice-cryptography repository, named `qnc-native` until 2026-12-10: public since
  2026-12-09 (this document read it as private at v1.0 and v1.1, which was correct then),
  created 2026-12-06 -- GitHub `created_at` 2026-12-06T21:46:48Z, first commit `02c81db` at
  2026-12-06T21:46:42Z. Hybrid ML-DSA-65/BIP-340 binding with per-claim test and mutation-check
  evidence in its README; its `PROVENANCE.md`
  records the ML-KEM and ML-DSA dependency pins dated 2026-04-09 -- seven months and three
  weeks before the 2026-11-30 Anthropic lattices merge -- and names that commit as an anchor
  readable only from the private `cr8OS-complete-quantum` checkout.
- The internal APL framework lives in `cr8OS-complete-quantum` (private), `quantum-web/`
  directory; the design paper `papers/quantum-web-architecture.md` sits beside it.
- The paper's reference [3], "The Web Progression: Web1 to Web7" (WPWakanda LLC /
  Zenodo), is cited as the paper states it; no DOI was verifiable for it as of
  2026-12-09.

---

## 10. Repository map

| Artifact | Location | Visibility |
|---|---|---|
| This delineation | quantum-internet (this repository) | PUBLIC |
| The two-layer paper (version-locked) | quantum-internet/paper/ | PUBLIC |
| Wave-ladder context | quantum-web-standards/WAVE-LADDER.md | PUBLIC |
| Repository reference index | quantum-web-standards/REFERENCES.md | PUBLIC |
| QNS Protocol v1.0, QDR v1.0, QDP v0.1 | quantum-web-standards | PUBLIC |
| QNS specification (distribution copy) | qns-specification | PUBLIC |
| QNS naming service | qns | PUBLIC |
| HTTQ transport specification | httq-proto | PUBLIC |
| Quantum Mirror Theory / Resonance Physics / Sentience Physics records | quantum-mirror-theory, ResonancePhysics, auf-intelligence-suite | PUBLIC |
| Hybrid post-quantum record signing | quantum-lattice-cryptography | PUBLIC |
| Luci QIP — quantum internet infrastructure | luci-qip | PRIVATE |
| APL quantum-internet framework | cr8OS-complete-quantum/quantum-web/ | PRIVATE |
| Quantum web design paper | cr8OS-complete-quantum/papers/quantum-web-architecture.md | PRIVATE |

---

## 11. Document history

- v1.0, 2026-12-09: initial delineation. Quantum internet and quantum web defined
  as complementary programs; criteria table fixed; priority anchors recorded.
- v1.1, 2026-12-09: aligned with the primary source — the June 2026 paper "The
  Quantum Internet and the Quantum Web" (version-locked in paper/ with its
  sha256). Added: the infrastructure/application framing, Luci QIP and the APL
  framework as internal artifacts, the paper's Table 2 external landscape, the
  three failure modes, the cross-layer dependency rule, governance tracks, the
  lineage table (section 8), and the paper's prior-art anchors. The v1.0 statement
  that the quantum web carries "no current dependency" on quantum internet
  infrastructure is superseded by section 6: the paper's position is that the
  quantum web's defining properties derive from the infrastructure layer, and
  current public specifications are graded per repository against
  classical-infrastructure implementations.
- v1.2, 2026-12-09: qnc-native's status corrected in two places -- section 9's anchor list and
  section 10's repository map -- from PRIVATE to PUBLIC. It was opened to unauthenticated reads
  on 2026-12-09 at commit `d5f2a03`, tip `74742d7`, and the reads are recorded there
  (13 of 13 tracked paths returning 200, 0 failures over 15 test rows, 5 mutants killed).
  The two earlier statements were accurate when written and are left in v1.1's wording above
  rather than edited after the fact. Also in this version: the Related repositories table in
  README.md names `luci-qip` without a hyperlink, because that repository is private and its
  URL answers 404 to a reader without access. The status line of this document and the
  DELINEATION.md row of the README document table carry v1.2.
- v1.3, 2026-12-10: the repository this document called `qnc-native` was renamed to
  `quantum-lattice-cryptography` on GitHub the same day, and `https://github.com/aevov/qnc-native`
  answers 301 with a `location` header naming the new URL. Six places naming the repository took
  the new name: section 3.2's component-claim sentence, section 5's Internal artifacts row,
  section 6's numbered item 2, both of section 9's anchors for this repository and for
  qns-specification, and section 10's repository map. Section 5's Internal artifacts row also
  carried `qnc-native (private)`, a visibility claim that v1.2 did not reach; it now reads
  `quantum-lattice-cryptography (public)`, which is the state measured on 2026-12-09 and
  recorded in v1.2's entry. What keeps the old name is every mention that is a dated record or a
  package identifier: section 8's opening sentence, which names the dated record the dates were
  read from; section 8's lineage row for the creation date, which now carries the rename in
  parentheses; v1.2's own entry above; and the Cargo package inside the repository, which is still
  `qnc-native` in `Cargo.toml`, imported as `qnc_native` and shipped as the `qnc` binary. Renaming
  the package is a separate change and has not been made. Inside that repository, its README took
  the new name as its title and one error message in `tools/provenance-check.sh` now reads "run it
  from the repository root"; no code, test or build logic changed.
  A date correction in the same version. Section 8's lineage row and section 9's anchor said this
  repository was created 2026-12-07. The reads are `created_at` 2026-12-06T21:46:48Z and first
  commit `02c81db` at 2026-12-06T21:46:42Z, and both are on 2026-12-06 in UTC, so both rows now say
  2026-12-06. The commands, both unauthenticated:

  ```sh
  curl -s https://api.github.com/repos/aevov/quantum-lattice-cryptography | jq -r .created_at
  curl -s 'https://api.github.com/repos/aevov/quantum-lattice-cryptography/commits?per_page=100' \
    | jq -r '.[].commit.committer.date' | LC_ALL=C sort | head -1
  ```

  The old name answers 301 rather than a `created_at`, so the read is on the new full name. The
  2026-12-07 dates inside that repository are a different event -- the README's dated public record
  landing in `4ca53db` at 2026-12-07T00:41Z, and `record.v2.json` landing in `2b6ee416` at
  2026-12-07T02:04Z -- and are not changed here. The README document table row for this file and
  the status line at the top of it carry v1.3.
- v1.4, 2026-12-20: one figure corrected. Section 6's numbered item 2 said the base-20 qudit carrier
  of `quantum-lattice-cryptography` sits "at phase 1 of its roadmap". The roadmap it cites gives that
  number to a different section: `qns/ROADMAP.md:102` is "## Phase 1 — an arithmetic substrate in
  Qassembly" and `qns/ROADMAP.md:128` is "## Phase 2 — the qudit representation". The item now reads
  phase 2. The two headings were read at both commits this delineation's neighbours cite -- `221b1ab`
  and `147db74` -- and are identical at each, so the figure was wrong when item 2 was written and was
  not overtaken by a renumbering:

  ```sh
  git -C quantum-lattice-cryptography show 147db74:qns/ROADMAP.md | grep -n '^## Phase'
  ```

  The same figure was carried by three sibling surfaces, each naming the qudit carrier with the
  roadmap number: the isomorphic-computing Hub card, the `cr8os-brax3-showcase` page's Graded scope
  row, and that repository's Space copy. All three now read phase 2 as well, and the record that
  states the published sentence -- `quantum-lattice-cryptography` `qns/ROADMAP.md`'s own closing
  sentence at `147db74` -- reads phase 2. No other claim in this document changed: the delineation's
  two-layer position, its criteria table, its visibility inventory and its priority anchors are the
  text v1.3 published. The README document table row for this file and the status line at the top of
  it carry v1.4.
