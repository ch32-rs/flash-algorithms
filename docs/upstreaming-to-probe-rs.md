# probe-rs maintainer guide

This guide is for ch32-rs maintainers with push access to
[the probe-rs fork](https://github.com/ch32-rs/probe-rs). Use the fork's `master`
as a mirror of upstream `master`. Publish a topic branch in the fork and open
the pull request directly against `probe-rs/probe-rs:master`.

## Set up the local clone

Clone the fork once. For an existing clone, check `git remote -v`. Use `origin`
for `ch32-rs/probe-rs` and add `upstream` if it is missing.

```sh
git clone https://github.com/ch32-rs/probe-rs.git
cd probe-rs
git remote add upstream https://github.com/probe-rs/probe-rs.git
```

Fetch upstream before starting work. Fast-forward the fork's `master`
periodically and after upstream merges. If Git rejects a push to `master`,
inspect the divergence before syncing.

```sh
git fetch upstream
git push origin upstream/master:refs/heads/master
```

Create a topic branch from the fetched upstream tip. Replace
`add-ch32-targets` with a name for your change.

```sh
git switch -c add-ch32-targets upstream/master
```

## Prepare the target YAML

1. For CH32 targets, update the chip data in [ch32-data](https://github.com/ch32-rs/ch32-data)
   if the package or memory map needs a correction. Use the corresponding
   submodule pin and generate the YAML in the [flash-algorithms checkout](../README.md#generate-ch32-target-yamls).
   Record both commit IDs for the upstream PR.
2. Compare the output with the files under `probe-rs/targets/` in the topic
   branch. For new packages that use an existing flash controller and memory
   map, add the variants and reuse the existing algorithms where they cover
   the regions. Update the flash blobs and entry points together when the
   algorithm changes. Review the diff for unrelated blob changes and check
   flash and RAM ranges, aliases, erase geometry, and option-byte layouts
   for the changed targets.
3. Carry over existing `chip_detection` and other hand-maintained fields.
   For new WCH-Link detection entries, use the chip ID reported by
   `AttachChip` and verify the mask and its matches across the affected
   targets. Keep explicit `--chip` selection for unknown or ambiguous IDs.
   Check each layout when option bytes select the flash/RAM split. Include
   any driver changes the new targets need to attach, such as support for
   a new WCH-Link family code.

### CH5xx algorithms

Build the standalone crate using the [CH5xx build instructions](../README.md#build-ch5xx-algorithms).
From the probe-rs clone, use `target-gen elf` to extract the flash algorithms
from the ELFs built by `ch564`, `ch569`, and `ch595`. This example uses sibling
checkouts.

```sh
cargo run --locked -p target-gen -- elf --name ch569-usr-code \
  ../flash-algorithms/algos-ch5xx/ch569/target/riscv32imac-unknown-none-elf/release/usr-code \
  /tmp/ch569-usr-code.yaml
```

Review the extracted algorithm's load address and flash geometry before
copying it into the target family. The generated template needs the chip's
core and memory map.

The shared `algos-ch5xx/ch5xx` crate uses position-independent ELFs with
explicit entry points. Extract the loadable bytes with
`rust-objcopy -O binary` and inspect the entry-point symbols with
`rust-nm --defined-only --numeric-sort`. These commands come from
`cargo-binutils` and use the `llvm-tools` Rust component. The equivalent
LLVM tools also work.
Encode the bytes as base64 for `instructions` and set the `pc_*` offsets
relative to the first loadable byte. For a text-only ELF, set
`data_section_offset` to the byte length of the blob. Leave `load_address`
unset for the shared blob so probe-rs can place it in the target's RAM.
Check the flash ranges and erase sizes for each target.

## Validate the topic branch

Run these from the probe-rs clone. Reformat each edited target file, then
check the target directory and the built-in registry. Substitute your target
file and chip name in the example commands.

```sh
cargo run --locked -p target-gen -- reformat probe-rs/targets/CH32V00X_Series.yaml
cargo run --locked -p target-gen -- reformat --check probe-rs/targets
cargo test --locked -p probe-rs --features builtin-targets --lib validate_builtin
cargo run --locked -p probe-rs-tools --bin probe-rs -- chip info CH32V006F4U6
cargo fmt --all -- --check
git diff --check
```

Check the chip info for each added or changed variant. For changes to a
driver or algorithm, run its tests and exercise attach, erase, program, and
readback on a board you can reflash. For new auto-detection entries, check
the device selected without `--chip`. Record the part, probe and firmware,
and the operations and layouts you tested. Call out any checks that still
need hardware.

## Submit upstream

Read the [upstream contribution guide](https://github.com/probe-rs/probe-rs/blob/master/CONTRIBUTING.md)
and add a short fragment in `changelog/` for the user-visible change. Batch
related targets in one PR. In the description, list the chips being added
or updated, link the source revisions, and summarize the test results.

Commit the change, push the topic branch to the fork, and choose upstream
`master` as the base.

```sh
git push -u origin add-ch32-targets
gh pr create --repo probe-rs/probe-rs --base master \
  --head ch32-rs:add-ch32-targets \
  --title 'Add CH32 targets' --body-file /path/to/pr-description.md
```

[probe-rs #4870](https://github.com/probe-rs/probe-rs/pull/4870) is an example
of a target batch sent upstream from the ch32-rs fork.
