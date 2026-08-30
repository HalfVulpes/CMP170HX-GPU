# Contributing

Thank you for helping turn a single-card investigation into a falsifiable community result.

## Good contributions

- public documentation that identifies a fuse, capability producer, reset domain, retimer, or training sequence;
- read-only captures from a clearly identified CMP 170HX;
- independent binary decoding described without redistributing proprietary binaries;
- corrections to register semantics or evidence classification;
- same-card or same-platform comparisons with preserved provenance;
- documentation, diagrams, translations, and accessibility improvements.

## Please do not submit

- proprietary source, leaked documentation, copyrighted firmware, VBIOS images, keys, or licenses;
- credentials, private IP addresses, ECIDs, serial numbers, or machine-identifying logs;
- scripts that write OTP, fuses, RIR, EEPROM, VBIOS, boot firmware, or board controllers;
- a status-patching method presented as a physical link-speed result;
- unbounded retraining or a mutation recipe without containment and recovery analysis.

## Research finding template

Include:

1. **Claim** — one precise sentence.
2. **Hardware** — GPU PCI ID, memory variant, board revision if known, platform/root port.
3. **Stage** — pre-driver, post-DevInit/pre-GSP, post-GSP, or another exact boundary.
4. **Reset provenance** — no reset, FLR, hot reset, fundamental reset, PERST#, or power cycle.
5. **Method** — read-only or mutating; exact tool versions.
6. **Raw observation** — attach or quote the smallest sufficient output.
7. **Integrity** — SHA-256 for files.
8. **Health** — width, training state, AER/DPC/LaneErrStat, kernel errors.
9. **Interpretation** — clearly separate measurement from inference.
10. **Safety** — what was not changed and how the final state was confirmed.

## Pull requests

- Keep English as the default repository language.
- Chinese documentation belongs under <code>wiki/</code>.
- Use relative links.
- Avoid large binaries.
- Update the evidence matrix when changing a technical claim.
- State whether the change is documentation-only, read-only research, or mutation-related.

Maintainers may edit or reject a technically interesting submission if its provenance, licensing, privacy, or safety boundary is unclear.
