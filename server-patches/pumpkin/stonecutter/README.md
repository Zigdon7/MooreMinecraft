# Saturn stonecutter candidate

Base: 1d70914962e8f71315af47bc93bfaaa31a06b8d3 (deployed protected eyeblossom + force-load + legacy preload ABI).
Adapted existing upstream PR https://github.com/Pumpkin-MC/Pumpkin/pull/4525,
head 1ecb2b13cdefa5aaedd77da71d3161d264d1de24; downloaded diff SHA256
19b46372d7ad3fa628185e240973a3fa4782e020befaaeeedb0fbfad53ca333f.
No unrelated fishing patch is included. No PR was opened.

The previous server defined UPDATE_RECIPES but never sent it. Java 26.3 clients use
its single-input recipe list to populate the stonecutter options. The candidate
sends recipes on join and reload, and fixes return/consumption of input on close,
result pickup and drop. It does not provide complete vanilla recipe parity:
item property sets are still empty. Unresolved dynamic tags are omitted.

Vanilla 26.3 server classes reviewed via JDK javap bytecode:
ClientboundUpdateRecipesPacket.STREAM_CODEC (property map then SingleInputSet),
SelectableRecipe.SingleInputSet.noRecipeCodec (entry list), and
StonecutterMenu.setupRecipeList / removed (input filtering and return input,
discard result preview). GUI rendering and full plugin-event reentrancy are not
independently play-tested. Bytecode captures are in /home/mc/stonecutter-fix/.

Checks on 2026-12-05:
- pumpkin-protocol library tests: 146 passed.
- stonecutter inventory regressions: 5 passed (stone/stone bricks offer chiseled
  result, normal pickup consumes one, close returns input without free output,
  Q charges once, shift-click crafts all 64 without leaving output).
- exact protected eyeblossom source preflight passes.
- no WIT, host ABI, plugin or client-pack sources changed.

Build uses the pre-existing user-local Zig C toolchain, not system packages:
/home/mc/stonecutter-fix/build-and-test.sh. Candidate hashes and runtime evidence
must be recorded after building; source checks alone are not runtime proof.
Shared staging: /home/mc/stonecutter-staging, port 25566, separate Creative world,
Java 26.3 protocol 777, online authentication enabled.

Before promotion: shared staging must run the exact candidate and matching
artifact manifest; verify running executable hash and relevant tests. Real-client
check: insert stone and stone bricks, choose chiseled stone bricks, pick up,
shift-click, Q-drop, close with input, reconnect and /reload. Capture the GUI.
Retain protected mitigation, fresh verified full backup, exact rollback binary
and matching Atlas WASM. Never copy staging world data into live.
