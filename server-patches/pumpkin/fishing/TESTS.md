# Automated checks

Source: 5c1133fa33dbed042682e5ca15cfcf1837625ae1.

Supporting library tests on the combined candidate: pumpkin-data 83, pumpkin-inventory 37, pumpkin-protocol 146, pumpkin-util 87; all 353 pass, no ignored tests.

Final combined candidate 5c1133f: all 711 core tests pass, including eight fishing regressions. The final source retains the base Entity.tick, confirmed required by vanilla FishingHook.tick -> Projectile.tick -> Entity.tick. Full core suite: 711 passed, zero failed, zero ignored; 151.44 seconds. Total core plus supporting: 1064 tests passed.

Source eyeblossom preflight: PASS. git diff --check: PASS. No Wasm host ABI, Cargo feature or plugin binary change; production Atlas imports remain pumpkin:plugin/*@0.1.0. Actual guest load still needs runtime verification.

Existing workspace warnings: unused pumpkin-api-macros and pumpkin-plugin-utils dependencies; proc-macro-error2 future incompatibility warning. No gameplay acceptance inferred from these results.
