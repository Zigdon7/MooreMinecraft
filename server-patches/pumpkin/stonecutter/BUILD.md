# Local build notes

No system packages are required or installed. Use existing user-local tools:

```sh
export PATH=/home/mc/.cargo/bin:/home/mc/.local/share/saturn-tools/bin:$PATH
export CARGO_BUILD_JOBS=1 CRATE_CC_NO_DEFAULTS=1
export CC='/home/mc/.local/share/saturn-tools/zig cc -target x86_64-linux-gnu'
export AR='/home/mc/.local/share/saturn-tools/zig ar'
cargo test --locked -p pumpkin-protocol --lib
cargo test --locked -p pumpkin-inventory --lib stonecutter
cargo rustc --locked --release -p pumpkin -- -C lto=thin -C llvm-args=-threads=1
```

The default fat-LTO final compile was deliberately stopped when memory pressure
threatened the running game services. Do not retry it blindly on this 8 GiB host.
A trial with LTO off failed because the LLVM 22 Zig linker cannot read the LLVM 23
Rust bitcode archives. ThinLTO in rustc keeps bitcode processing in the matching
LLVM version; cap its threads to keep peak memory bounded. Retain the final
compiler flags with artifact provenance; do not describe this as a stock binary.

Pumpkin core's build script watches `.git/HEAD` as a directory path, whereas Git
worktrees have a `.git` file. This can cause conservative rebuilds on repeated
Cargo invocations. Do not move or rewrite shared Git metadata to work around it.

Run `check-eyeblossom-fix.py` on candidate source, then verify actual executable
hash, shared staging startup and the matching published engine manifest. Automated
tests and status pings are not GUI gameplay or particle-transition proof.
