# Research roadmap

This is a decision tree, not a promise to execute every branch.

## R0 — Peer review the capability model

Goal: falsify or strengthen the current abstract predicate:

    Gen3Supported = !0x00820250[0] && 0x00088610[12]

Useful work:

- find public documentation for the fuse selector and reset domain;
- independently decode the exact supported-speed-vector producer;
- identify any earlier capability producer that contradicts the model;
- compare another unmodified CMP 170HX with preserved provenance.
- independently test whether a logical Gen3 request can coexist with an
  unchanged endpoint capability/target plane, without relying on a private
  implementation; see [the sanitized follow-up result](FOLLOW_UP_NEGATIVE_RESULTS.md).

Exit condition: the model is either independently supported or replaced by a better one.

## R1 — Determine the first publisher

Use read-only stages:

1. platform/option-ROM complete, before NVIDIA Linux code;
2. after GFW/DevInit, before GSP-RM;
3. after GSP-RM.

Compare CAP2, VSEC DEVICE, VSEC hierarchy, targets, and link status. Do not enable BAR decoding merely to collect an “earlier” BAR0 read; that would change the state being measured.

Exit condition: assign the first observed capability transition to a reset/firmware stage.

## R2 — Classify authenticated write capability

Before considering protected-code modification, distinguish:

- coherent sysmem write works;
- protected-code-region write is denied;
- completion/error reporting is incomplete;
- address/context mapping is wrong.

Required properties:

- one exact four-byte control;
- immutable before/after host evidence;
- no GSP start and no PCIe policy mutation;
- complete fail-closed containment;
- independent source/object/binary review.

Exit condition: a verified write result, positive or negative.

## R3 — Capability readback before training

Only if R2 supports a reversible protected-policy experiment:

    0x00820250 bit0 == 0
    0x0008860c bit12 == 1
    0x000880a4 & 0xfe == 0x0e

If these do not all hold, stop. Do not compensate by changing visible status.

## R4 — One bounded physical training experiment

Only after capability readback passes:

- exact one-shot authorization;
- independently reviewed recovery;
- root/endpoint telemetry before and after;
- bounded LTSSM attempts;
- immediate stop on width loss, Gen1 fallback, active training, AER/DPC, or policy drift;
- final hardware Off and evidence seal.

The later negative observation does not relax this gate. In particular, a
root-side training pulse, a Recovery counter, a visible policy value, or an
equalization-control write is not proof that the endpoint entered Gen3
equalization.

## Deferred

- Gen4;
- ECC enablement;
- persistent firmware modification;
- board-level strap or resistor work;
- OTP/RIR operations.

These are outside the present public research scope.
