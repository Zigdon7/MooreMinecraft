# Automated checks

Source: 5c1133fa33dbed042682e5ca15cfcf1837625ae1.

Supporting library tests on the combined candidate: pumpkin-data 83, pumpkin-inventory 37, pumpkin-protocol 146, pumpkin-util 87; all 353 pass, no ignored tests.

Final combined candidate 5c1133f: all 711 core tests pass, including eight fishing regressions. The final source retains the base Entity.tick, confirmed required by vanilla FishingHook.tick -> Projectile.tick -> Entity.tick. Full core suite: 711 passed, zero failed, zero ignored; 151.44 seconds. Total core plus supporting: 1064 tests passed.

Source eyeblossom preflight: PASS. git diff --check: PASS. No Wasm host ABI, Cargo feature or plugin binary change; production Atlas imports remain pumpkin:plugin/*@0.1.0. Actual guest load still needs runtime verification.

Existing workspace warnings: unused pumpkin-api-macros and pumpkin-plugin-utils dependencies; proc-macro-error2 future incompatibility warning. No gameplay acceptance inferred from these results.

## Runtime comparison

The frozen candidate fd3349faa9bfa01e200c90220f5b0a838a6222a806d5204b9cfc4841b39e7c24 clean-boots twice with Atlas 0.2.4 and shuts down cleanly. Its previously approved fs.read.data/fs.write.data capabilities are reused, not newly granted.

Dynamic unload succeeds but subsequent plugin load fails initialization with `Permission saturn-atlas:command.use is already registered`; the console misleadingly prints loaded successfully although plugin list shows zero active plugins. This exact error reproduces on the unchanged production baseline 1ee1ae55 in an independent loopback world. It is not a fishing regression and is not fixed by this candidate. Do not dynamically reload Atlas; use a normal server restart. Final shared-staging tests must verify it stays active through datapack reload and a clean restart.

Shared staging 25566: same fd3349fa candidate installed and running; Atlas remains active through datapack reload and clean server restart. Stonecutter (6,101,6) and water pool (22,103,1) persist after save/restart. Downloaded release binary/manifest match the installed and running engine hash. Full staging backup was gzip/archive/hash verified before replacement. No authenticated joins observed; GUI, real catch/item pickup/XP, particles and remote reachability are still unverified. Production remains unchanged.
