# Glimmer RO-KB Protocol

1. Orient first: `glimmer summary .` (or read `_glimmer-index.json`).
2. Query safely (metadata-only by default): `glimmer query . --type concept` and `glimmer neighbors . <node-id> --hops 1`.
3. Search prose: `glimmer search . "<terms>"`.
4. Put external cited papers under `references/` (`type: reference`) with epistemic edges (`supports`, `challenges`, `contradicts`, `overlaps-with`, `extends`, `addresses-concept`).
5. Put project outputs under `publications/` (`type: publication`, `role: project-output`).
6. Execute reproducible runs with `glimmer run . --experiment <id> -- <command>`.
7. After edits, run `glimmer sync .` and `glimmer doctor . --strict`.
