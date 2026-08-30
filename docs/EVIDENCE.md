# Evidence and claim boundaries

This page separates direct measurements from reconstruction and open hypotheses. The distinction is deliberate: PCIe status spoofing and incomplete reset provenance can otherwise make a Gen2 link look like progress.

## Confidence labels

| Label | Meaning |
|---|---|
| **Measured** | Captured directly from the target card or platform with preserved raw evidence |
| **Reproduced** | Independently repeated or checked by a second method |
| **Correlated** | Source, specification, and/or binary behavior align with the measurement |
| **Inferred** | Best explanation of the available evidence, but not directly observed |
| **Open** | A concrete unanswered question |
| **Rejected** | Contradicted by measurement or control-flow analysis |

## Current claim matrix

| Claim | Status | Basis |
|---|---|---|
| The card currently links at Gen2 x16 | **Measured** | Repeated endpoint/root status and terminal experiment records |
| Root-port target Gen3 can latch | **Measured** | Readback during v3/v4 |
| GPU XP policy fields can latch | **Measured** | Exact before/write/after telemetry |
| 501 bounded speed-change attempts remain Gen2 | **Measured** | v4 revised4 terminal record |
| Endpoint CAP2 advertises only Gen1+Gen2 | **Measured** | CAP2 <code>0x06</code> |
| VSEC DEVICE Gen3 capability is clear | **Measured** | Read-only bit 12 capture |
| XVE hierarchy Gen3 policy is set | **Measured** | <code>0x00088610 = 0x00001001</code> |
| <code>0x00820250[0]</code> is asserted | **Measured** | Exact-card privileged read |
| Gen3 support uses fuse-not-set AND hierarchy-set | **Correlated** | Driver-source semantics plus independent exact-binary decoding |
| GSP is the original CAP2 publisher | **Rejected** | Pre-GSP captures already show the non-Gen3 values |
| A reversible resident-code policy bypass exists | **Open** | Instruction target mapped; write/delivery not demonstrated |
| The card can physically negotiate 8.0 GT/s | **Open** | No observed Gen3 link |

## Minimum evidence for a future Gen3 claim

A credible physical Gen3 report should include all of the following:

1. Endpoint and upstream-port Link Status showing 8.0 GT/s and the expected width.
2. Two independent reads separated in time.
3. LTSSM training clear and link ready.
4. Endpoint CAP2 and VSEC capability readbacks.
5. Root and endpoint target-speed readbacks.
6. AER/DPC/LaneErrStat and kernel health.
7. A cold-boundary or reset-provenance description.
8. Raw logs plus SHA-256 hashes.
9. No patched display/status path.

An <code>lspci</code> line by itself is not sufficient.

## What is intentionally unpublished

Private evidence archives contain machine-specific recovery and fault-containment material. They are not copied here because they include operational details and artifacts that are unnecessary for public peer review. Public claims should be supportable without exposing credentials, proprietary source, firmware blobs, or one-shot mutation payloads.
