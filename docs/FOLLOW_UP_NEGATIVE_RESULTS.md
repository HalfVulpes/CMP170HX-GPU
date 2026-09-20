# Follow-up negative results: logical request is not physical Gen3

## Scope and publication boundary

This page is a sanitized summary of a later, controlled lab observation on a
CMP 170HX. It contains no executable procedure, mutation sequence, firmware or
driver material, machine identity, private path, raw log, binary hash, or
security-sensitive implementation detail.

The implementation that reached the observed logical request state is not
published and is not a reproducible method. This document reports only the
physical negative result and the read-only health checks around it. It does
not change the repository's safety policy or authorize a hardware experiment.

## Claim

On the observed card, a logical Gen3 request state was still insufficient to
make the endpoint advertise, target, or negotiate Gen3. The physical link
remained Gen2 x16.

## Sanitized observations

| Observation | Result | Interpretation boundary |
|---|---|---|
| Logical/request layer | The official speed request reached its physical-transition path, but completed with a target/current mismatch | This is not a claim that endpoint capability changed |
| Endpoint capability/target layer | Endpoint Link Capability, CAP2, and target-speed readbacks remained Gen2 | The endpoint-facing capability/target plane is earlier or more authoritative than the tested logical request state |
| Two-second high-rate trace | 463,712 paired root/endpoint Link Status samples; every sample remained Gen2 x16 | Rules out an observed transient Gen3 interval within that capture window; it cannot rule out every possible future implementation |
| Training evidence | The root showed 214 brief training pulses; the endpoint showed no sampled Training state | Root-side activity does not establish endpoint Gen3 entry |
| Retained counters | A single request produced a large bounded endpoint Recovery-counter increase, while retained Equalization, lane, PHY, data-link, AER, and Xid evidence remained clean | Recovery happened, but no measured evidence establishes Recovery.Equalization or 8.0 GT/s signaling |
| Root-only controls | Pre-arming the root target and an equalization request did not alter the final Gen2 result | Root policy is necessary at most; it is not sufficient |

The surrounding health checks found no width loss, persistent Training state,
fatal AER/DPC, Xid, or fallen-off-bus event. The card was restored to the
known Gen2 x16 baseline after the observation.

## What this changes

The result strengthens the existing capability-first model. It narrows the
remaining unknown to the endpoint capability/target plane, or to an earlier
publisher/latch that governs that plane. It weakens explanations based solely
on root-port target selection, repeated retraining, or root equalization
controls.

It does **not** demonstrate any of the following:

- a reversible endpoint capability override;
- a physical Gen3 transition;
- a valid signal-integrity diagnosis;
- a safe or general-purpose software method;
- a reason to modify firmware, OTP/fuses, board straps, or status fields.

## Evidence classification

The sample count, link observations, and health outcome above are direct lab
measurements, but only an anonymized summary is published because the raw
evidence contains private operational material and the implementation is not
suitable for release. Treat this page as a negative research report, not as
independently reproducible proof. A public, independent reproduction should
follow the evidence requirements in [EVIDENCE.md](EVIDENCE.md) and must not
reuse any non-public implementation.

## Consequence for future work

Before any new physical-training work, the decisive public readbacks remain:

```text
endpoint CAP2 advertises Gen3
endpoint VSEC DEVICE reports Gen3 capability
endpoint target-speed readback accepts Gen3
endpoint and root Link Status both sustain 8.0 GT/s at the intended width
```

Until those conditions are independently true, changing training frequency,
equalization timing, retimer settings, or visible status cannot establish a
Gen3 result.
