# Automated checks

Source: 5c1133fa33dbed042682e5ca15cfcf1837625ae1.

Supporting library tests on the combined candidate: pumpkin-data 83, pumpkin-inventory 37, pumpkin-protocol 146, pumpkin-util 87; all 353 pass, no ignored tests.

Prior combined candidate 412f3d0: all 711 core tests pass, including eight fishing regressions. Final source additionally retains the base Entity.tick, confirmed required by vanilla FishingHook.tick -> Projectile.tick -> Entity.tick. The final-source full core suite is being rerun; do not label the earlier suite as final-source evidence.

Existing workspace warnings: unused pumpkin-api-macros and pumpkin-plugin-utils dependencies; proc-macro-error2 future incompatibility warning. No gameplay acceptance inferred from these results.
