# ch32-rs flash-algorithms

Flash algorithms for WCH CH32 and CH5xx MCUs. The CH32 algorithms use
`ch32-metapac`, and `xtask` combines their binaries with chip metadata from
[ch32-data](https://github.com/ch32-rs/ch32-data) to generate
[probe-rs](https://probe.rs) target YAMLs.

See the [probe-rs maintainer guide](docs/upstreaming-to-probe-rs.md) to submit
new or updated targets upstream.

## Coverage

The CH32 algorithms are grouped by flash peripheral and CPU architecture.
`f1` builds the same `flash_v1` logic for Cortex-M3 that `v1` uses for QingKe
RISC-V. They build separately because their ch32-metapac chip features differ.
This table describes the algorithms in this repository. Built-in target
coverage depends on the probe-rs revision you use.

| Crate                | Flash peripheral | Target triple                       | Chip families |
| -------------------- | ---------------- | ----------------------------------- | ------------ |
| `algos/v0`           | `flash_v0`       | `riscv32ec-unknown-none-elf`        | CH32V003, CH641 |
| `algos/v00x`         | `flash_v00x`     | `riscv32ec_zmmul-unknown-none-elf`  | CH32V002/4/5/6/7, CH32M007 |
| `algos/v1`           | `flash_v1`       | `riscv32imac-unknown-none-elf`      | CH32V103 |
| `algos/v3`           | `flash_v3`       | `riscv32imac-unknown-none-elf`      | CH32V203/V208, CH32V30x/V317 |
| `algos/v4x7`         | `flash_v4x7`     | `riscv32imac-unknown-none-elf`      | CH32V407, CH32V467 |
| `algos/x0`           | `flash_x0`       | `riscv32imac-unknown-none-elf`      | CH32X033/X034/X035, CH643 |
| `algos/l1`           | `flash_l1`       | `riscv32imac-unknown-none-elf`      | CH32L103, CH32M103 |
| `algos/h4`           | `flash_h4`       | `riscv32imac-unknown-none-elf`      | CH32H415/H416/H417 |
| `algos/f1`           | `flash_v1`       | `thumbv7m-none-eabi`                | CH32F103 (Cortex-M3) |
| `algos-ch5xx/ch5xx`  | `FLASH_ROM`      | `riscv32imac-unknown-none-elf`      | CH570/571/572/573, CH581/582/583/584/585, CH591/592, CH584X (PIC CodeFlash + DataFlash) |
| `algos-ch5xx/ch569`  | `FLASH_ROM`      | `riscv32imac-unknown-none-elf`      | CH565/CH569 (CodeFlash + DataFlash) |
| `algos-ch5xx/ch564`  | `FLASH_ROM`      | `riscv32imac-unknown-none-elf`      | CH564 (192K/448K configurations, CodeFlash + DataFlash) |
| `algos-ch5xx/ch595`  | `FLASH_ROM`      | `riscv32imac-unknown-none-elf`      | CH595, CH596 (page-latch CodeFlash) |

Each CH32 family crate builds `usr`, `sys`, and `ob` for user flash, system
flash, and option bytes. VND (vendor / ESIG) is read-only.

### CH5xx flash regions

`algos-ch5xx/ch5xx` is a standalone workspace crate. Its binaries follow the
datasheet's user-area split: `usr-code` (用户应用程序存储区, `CodeFlash`) and
`usr-data*` (用户非易失数据存储区, `DataFlash`). The probe-rs regions keep the
datasheet's English names (`CodeFlash` / `DataFlash` / `BootLoader` /
`InfoFlash`). `BootLoader` (24 KiB at `0x78000`) is mapped read-only and reads
back correctly over the debug bus. The 8 KiB info block is split like the
datasheet: `UserInfo` (`0x7E000..0x7F000`, tool-settable user config) and
`InfoFlash` (`0x7F000..0x80000`, undocumented system area). Both are read-only;
only a few words are programmed and the rest reads as the blank sentinel
(`0xF3F9BDA9`, `0xF5F9BDA9` on CH57x/58x). There is no `boot` or `info` binary:
neither area has an erase/write path.

| Binary             | Region      | Frame address                        | Chips                                                       |
| ------------------ | ----------- | ------------------------------------ | ----------------------------------------------------------- |
| `usr-code`         | `CodeFlash` | absolute; `addr + 0x80000` on CH584X | CH570/571/572/573, CH581/582/583/584/585, CH591/592, CH584X |
| `usr-data`         | `DataFlash` | `0x70000 + off`                      | CH571/CH573, CH581/CH584/CH585                              |
| `usr-data-0x80000` | `DataFlash` | `0xF0000 + off`                      | CH582/CH583, CH591/CH592                                    |
| `usr-data-584x`    | `DataFlash` | 0-based engine                       | CH584X                                                      |

`usr-code` is position-independent and shared across the family; it enforces the
per-chip CodeFlash ceiling dynamically via `R8_CHIP_ID` (`0x40001041`).
CH584X shares `R8_CHIP_ID` (`0x92`) with CH581/CH584/CH592 but has 480 KiB of
CodeFlash at a different engine frame address (`addr + 0x80000`). The basic
chip ID is checked first, and only the `0x92` group reads the ISP585 model code
`(*(uint32_t *)0x7F024 & 0x0F) == 0x08` to select the CH584X path; ISP585's
conservative 448 KiB `RB_BOOT_LOADER` limit applies when `R8_GLOB_CFG_INFO`
bit 5 is set. That discriminator is a Flash read, so it is checked at the top
of every entry point, before `unlock_and_reset`: reading Flash between the
unlock and the erase command leaves the CH592 engine busy forever. It is not
cached in a `static mut`, because the linker would place that at an absolute
RAM address while probe-rs loads this position-independent blob at the start of
the target's RAM region (CH571/CH573 start at `0x20003800`).
The DataFlash protocol is not a CodeFlash alias (256-byte `0x81` erase,
byte-wise `0x02` program, `0x0B` engine reads).

`usr-data` and `usr-data-0x80000` share `src/usr_data.rs` and differ only in
whether the engine frame address includes the `0x80000` bit. `usr-data-584x`
uses its own `src/usr_data_584x.rs`: CH584X addresses its 512 KiB DataFlash 0-based in the
engine and erases in 4 KiB blocks, while probe-rs exposes it at the program-view
base `0x80000`. That CH584X mapping is inferred from the ISP585 disassembly; no
board has run it.

The binaries are selected statically in the probe-rs target YAML because
`R8_CHIP_ID` collides between the generations: `0x92` covers CH581 and CH584
(no `0x80000` bit) as well as CH592 (`0x80000` set). CH584X also shares `0x92`
and the WCH-Link device id with CH584, so `--chip CH584X` is required for the
target memory map; both algorithms check `R8_CHIP_ID == 0x92` first and only
then read the ISP585 model code at `0x7F024` (reserved on CH570/572). CH570/CH572
have no DataFlash.

CH595/CH596 use a newer hardware pre-program/erase/page-latch Flash controller
at `0x40001800..0x40001820` (`CH59x_flash.c`) rather than the SPI-like
`0x40001800..0x40001806` interface, so they live in their own crate. CH586/CH587
have up to 960 KiB CodeFlash, and CH577/CH578/CH579 are Cortex-M0 parts; none
of them are covered by `algos-ch5xx/ch5xx`.

`algos-ch5xx/ch569` covers CH565/CH569 CodeFlash (448 KiB) and DataFlash
(32 KiB at `0x70000`), both in 4 KiB sectors. Its `usr-code` and `usr-data` binaries
share the SYS-block flash window (`0x40001014`/`18`/`1a`), start commands with
`CTRL=7` rather than the CH57x/CH58x/CH59x `CTRL=5`, and are linked into RAMX
at `0x20020008`. The engine address space is 32 KiB DataFlash at `0..0x8000`
followed by CodeFlash at `0x8000..0x78000`, so `usr-code` sends `CPU + 0x8000` and
`usr-data` sends `CPU - 0x70000` (`libISPEM569.a` does the same).

`algos-ch5xx/ch564` covers CH564's 192 KiB and 448 KiB CodeFlash layouts plus
the 32 KiB DataFlash at `0x30000`/`0x70000`. CH564's controller is at
`0x40400018`/`0x4040001a`: erase/program frames use `CTRL=3` with a `6` prefix,
reads use `CTRL=7`, and both modes add an 18-NOP delay after each access. The
algorithms read InfoFlash `0x3007` at init to pick the memory configuration, so
the same binaries serve both `CH564` and `CH564-512K`.

`algos-ch5xx/ch595` covers CH595/CH596: 240 KiB CodeFlash at `0`, 2 KiB
sectors, 256-byte page latch, and no user DataFlash. Programming is a hardware
state machine (`CH59x_flash.c`): pre-program, erase, clear the page latch, load
256 bytes through `R32_FLASH_DATA`, then start page program, polling
`R32_FLASH_STATUS` bit 31/bit 19 for busy/ready. The safe-access signature opens
`R32_GLOBAL_CONFIG = 0xE1` for the whole operation. The two parts have different
`R8_CHIP_ID` values (`0x97`/`0x96`) but share the WCH-Link chip ID `0xcb`.
Use an explicit `--chip` to select between these parts in probe-rs.

## Repo layout

`ch32-metapac` isn't pinned via crates.io or git rev — it's built from a
[`ch32-data`](https://github.com/ch32-rs/ch32-data) submodule and consumed
through a `path` dep. The submodule sha is the single source of truth for
both the chip JSON xtask reads and the PAC the algos link against.

```
flash-algorithms/
├── ch32-data/                  # submodule — pinned sha
│   └── build/                  # generated by `xtask --bootstrap-only` (gitignored)
│       ├── ch32-metapac/       # ← algo path dep target
│       └── data/chips/*.json   # ← xtask reads these
├── algos/{common,v0,v00x,v1,v3,v4x7,l1,x0,h4,f1}/
├── algos-ch5xx/{ch5xx,ch564,ch569,ch595}/  # standalone CH5xx flash algorithms
└── xtask/                      # standalone crate, NOT in the algos workspace
```

`xtask` lives outside the algos workspace because Cargo validates every
workspace member's manifest on any workspace command — including the
ch32-metapac path dep that doesn't exist until xtask has run its bootstrap.

## Build and generate targets

Install Rust nightly with `rust-src` and clone the repository with its
submodule.

```sh
rustup toolchain install nightly --component rust-src
git clone --recurse-submodules https://github.com/ch32-rs/flash-algorithms.git
cd flash-algorithms
```

For an existing clone, run `git submodule update --init --recursive` to check
out the pinned `ch32-data` revision.

### Generate CH32 target YAMLs

```sh
cargo run --manifest-path xtask/Cargo.toml
```

`xtask` generates the chip JSON and PAC if needed, builds the family crates
under `algos/` with nightly, and writes one YAML per family to the ignored
`generated/` directory. Each file contains the supported packages and memory
layouts for that family. The generator skips chips without a matching flash
algorithm and leaves `chip_detection` for the probe-rs target files.

To build a single CH32 algorithm crate, bootstrap the PAC first and build from
the crate directory so Cargo reads its `.cargo/config.toml`.

```sh
cargo run --manifest-path xtask/Cargo.toml -- --bootstrap-only
(cd algos/v0 && cargo +nightly build --release)
```

### Build CH5xx algorithms

Build the standalone crate you need. For example:

```sh
(cd algos-ch5xx/ch5xx && cargo +nightly build --release)
```

The ELFs are under the crate's `target/riscv32imac-unknown-none-elf/release/`
directory. This build uses the crate's own flash implementation and linker
configuration. See the [maintainer guide](docs/upstreaming-to-probe-rs.md#prepare-the-target-yaml)
to bring the ELFs into probe-rs.

### Update the ch32-data pin

This example moves the submodule to the latest `ch32-data` `main`. Pass a
specific commit to `switch --detach` to use a different revision. Remove
`ch32-data/build/` before regenerating because bootstrap reuses existing
outputs.

```sh
git -C ch32-data fetch origin
git -C ch32-data switch --detach origin/main
rm -rf ch32-data/build
cargo run --manifest-path xtask/Cargo.toml
git add ch32-data
```

## Formatting

`cargo fmt --all` from the repo root reaches into the generated
`ch32-data/build/ch32-metapac/` path dep and complains about code we don't
own. Mirror CI instead:

```
find algos algos-ch5xx xtask -name '*.rs' -not -path '*/target/*' -print0 \
  | xargs -0 rustfmt --edition 2024
```

## License

Dual-licensed under MIT or Apache-2.0 at your option.
