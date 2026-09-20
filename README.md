<p align="center">
  <img src="assets/cmp170hx-banner.svg" alt="CMP 170HX PCIe Gen3 research" width="100%">
</p>

<p align="center">
  <img alt="Status: research paused" src="https://img.shields.io/badge/status-research_paused-6b7280">
  <img alt="Current link: Gen2 x16" src="https://img.shields.io/badge/current_link-Gen2_x16-2563eb">
  <img alt="Target: Gen3 x16" src="https://img.shields.io/badge/target-Gen3_x16-059669">
  <img alt="Evidence first" src="https://img.shields.io/badge/method-evidence--first-7c3aed">
  <img alt="License: CC BY 4.0" src="https://img.shields.io/badge/license-CC_BY_4.0-f59e0b">
</p>

<p align="center">
  <strong>An open, evidence-first investigation into the PCIe capability gate on the NVIDIA CMP 170HX.</strong><br>
  English is the default language. 中文说明见 <a href="wiki/Home.md">中文 Wiki 草稿</a>.
</p>

---

> [!IMPORTANT]
> This repository is a research notebook and a call for peer review—not an unlock tool. We have **not** demonstrated a safe, reversible Gen3 unlock. Do not flash firmware, modify OTP/fuses, inject licenses, or replay hardware experiments based only on these notes.

## Executive summary

Our lab card remains electrically linked at **PCIe Gen2 x16**. Repeated, bounded Gen3 speed-change requests complete safely but do not produce a Gen3 link.

The strongest current reconstruction is:

    Gen3Supported = !0x00820250[0] && 0x00088610[12]

On the card we measured:

| Signal | Observed value | Meaning |
|---|---:|---|
| <code>0x00820250[0]</code> | <code>1</code> | The Gen3-disable fuse option is asserted |
| <code>0x00088610[12]</code> | <code>1</code> | The XVE hierarchy policy allows Gen3 |
| Endpoint CAP2 | <code>0x00000006</code> | Gen1 + Gen2 are advertised; Gen3 is absent |
| VSEC DEVICE Gen3 bit | <code>0</code> | The read-only Gen3 capability consequence is clear |

Therefore:

    Gen3Supported = !1 && 1 = false

The practical problem is upstream of ordinary retraining. The root port can accept a Gen3 target, and the GPU can accept the relevant XP policy writes and speed-change directives, yet the endpoint capability producer still withholds Gen3.

### Follow-up negative control

A later controlled lab observation reached a logical Gen3 request state and
entered the official physical-transition path, but the endpoint capability and
target readbacks remained Gen2 and the electrical link stayed Gen2 x16. A
two-second paired root/endpoint trace contained 463,712 samples: all remained
Gen2 x16. Root training pulses and endpoint Recovery activity were observed,
but no sampled endpoint Training, Equalization, 8.0 GT/s, AER/DPC, or Xid
evidence appeared. Root-only target/equalization controls did not change that
outcome.

This is a sanitized negative result, not an unlock technique. The private
implementation and raw lab record are deliberately not published. See
[Follow-up negative results](docs/FOLLOW_UP_NEGATIVE_RESULTS.md) for the
claim boundary.

## Working model

~~~mermaid
flowchart TD
    F[GA100 fuse / OTP sense] --> D{Gen3-disable option<br/>0x00820250 bit 0}
    H[XVE hierarchy policy<br/>0x00088610 bit 12 = 1] --> G{Gen3Supported}
    D -->|asserted| G
    G -->|false| P[Capability producer omits Gen3]
    P --> C[CAP2 = 0x06]
    P --> V[VSEC DEVICE Gen3 bit = 0]
    C --> R[GSP / RM consumes the policy]
    V --> R
    R --> T[CHANGE_SPEED can be requested]
    T --> L[Link settles at Gen2 x16]
~~~

This distinction matters:

1. **Capability** — does the endpoint claim and internally permit Gen3?
2. **Policy** — do both ends target Gen3?
3. **Training** — does LTSSM/equalization complete at 8.0 GT/s?

We can exercise layers 2 and 3. Layer 1 remains false.

## What the experiments established

| Stage | Result | What changed in our understanding |
|---|---|---|
| Baseline | Healthy Gen2 x16 | Established a repeatable safe state |
| v1 | Refused before mutation | A remote-rate sample is re-latched after training and cannot be treated as timeless capability |
| v2 | XVE target-speed write did not latch | Repeating that post-GSP target write was not useful |
| v3 | Root target and XP policy latched; one directive completed | A single completed directive was insufficient |
| v4 revised4 | 501 bounded same-Gen3 attempts; still Gen2 x16 | Repeated retraining alone is not the missing mechanism |
| Source/binary correlation | Exact fuse/hierarchy predicate reconstructed | The upstream capability gate explains all four live stages |

The final v4 record was:

~~~text
attempts=501
elapsed_us=50118
terminal_reason=overall-timeout-final-attempt
active_link=Gen2 x16
training=0
safe_timing_restored=1
endpoint_policy_restored=1
root_target_restored=Gen2
result=FAIL
~~~

No link-width loss, active training, fatal AER, Xid, or fallen-off-bus condition was observed in that terminal record.

## Evidence status

### Demonstrated

- The endpoint is stable at Gen2 x16.
- Root-port Gen3 targeting can latch.
- Relevant GPU XP policy writes can latch.
- Bounded CHANGE_SPEED requests can complete without raising the physical rate.
- CAP2 and VSEC DEVICE already omit Gen3 before GSP-RM starts.
- The exact card reads <code>0x00820250 = 0x00000001</code>.
- Authenticated security-coprocessor execution, ordinary sysmem DMA read, and protected-code readback have each been demonstrated in narrow experiments.

### Not demonstrated

- A reversible way to clear or override the Gen3-disable fuse consequence.
- A successful four-byte write into the authenticated protected-code region.
- CAP2 changing from <code>0x06</code> to <code>0x0e</code>.
- VSEC DEVICE Gen3 capability becoming set.
- A physical 8.0 GT/s link.
- A persistent, production-safe Gen3 state.

See [Evidence and claim boundaries](docs/EVIDENCE.md) for the detailed matrix.

## Why common approaches do not solve this

| Approach | Current verdict |
|---|---|
| Force the root port to Gen3 | Necessary but insufficient; it cannot create missing endpoint capability |
| Repeat PCIe retraining | Already tested with 501 bounded attempts |
| Write Link Status or CAP2 | Status spoofing is not a physical speed change and destroys evidentiary value |
| Set VSEC DEVICE bit 12 | Defined as a read-only consequence on this generation |
| Use the existing XVE fuse override | It covers separate boot-speed fields, not the Gen3-disable option at <code>0x00820250[0]</code> |
| Use NVIDIA IFF software fusing | The intended mechanism exists, but the exact card reports software override disabled |
| Patch five alleged “Gen3 bytes” in VBIOS | Control-flow analysis does not support that community label; the bytes are also inside authenticated firmware |
| Inject the supplied HULK certificates | The examined certificates carry ECC-test privileges, not a Gen3 capability override |
| Cold reset/PERST# alone | A reset can re-latch state but supplies no new override value |

## The remaining software hypothesis

The last coherent reversible-software hypothesis is to bypass the fuse-policy rejection in authenticated protected GSP code, then verify the downstream capability readbacks before attempting retraining.

We know the exact stock instruction and a candidate replacement. What we **do not** know is whether the authenticated security-coprocessor path can make a durable, verifiable four-byte write to the relevant protected-code target.

~~~mermaid
flowchart LR
    A[Exact policy instruction mapped] --> B{Verified protected-code write?}
    B -->|No—current blocker| C[Do not attempt Gen3]
    B -->|If demonstrated| D[Re-read fuse consequence, VSEC and CAP2]
    D --> E{All capability readbacks show Gen3?}
    E -->|No| F[Reject the hypothesis]
    E -->|Yes| G[Only then design one bounded training test]
~~~

The required pre-training readback gate would be:

~~~text
0x00820250 bit0 == 0
0x0008860c bit12 == 1
0x000880a4 & 0xfe == 0x0e
~~~

## Current project state

Research is intentionally paused while the evidence is reviewed.

- The test chassis was last confirmed **Off**.
- No automatic retry is armed.
- The lab disk is not presently declared known-safe.
- A narrow Phase-A coherent-sysmem write discriminator exists only as an offline, execution-disabled design.
- Its current supervisor still requires more fault-injection, authorization-chain, and independent review work.

Nothing in this public repository authorizes a hardware run.

## Help wanted

High-value information includes:

1. GA100 fuse XML/raw-row metadata, BootROM/XVE initialization logic, or RTL-quality documentation showing the complete Gen3-disable fuse fan-out and reset domain.
2. Public GA100 security-coprocessor DMA completion/error and protected-region access documentation.
3. Exact CMP 170HX board-revision schematic or MCU firmware/API.
4. Slot-path retimer/redriver part numbers and data sheets for relevant platforms.
5. Factory PCIe eye/equalization logs or a controlled same-card/same-slot comparison.
6. A clearly scoped, signed GA100 capability/fuse diagnostic—not a generic ECC privilege certificate.

If you have evidence, please read [CONTRIBUTING.md](CONTRIBUTING.md). A useful report includes provenance, exact hardware identity, read-only observations, reset boundary, and hashes. “This register worked on another GPU” is a lead, not a conclusion.

## Repository map

| Path | Purpose |
|---|---|
| [docs/EVIDENCE.md](docs/EVIDENCE.md) | Claim/evidence matrix and interpretation rules |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Safe research questions and decision gates |
| [docs/REFERENCES.md](docs/REFERENCES.md) | Public sources, upstream projects, links, and credits |
| [docs/FOLLOW_UP_NEGATIVE_RESULTS.md](docs/FOLLOW_UP_NEGATIVE_RESULTS.md) | Sanitized later negative physical observations |
| [wiki/Home.md](wiki/Home.md) | 中文 Wiki 草稿 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to submit a useful finding |
| [SAFETY.md](SAFETY.md) | Safety, legal, and publication boundaries |

## Public-repository scope

This repository intentionally does **not** include:

- proprietary driver source or confidential documentation;
- NVIDIA firmware, VBIOS images, signed blobs, keys, or licenses;
- credentials, IP addresses, machine identifiers, or private lab logs;
- one-shot hardware payloads or scripts that mutate fuses, firmware, boot state, or PCIe policy;
- claims that have not survived evidence review.

We welcome clean-room summaries, public documentation links, register-level read-only captures, and independently reproducible reasoning.

## Credits

This work builds on substantial public community research. In particular, the [CMP 170HX technical wiki](https://github.com/Consensus-Protocol/cmp170hx), [Jon Pry’s paper](https://doi.org/10.5281/zenodo.20916112), the [Bayley cmpunlocker fork](https://github.com/bayley/cmpunlocker), and [Amogh Munikote’s Gen3 branch](https://github.com/amoghmunikote/cmpunlocker/tree/Gen3) shaped the starting point and the questions we tested.

The complete annotated list is in [Public references and acknowledgements](docs/REFERENCES.md). Linking a project means we used or reviewed it; it does not mean its authors endorse this repository, or that we accept every conclusion in it.

## Status and ETA

There is no defensible completion date for Gen3 yet.

- If the remaining reversible code-path hypothesis is real, progress may take focused days to weeks.
- If the capability publisher is effectively fixed by OTP or authenticated pre-GSP firmware, there may be no software-only solution.

That uncertainty is the research question—not something this README hides.

## License

Original documentation, diagrams, repository metadata, and visual assets are licensed under [Creative Commons Attribution 4.0 International](LICENSE). See [NOTICE](NOTICE) for the suggested attribution and third-party-material boundary.

---

<p align="center">
  <strong>Measure the capability. Preserve the evidence. Never confuse a displayed speed with a physical link.</strong>
</p>
