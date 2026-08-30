# Safety, legal, and publication boundaries

## Research safety

GPU firmware, PCIe policy, fuses, boot configuration, and board-control experiments can make a device or host temporarily or permanently unavailable. A reversible-looking register write may be latched across a reset domain that was not understood.

This repository does not grant authorization to operate any hardware.

Before any private experiment, responsible practice includes:

- a known-safe restore path independent of the experimental driver;
- a bounded one-shot mechanism;
- out-of-band power control and terminal evidence;
- hard-Off as the emergency containment action;
- immutable evidence and no automatic retry;
- explicit stop conditions for width loss, Gen1 fallback, training, AER/DPC, Xid, or loss of the endpoint;
- separate review and authorization.

## Never infer physical success from presentation

Changing Link Status, capability fields, driver telemetry, or user-space output does not establish an 8.0 GT/s electrical link. A physical claim needs independent endpoint and upstream-port status, stable repeated reads, clean training state, and error telemetry.

## Publication boundary

Do not publish:

- material you are not legally permitted to redistribute;
- proprietary source or confidential documentation;
- signed firmware, VBIOS, license blobs, or keys;
- credentials, host/BMC addresses, serial numbers, ECIDs, or private lab topology;
- mutation payloads whose safe recovery has not been independently reviewed.

It is normally possible to discuss a finding through clean-room semantics, offsets, measured values, pseudocode, hashes, and public references without redistributing the underlying protected material.

## Vulnerability disclosure

If a finding could bypass a security boundary rather than merely explain product configuration, do not open a public issue with weaponizable details. Contact the affected vendor through its security-reporting process first.

## No warranty

All material is provided for research discussion. Hardware work is at the operator’s own risk. Original repository material is licensed under CC BY 4.0, whose legal code includes the applicable warranty and liability disclaimers.
