# Saturn fishing candidate

Combined source commit: 5c1133fa33dbed042682e5ca15cfcf1837625ae1 (protected engine base 1d70914, fishing backport, stonecutter 8cff54d content, and bite-cycle regression).

Backport of existing upstream Pumpkin PR #3821, head 2dea56b54b44e03ad5c6e8a5084b4554a236a5ef. Upstream remains open, unmerged and conflicted as checked 2026-12-05. No upstream PR was opened.

Retains the base entity tick for fluid contact, previous position, portals, fire and void removal. Fixes owner spawn data for the Java fishing line, throw/rotation and collision, direct fluid-state driven bobbing and bite timers, retrieval, rod hand/durability and fishing events. Existing stonecutter, force-load/preload legacy ABI and eyeblossom mitigation are retained. Default features only; no guest ABI migration.

Eight focused fishing tests pass, including 20 successive real countdown bite/miss cycles, float convergence, throw direction/pitch and hook/owner/detach collisions. These tests do NOT exercise a real player's full cast/reel packet path, loot pickup/XP or client line/particle rendering.

Vanilla Java 26.3 server bytecode was fetched from Mojang's version manifest (verified against its published SHA-1) and inspected with JDK javap for FishingHook tick, water sampling, bob damping, bite windows and retrieve loot/XP. This is a reviewed backport, not full vanilla parity. Existing open-water loot predicate is simplified, so treasure eligibility is not claimed vanilla-exact.

## Build

Use the existing user-local Zig compiler with CRATE_CC_NO_DEFAULTS=1 and explicit CC target, as documented in ../stonecutter/BUILD.md. Build with single-job compilation and final single-thread ThinLTO; do not repeat the memory-heavy fat LTO attempt.

## Remaining acceptance

Join shared staging with a real Java 26.3 client. Cast into open water: see line and floating bobber; wait for bite, reel and verify caught item, XP and rod wear. Repeat main/offhand, early reel, missed bite, switch away from rod, and reconnect. Verify stonecutter still shows and consumes recipes. Cross eyeblossom day/night transitions without particle decode disconnect. Capture video. Automated tests, ping and console are not substitutes for this gameplay acceptance. Production promotion remains conditional on completing these gates and fresh verified full backup/rollback.

## Build-cache isolation

Use a candidate-private Cargo target directory. Reusing the old stonecutter release target produced stale pumpkin-util/pumpkin-data artifacts (missing the new Vector3 elementwise multiplication and EquipmentSlot::from_hand) despite the candidate sources containing both. That build failed and was not deployed. The final binary must come from /home/mc/fishing-fix/target, not the shared old target.

Durability/XP-bar acceptance must be done in Survival, not Creative. Pick up a rod from the Creative inventory first, then have the operator switch the authenticated staging player to Survival. Do not mistake Creative damage immunity or hidden XP bar for a fishing failure.
