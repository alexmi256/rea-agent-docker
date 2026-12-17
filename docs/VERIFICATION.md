# Verification record

Commands:

```bash
scripts/verify.sh --image rea-agent-ghidra:7.2.0-linux-amd64   # one engine image
scripts/verify-all-engines.sh                                  # all four, one table
make verify ENGINE=hopper                                      # same, via make
```

The harness runs **inside the built image** as the host user, builds its own
fixtures, and drives REA exactly the way a client does. Raw output for every
check is kept under `work/verify-reports/<run-id>/logs/`.

Because the images differ only by engine, the harness reads
`/usr/local/share/rea/engine` and verifies **what that image actually carries**:
checks for an engine it does not ship are SKIPped with the reason
(`not in this image (engine: hopper)`), never failed. One harness therefore
verifies all four images, and the skip list is the honest statement of what a
single-engine image gives up.

## What the run establishes

| Area | Checks |
| ---- | ------ |
| Runtime | Node 24.x, REA `--version`, `rea providers`, provider discovery for the engines present |
| Engine profile | `/usr/local/share/rea/engine` marker, `engine.env` content, the `rea` wrapper that injects it, and that the container **healthcheck** calls this image healthy (shallow and deep) |
| Ghidra (images that carry it) | `doctor --provider ghidra` healthy; analysis of x86-64, AArch64, ARMv7, MIPS32 (BE + LE), RISC-V64, PowerPC and a Windows PE32+; `function`/`decompile`/`search`/`instructions` on the x86-64 fixture; a refusal of any ELF machine the release does not admit is reported as SKIP-with-reason, not failure |
| Hopper (images that carry it) | `doctor --provider hopper` healthy (the launcher digest is the one the vendor's signed release feed authenticates); headless demo-mode analysis, decompilation and string search of the x86-64 fixture (private Xvfb display) |
| Static | `inspect-binary-layout` (pwntools 4.15.0), `inspect-sqlite-database`-family routing, `inspect-managed-artifact`/`-members` (.NET + a real ilspycmd decompile), `inspect-evm-interface`, `analyze-javascript-application`, `inspect-analysis-view` on its saved Evidence, `import-reference-source`, zip-bundle `inspect-artifact`/`extract-artifact`, application-directory `analyze`, and `inspect-yara-matches` (yara 4.5.0 scanning our own rule) |
| Capture | `inspect-packet-capture` (tshark 4.2.2), signal decoding (sigrok-cli 0.7.2), `inspect-firmware-regions` (binwalk 3.1.0) + `extract-firmware` (unblob 26.6.4), web-network-capture for HAR and for a **live mitmdump 12.3.1 capture**, Chrome CDP target/page/screenshot, Playwright launch→click→DOM, PTY `capture-process` |
| Clients | Frida device inventory, adb client/devices, Apktool launcher, JADX engine JAR, IDA registration templates, JEB endpoint, Hopper state directory |
| MCP | real stdio handshake (`initialize` → `tools/list` → `tools/call`), an engine-free tool call, and on images with an engine a provider-backed `open_binary`/`analyze_function`/`close_binary`; the Streamable HTTP bridge initialising on `127.0.0.1:8811` |

## Per-engine runs

Each engine image was built with `scripts/build-all.sh` and then verified by
`scripts/verify-all-engines.sh`, which runs the full harness per image and prints
the table below. The counts differ between images exactly as the engine profile
implies — that is the point of the split:

| Engine | Image | Passed | Failed | Skipped | Notable skips |
| ------ | ----- | -----: | -----: | ------: | ------------- |
| `all` | `rea-agent` | 123 | 0 | 3 | IDA/JEB (no licence configured), Apple-platform plist routing |
| `ghidra` | `rea-agent-ghidra` | 111 | 0 | 8 | as above **+ the Hopper checks** (not in this image) |
| `hopper` | `rea-agent-hopper` | 104 | 0 | 7 | as above **+ the Ghidra multi-arch checks** (not in this image) |
| `ida` | `rea-agent-ida` | 96 | 0 | 11 | **all native analysis** (no engine bundled — register IDA to enable it), plus the `all` column's skips |

Run ids for the Hopper feed re-pin round: `20261216T093614Z` (all),
`20261216T094824Z` (ghidra), `20261216T100020Z` (hopper), `20261216T100219Z`
(ida) — full per-check logs in `work/verify-reports/<run-id>/logs/`,
summarised in [`docs/verify-engines.txt`](verify-engines.txt). Every image
exited 0.

The skip count dropped from 14 (`all`) to 3 with the 6.5.0 bump because the
previously `main`-only families (sqlite, wasm, go, pcap, signal, frida) are now
released and run for real. `plist` is the only non-engine, non-licence skip
left on a full-featured image.

Machine-checked facts that hold independently of the harness (checked on each
image after the engine split):

* `rea doctor --provider ghidra --json` → `healthy: true` on `all` and `ghidra`
  (`ghidra-native_decompiler`: "elf x86_64, which matches linux/x64";
  `ghidra-java` accepts a 64-bit JDK 25 or newer).
* `rea doctor --provider hopper --json` → `healthy: true` on `all` and `hopper`;
  `hopper-version` healthy (the launcher SHA-256 is the one the vendor's signed
  release feed authenticates - `9a811a25…` for the shipped Hopper 6.7.0 demo, and
  the image retains that signed evidence so the check also holds offline),
  `hopper-demo-runtime` healthy with `strategy=direct`.
* Engine injection works with **no environment at all**: `docker run --rm
  <image> rea doctor --provider <engine>` is healthy, because the `rea` wrapper
  reads `engine.env`. Verified per image, together with `env | grep -c
  GHIDRA_INSTALL_DIR` → `0` (an image never advertises an engine it lacks).
* Healthcheck per image (the script Docker runs as `HEALTHCHECK`):
  `all`, `ghidra`, `hopper` → `healthy: … (engine: <name>)` shallow and deep;
  `ida` → shallow `healthy`, deep reports
  `unhealthy: engine=ida but REA_IDA_MCP_CONFIG is not set`, which is the correct
  answer for an unconfigured, engine-less image.
* `rea mcp` answers MCP `initialize` (server `rea 7.2.0`, protocol
  `2025-06-18`, capabilities completions/prompts/resources/tools) and advertises
  **288 tools** on every image (the catalog does not depend on the engine).
* `ilspycmd 8.2.0.7535` runs (net6.0 app; the image sets
  `DOTNET_ROLL_FORWARD=Major`).
* frida binding: `getLocalDevice()` → "Local System".

## Expected skips (no licence required to pass)

* `ida doctor`, `jeb client` — skipped unless `REA_IDA_MCP_CONFIG` /
  `REA_JEB_MCP_URL` are provided (bring-your-own commercial engines).
* `plist decode` — REA routes plists through its Apple-platform composite
  provider, which is `capability_unavailable` on Linux for this input.
* Every native-analysis check on `rea-agent-ida` — that image ships no engine by
  design; the harness reports it instead of failing.
* Ghidra checks on `rea-agent-hopper`, Hopper checks on `rea-agent-ghidra`.
* any fixture whose toolchain was switched off at build time
  (`--arg INSTALL_CROSS_TOOLCHAINS=0`, `INSTALL_CHROME=0`, …).

## Release awareness: the catalog is read, not assumed

REA's repository `main` and the published npm package can differ. Checks
therefore use `check_rea`, which reads `rea --help` from the *installed* release
and SKIPs (never fails) any family that release does not expose — so the harness
stays valid across a `REA_VERSION` bump without edits.

**REA 6.5.0 closed the gap that earlier releases had.** The families below were
`main`-only through 6.4.0 and are now part of the released CLI/MCP, so the
harness runs them for real rather than skipping:

`inspect-sqlite-database`, `inspect-wasm-artifact`, `compare-wasm-interfaces`,
`inspect-go-binary`, `inspect-rust-binary`, `inspect-electron-fuses`,
`inspect-pcap-client`, `inspect-pcap-capture`, `inspect-packet-capture`,
`inspect-packet-fields`, `inspect-signal-decoders`, `decode-signal-recording`,
`list-frida-devices`, `list-frida-processes`, `instrument-with-frida`.

Their tooling (WABT 1.0.42, Node's built-in SQLite, TShark, sigrok-cli 0.7.2,
frida 17.23.2) was already in the image, so no dependency changed for this —
only `REA_VERSION`.

## REA 7.2.0 (2026-12-17)

`rea-agents` moved 7.1.0 → **7.2.0** (published 2026-12-17 01:59Z; the
`rea-agents-7.2.0` tag and npm `latest` agree). `make check-updates` was 1
actionable (`NEW REA`) before the bump and reads **0 actionable / 0
unverifiable** after; the five `OUTDATED` rows (Node 24.24.0, uv 0.13.17,
pwndbg 2026.10.28, frida 17.32.1, supergateway 4.5.0) are upstream-only newer
releases that wait for the next REA round by policy.

**What moved — the release string and the bundled skill, and no admission.**

* `REA_VERSION` 7.1.0 → **7.2.0** in the `Dockerfile`, `.env.example` (value and
  the four image tags), `docker-compose.yml` (default plus four image
  fallbacks), `compose.http.yml`, the `Makefile`'s `TAG_SUFFIX`,
  `scripts/build.sh` (twice), `scripts/image-name.sh`,
  `scripts/verify-all-engines.sh`, and the gitignored `.env` that `build.sh`
  sources. Docs/examples that name the tag moved with it (README,
  `docs/ARCHITECTURE.md`, `docs/IMAGES.md`, `docs/HERMES-MCP.md`,
  `docs/TROUBLESHOOTING.md`, `scripts/verify.sh`, `docker/verify/verify-all.sh`,
  `scripts/hermes-mcp.yaml`).
* **No admission moved.** Re-derived from `rea-agents-7.2.0`'s own source and the
  vendor feed: Ghidra 12.2 (`SUPPORTED_GHIDRA_VERSION`, Java major **25**),
  Hopper **6.7.0** (signed feed unchanged, launcher `9a811a25…`), binwalk 3.1.x
  (3.1.0), unblob 26.6.x (26.6.4), WABT `>=1.0.42 <1.1.0`, jadx-headless-mcp
  0.8.0 (`JADX_RELEASE` sha256 unchanged), mitmproxy 12.3.1, pwntools 4.15.0,
  apktool floor 2.7.0 (held on 2.12.1), Wakaru 1.13.x (1.14.0, `664fa067…`),
  yara 4.x (7.2.0 adds YARA-X's `yr` command as an alternative; the image keeps
  yara 4.5.0), TShark 4.x/5.x (installed 4.2.2). Every gated row still *shows*
  the admitted value it verifies.
* `engines.node` is unchanged (`^22.23.4 || ^24.22.1 || >=26.12.1`), so Node
  stays 24.22.3.
* **Catalog grew: 285 → 288 MCP tools; the bundled skill moved v63 → v64**
  (288 tools inside it). Read from `rea doctor --json` in the image and from
  `/usr/local/lib/node_modules/rea-agents/skills/reverse-engineer-anything/SKILL.md`
  (`version: "64"`, `tool_count: 288`). The local client skill was resynced by
  a 3-way merge with the **7.1.0 package** as base — `SKILL.md` and
  `references/android-applications.md` changed on both sides, the other six
  changed references plus the new `references/vb6-native-ocx.md` were upstream
  only — so the local additions survive (the IoT-cloud route, the Android
  API-recovery pointer, the licence/keygen section and its reference).

**No harness change was needed.** 7.2.0's breaking changes are output shapes
this harness does not assert on: `--filter-output` decimal-only slice bounds,
Xtensa `.xtensa.info` requirements, retained-summary delivery for `read_bytes` /
`inspect_sqlite_database` / `inspect_il2cpp_metadata` budgets,
`inspect_binary_hardening`'s `max_table_entries`, `inspect_elf_debug_link`'s
`max_candidate_bytes`, `inspect_plist` Evidence subject identity, the nullable
`summary.no_exposure_observed_in_assessed_checks`, React Native `.jsbundle` +
Hermes bytecode in JavaScript analysis, and NuGet removing
`dependency_groups[].dependencies[].development_dependency`. Every count is
identical to the 7.1.0 round.

Counts for the 7.2.0 round: **`all` 123/0/3 · `ghidra` 111/0/8 · `hopper`
104/0/7 · `ida` 96/0/11** (passed/failed/skipped), every image exit 0, run ids
`20261217T094108Z` / `095312Z` / `100504Z` / `100702Z`; full log in
[`docs/verify-engines.txt`](verify-engines.txt). Image sizes were refreshed
with `make sizes` (all 8.91, ghidra 8.79, hopper 8.06, ida 7.94 GiB).

## Hopper feed re-pin: 6.7.0 (2026-12-16, no REA move)

Same trigger as the previous rounds, one Hopper release later: the vendor's
publisher-signed feed moved its Ubuntu/Mint entry from Hopper 6.6.4 to **6.7.0**
on 2026-12-15 17:53:42Z (changelog: "Handles X1 slices of FAT binaries shipped
with macOS 27"), so `make check-updates` reported `BEHIND-REA` on both Hopper
rows (2 actionable, 0 unknown) while `rea-agents` stayed at 7.1.0 - still the
newest npm release *and* the newest GitHub tag. No REA bump, no Node move, no
engine capability change: the images keep `REA_VERSION=7.1.0` and the
`7.1.0-linux-amd64` tag and are rebuilt in place, exactly as the 6.6.1-6.6.4
rounds were.

The four pins were re-derived from the feed and then verified **against the
package, not against the feed's own claim**: `Hopper-6.7.0-Linux-demo.deb` was
downloaded (35,752,826 bytes, sha1 `a0db3c8a…`), its detached PGP signature
checked with the vendor key whose primary fingerprint is
`7C2D73BAFAF5B9A710A69DA1A26DF815099B1BCD` (REA's
`HOPPER_LINUX_PRIMARY_FINGERPRINT`; good signature from the signing subkey
`868AD58E…`), and `opt/hopper/bin/Hopper` hashed out of the unpacked package -
`9a811a25…`, matching the feed's `main_exe_hash`.

| pin | value |
| --- | --- |
| `HOPPER_DEMO_VERSION` | `6.7.0` |
| package | `Hopper-6.7.0-Linux-demo.deb`, 35,752,826 bytes |
| `HOPPER_DEB_SHA1` | `a0db3c8a0703dcaa6234fdc5e9bf2a35d2cdf607` |
| `HOPPER_LAUNCHER_SHA256` | `9a811a25b70a70fbef4d80ef321ac5b05e343fc10a7fd6eb4c3a22e2b3156537` |

The build re-checks all four against the live feed, verifies the download (byte
length + SHA-1) and the installed launcher, and bakes the signed evidence under
`/home/rea/.cache/rea/hopper-releases/9a811a25…/` (`archive`, `release.json`,
`public-key.asc`); `rea doctor --provider hopper --json` reports
`reported_release_version: "6.7.0"`, `launcher_sha256: 9a811a25…`,
`source: signed_package_cache` on both Hopper-carrying images, and the harness's
own admission check (`hopper launcher digest is the demo REA's feed admits`)
passes there too.

Full harness on all four rebuilt images: **`all` 123/0/3 · `ghidra` 111/0/8 ·
`hopper` 104/0/7 · `ida` 96/0/11** (passed/failed/skipped) - 0 failures, exit 0
on every image (run ids `20261216T093614Z` / `20261216T094824Z` /
`20261216T100020Z` / `20261216T100219Z`, full log in
[`docs/verify-engines.txt`](verify-engines.txt)). Counts are identical to the
7.1.0 round on every image, the expected result for a package swap that adds no
capability. `make check-updates` is back to **0 actionable / 0 unknown /
0 unverifiable**.

Nothing else moved. Node 24.22.3 stays on REA 7.1.0's unchanged `engines.node`
range; the OUTDATED rows (Node 24.24.0, uv 0.13.16, pwndbg 2026.10.28, frida
17.32.0, supergateway 4.5.0) are upstream-only newer releases that wait for the
next REA release by policy, and the REA-admitted helpers (unblob, pwntools,
apktool, ilspycmd, wakaru) stay on the builds 7.1.0 admits. The installed
client-side skill is still REA's bundled **v63 / 285 tools**, matching the
image's own copy.

## REA 7.1.0 (2026-12-10)

`rea-agents` moved 7.0.0 → **7.1.0** (published 2026-12-09 23:54Z). npm `latest`
and the GitHub releases agree (`gh api repos/morluto/rea/releases` → the
`rea-agents-7.1.0` tag, no later release), so `make check-updates` reported
`NEW REA` and the pin set was re-derived from the release rather than carried
forward. It ends at **0 actionable / 0 unverifiable**, with five `OUTDATED` rows
that are upstream-only newer releases waiting for the next REA round by policy
(Node 24.24.0, uv 0.13.13, pwndbg 2026.10.28, frida 17.31.1, supergateway 4.4.0).

**What moved — the release string, and nothing else.**

* `REA_VERSION` 7.0.0 → **7.1.0** in the `Dockerfile`, `.env.example` (value and
  the four image tags), `docker-compose.yml` (default plus four image
  fallbacks), `compose.http.yml`, the `Makefile`'s `TAG_SUFFIX`,
  `scripts/build.sh` (twice), `scripts/image-name.sh`,
  `scripts/verify-all-engines.sh`, and the gitignored `.env` that `build.sh`
  sources — so the content and the tag cannot disagree. Docs that name the tag
  moved with it (README, `docs/ARCHITECTURE.md`, `docs/IMAGES.md`,
  `docs/HERMES-MCP.md`, `docs/TROUBLESHOOTING.md`, the example commands in
  `scripts/verify.sh` / `docker/verify/verify-all.sh`,
  `scripts/hermes-mcp.yaml`).
* **No admission moved.** Re-derived from `rea-agents-7.1.0`'s own source and the
  vendor feed: Ghidra 12.2 (`SUPPORTED_GHIDRA_VERSION`, minor floor 2, Java major
  **25**), Hopper **6.6.4** (the signed feed did not move; launcher `481d7674…`,
  35,750,270 bytes), binwalk 3.1.x (3.1.0), unblob 26.6.x (26.6.4), WABT
  `>=1.0.42 <1.1.0`, jadx-headless-mcp 0.8.0 (`JADX_RELEASE`, JAR sha256
  unchanged), mitmproxy 12.3.1, pwntools 4.15.0, apktool floor 2.7.0 (held on
  2.12.1), Wakaru 1.13.x (1.14.0, `664fa067…`), yara 4.x. Every gated row still
  *shows* the admitted value it verifies — none went quiet behind an `ok`.
* `engines.node` is unchanged (`^22.23.4 || ^24.22.1 || >=26.12.1`), so Node
  stays 24.22.3; 24.24.0 is newer upstream and waits for the next REA round.

**The catalog grew: 274 → 285 MCP tools, 217 → 228 CLI commands, 6 prompts; the
bundled skill is still version 63** (285 tools inside it — the counter moved
while the version number did not). Read from `rea doctor --json` in the image
(`identity.catalog.counts`, `identity.expected_skill_version`) and from
`/usr/local/lib/node_modules/rea-agents/skills/reverse-engineer-anything/SKILL.md`
(`version: "63"`, `tool_count: 285`), not from the release notes. The installed
client-side skill was resynced by a 3-way merge with the **7.0.0 package** as
base — `SKILL.md` and `connection-and-recovery.md` changed on both sides,
`desktop-build.md` and `native-and-artifacts.md` upstream only — so this
repository's local additions survive (the IoT-cloud route, the Android
API-recovery pointer, the licence/keygen section and its reference).

**No harness change was needed, and that is a result rather than an assumption.**
7.1.0's breaking changes are output shapes this harness does not assert on:
retained summaries for `inspect_pe_imports` / `inspect_pe_resources` /
`inspect_deb_package` (none is checked), the `{summary, delivery}`
`structuredContent` envelope, the `read_bytes` 1 MiB cap, `retry` →
`retry_class`, `inspect_evtx_archive`'s required `page`,
`inspect_managed_*` requiring `path` on every call (the harness passes the DLL
path each time), the `execute_rizin_command` `asm_bits` set, the Xtensa
literal-pool refusal, and the Windows path-segment refusal. The four runs
confirm it: every count is identical to the 7.0.0 round.

Counts for the 7.1.0 round: **`all` 123/0/3 · `ghidra` 111/0/8 · `hopper`
104/0/7 · `ida` 96/0/11** (passed/failed/skipped), every image exit 0, run ids
`20261210T092442Z` / `093644Z` / `094835Z` / `095033Z`. Image sizes were
refreshed with `make sizes` (all 8.86, ghidra 8.74, hopper 8.01, ida 7.89 GiB).

## REA 7.0.0 (2026-11-30)

`rea-agents` moved 6.10.1 → **7.0.0** (published 2026-11-30 04:45Z). npm `latest`
and the GitHub releases agree (`gh api repos/morluto/rea/releases` → the
`rea-agents-7.0.0` tag, no later release), so `make check-updates` reported
`NEW REA` and the pin set was re-derived from the release rather than assumed. It
ends at **0 actionable / 0 unverifiable**, with four `OUTDATED` rows that are
upstream-only newer releases waiting for the next REA round by policy.

**What moved — two admissions, and one capability the image shipped but never
exercised.**

* **jadx-headless-mcp 0.7.1 → 0.8.0.** 7.0.0's release notes name it ("use
  jadx-headless-mcp 0.8.0 for the Android bridge"), but the *gate* moved: the
  `CapabilityInventory` remediation sentence no longer names a version at all, and
  the admitted release is now a typed constant — `JADX_RELEASE` in
  `src/android/JadxRelease.ts`, which also publishes the `sha256` of the JAR REA
  audited. The build verifies that digest (`JADX_MCP_SHA256`) instead of trusting
  the release asset, and `rea doctor --provider jadx` reports the JAR healthy.
* **mitmproxy 12.2.3 → 12.3.1.** `MITMPROXY_CAPTURE_PROVIDER_IDENTITY` in
  `src/browser/history/CaptureProviderIdentities.ts` is the native-capture decoder
  REA is verified against. The checker only compared mitmproxy with PyPI before,
  so the row read `OUTDATED` with no REA column; it now reads that constant.
* **YARA 4.x is a real admission.** 7.0.0 advertises `inspect_yara_matches`, which
  runs a caller-supplied rule file through the host's `yara` command
  (`REA_YARA_COMMAND` or PATH). The image has installed `yara` from apt since the
  first release, but no check ever exercised it, so "shipped" was the only claim
  that existed. The harness now scans the ELF fixture with a rule of its own and
  asserts the reported match, and `verify-tools` asserts the banner.

Unchanged, re-derived from the release rather than assumed: `engines.node`
(`^22.23.4 || ^24.22.1 || >=26.12.1`, so Node stays 24.22.3 — Node 26.13.1 is the
newest LTS line and is admitted, but 24 is the line REA's own verification is on),
Ghidra 12.2 with Java 25 (`SUPPORTED_GHIDRA_VERSION` = 12.2,
`ADMITTED_GHIDRA_MINOR_FLOOR` = 2, `SUPPORTED_GHIDRA_JAVA_MAJOR` = 25), Hopper
6.6.3 (the vendor's signed feed did not move; launcher `4d789f44…`), binwalk
3.1.0, unblob 26.6.4, WABT 1.0.42 (admitted range `>=1.0.42 <1.1.0`), pwntools
4.15.0, apktool 2.12.1 and Wakaru 1.14.0 (`664fa067…`).

**The catalog grew: 263 → 274 MCP tools, 217 CLI commands, 6 prompts; the bundled
skill is still version 63** (274 tools inside it). Read from
`rea doctor --json` in the image (`identity.catalog.counts`,
`identity.expected_skill_version`) and from
`/usr/local/lib/node_modules/rea-agents/skills/reverse-engineer-anything/SKILL.md`
(`version: "63"`, `tool_count: 274`), not from the release notes. The installed
client-side skill was resynced to the image's copy: SKILL.md and the four changed
references 3-way merged with the 6.10.1 package as base, so this repository's
local additions survive (the IoT-cloud route, the Android API-recovery pointer,
the licence/keygen section and its reference).

**7.0.0 answers with a retained summary unless `detail` asks otherwise, and three
harness checks had to follow.** This is the release's headline breaking change:
"on tools with a `detail` selector, omitting it can return a summary above the
default 32 KiB delivery budget", and a managed/Android summary is counts by kind
rather than a declaration list.

* `inspect-managed-members` now returns that summary by default, so the member
  check asks for `--detail complete` and keeps asserting that `License.Describe`
  is in the inventory instead of loosening to an exit status.
* `inspect-analysis-view` now requires the Evidence *document* in
  `source.evidence`; the round-trip wrapped the whole `{summary, evidence_bundle,
  delivery}` result envelope, which 7.0.0 rejects
  (`source.evidence.evidence_id: missing_argument`). The analysis is now requested
  with `--detail complete`, so the saved document is the Evidence the view
  consumes.
* `rea function` returns a retained summary too (id inside `.summary`), while
  `rea analyze` still answers with the document at top level. The check accepts
  either shape — `(.evidence_id // .summary.evidence_id) != null` — because the
  assertion is that the operation produced Evidence, not where the id printed.

One option name is the odd one out: `inspect-yara-matches` spells its rule-file
option `--rule_paths` (snake_case) while the rest of the CLI moved to kebab-case;
`rea inspect-yara-matches --help` inside the image is the authority.

Everything else the release calls breaking is output shape this harness never
asserts on: `details.format_failure` → `details.failure_kind` with a top-level
`retry`, Android package/class summaries, `search_android_classes` defaulting to
256 matches, the per-call reader allowances (`max_structure_bytes`,
`max_table_rows`, …), camelCase CLI options now failing validation, and the
GPU/SQLite/PCAP producer limits.

Counts for the 7.0.0 round: **`all` 123/0/3 · `ghidra` 111/0/8 · `hopper`
104/0/7 · `ida` 96/0/11** (passed/failed/skipped), every image exit 0. That is
two checks more per image than 6.10.1 (the YARA tool and functional checks) and
one renamed label (the JADX check no longer claims "java 21").

## Hopper feed re-pin: 6.6.4 (2026-12-01, no REA move)

Same trigger as the previous three rounds, one Hopper release later: the vendor's
publisher-signed feed moved its Ubuntu/Mint entry from Hopper 6.6.3 to **6.6.4**
on 2026-11-30 14:55:52Z (changelog: "Fixes a crash when loading AppKit from the
DYLD cache of macOS 27b2"), so `make check-updates` reported `BEHIND-REA` on both
Hopper rows (2 actionable, 0 unknown) while `rea-agents` stayed at 7.0.0 - still
the newest npm release *and* the newest GitHub tag (published 2026-11-30). No REA
bump, no Node move, no engine capability change: the images keep
`REA_VERSION=7.0.0` and the `7.0.0-linux-amd64` tag and are rebuilt in place,
exactly as the 6.6.1, 6.6.2 and 6.6.3 rounds were.

The four pins were re-derived from the feed and then verified **against the
package, not against the feed's own claim**: `Hopper-6.6.4-Linux-demo.deb` was
downloaded (35,750,270 bytes, sha1 `fb923c1b…`), its detached PGP signature
checked with the vendor key whose primary fingerprint is
`7C2D73BAFAF5B9A710A69DA1A26DF815099B1BCD` (REA's
`HOPPER_LINUX_PRIMARY_FINGERPRINT`; good signature from the signing subkey
`868AD58E…`), and `opt/hopper/bin/Hopper` hashed out of the unpacked package -
`481d7674…`, matching the feed's `main_exe_hash`.

| pin | value |
| --- | --- |
| `HOPPER_DEMO_VERSION` | `6.6.4` |
| package | `Hopper-6.6.4-Linux-demo.deb`, 35,750,270 bytes |
| `HOPPER_DEB_SHA1` | `fb923c1b7f2bfd905e2a5d60832b0b237f15b06f` |
| `HOPPER_LAUNCHER_SHA256` | `481d7674d716d415aebb98fe7ed8c370864dcd1129176df6813734224a2abc45` |

The build re-checks all four against the live feed, verifies the download (byte
length + SHA-1) and the installed launcher, and bakes the signed evidence under
`/home/rea/.cache/rea/hopper-releases/481d7674…/` (`archive`, `release.json`,
`public-key.asc`); `rea doctor --provider hopper --json` reports
`reported_release_version: "6.6.4"`, `launcher_sha256: 481d7674…`,
`source: signed_package_cache` on both Hopper-carrying images, and the harness's
own admission check (`hopper launcher digest is the demo REA's feed admits`)
passes there too.

Full harness on all four rebuilt images, run twice with identical counts:
**`all` 123/0/3 · `ghidra` 111/0/8 · `hopper` 104/0/7 · `ida` 96/0/11** - 0
failures, exit 0 on every image (first sweep `20261201T095342Z` /
`20261201T093250Z` / `20261201T091311Z` / `20261201T095148Z`; recorded sweep
`20261201T100552Z` / `20261201T101754Z` / `20261201T102947Z` /
`20261201T103144Z`, full log in [`docs/verify-engines.txt`](verify-engines.txt)).
Counts are identical to the 7.0.0 round on every image, the expected result for a
package swap that adds no capability. `make check-updates` is back to
**0 actionable / 0 unknown / 0 unverifiable**.

Nothing else moved. Node 24.22.3 stays on REA 7.0.0's unchanged `engines.node`
range; uv 0.13.10, pwndbg 2026.10.28, frida 17.30.0 and supergateway 4.3.1 are
`OUTDATED` upstream-only moves that wait for the next REA release by policy, and
the REA-admitted helpers (unblob, pwntools, apktool, ilspycmd, wakaru) stay on the
builds 7.0.0 admits. The installed client-side skill is still REA's bundled
**v63 / 274 tools**, matching the image's own copy.

## REA 6.10.1 (2026-11-20)

`rea-agents` moved 6.9.0 → **6.10.1** (6.10.0 at 04:58Z and 6.10.1 at 05:30Z, both
2026-11-20; 6.10.1 is a single fix — one constant for Kuna's serial job count).
npm `latest` and the GitHub releases agree, so `make check-updates` reported
`NEW REA` and the pin set was re-derived from the release rather than assumed. It
ends at **0 actionable / 0 unverifiable**, with five `OUTDATED` rows that are
upstream-only newer releases waiting for the next REA round by policy.

**What moved — two admissions, both hard gates.**

* **Ghidra 12.1.4 → 12.2** (`GHIDRA_VERSION` + `GHIDRA_ZIP`
  `ghidra_12.2_PUBLIC_20261016.zip`). 6.10's `SUPPORTED_GHIDRA_VERSION` is `12.2`
  and `ADMITTED_GHIDRA_MINOR_FLOOR` refuses anything below it, so the old pin
  would have been **`unsupported`** rather than the 6.9-era `compatible`. This is
  the case `docs/UPDATES.md` §B warned about: the row only moves when REA's
  verified build moves, and here it did.
* **JDK 21 → 25.** `SUPPORTED_GHIDRA_JAVA_MAJOR` is now `25`, and Ghidra 12.2
  declares bounds for it. `openjdk-25-jdk-headless` is in noble
  (25.0.5.1+2-1~24.04.1), so it is still an apt install. Every literal `JAVA_HOME`
  mirror moved in the same commit: the Dockerfile `ENV`, the Dockerfile's
  `engine.env` writer, `docker-compose.yml`, `compose.http.yml`, `.env.example`
  and the gitignored `.env`.

Nothing else pinned required a move: `NODE_VERSION` stays 24.22.3 (`engines.node`
is unchanged), Hopper is still the vendor feed's 6.6.2 demo (`226800f1…`, the feed
did not move), and unblob 26.6.4, binwalk 3.1.0, WABT 1.0.42, pwntools 4.15.0,
jadx-headless-mcp 0.7.1, apktool 2.12.1 and Wakaru 1.14.0 (`664fa067…`) are all
still what the release admits. Node 24.x remains deliberately behind the newest
LTS line (26.13.1) because REA's own range and verification are on 24.

**The catalog grew: 255 → 263 MCP tools, bundled skill v62 → v63.** Read from
`rea doctor --json` in the image (`identity.expected_skill_version`) and from
`/usr/local/lib/node_modules/rea-agents/skills/reverse-engineer-anything/SKILL.md`
(`version: "63"`, `tool_count: 263`), not from the release notes. The installed
client-side skill was resynced to the image's copy: SKILL.md replaced with the
6.10.1 text and the six shared references 3-way merged (upstream 6.9.0 package as
base), so this repository's local additions survive — the licence/keygen section
and its reference, the Android API-recovery pointer, and the longer agent list.

**6.10 is a large breaking release, and none of it needed an image change beyond
the two admissions above.** The ones that could have bitten:

* **`evidence_format: 2`** and explicit `subject.identity` replacing
  `subject.digest` / `subject.format` / `subject.architecture`. The harness
  asserts outcomes (`evidence_id != null`, decompiled text, string match), never
  the removed fields, so it is unaffected — but every saved Evidence, snapshot,
  bundle and capture from the 6.9 era must be recreated before `compare_*` uses
  it. That is a user-side consequence, documented in the release notes.
* **`rea mcp` / `rea --mcp` only**; `rea <command> --mcp` is gone. The image, both
  compose files, the Makefile target and the harness already invoke `rea mcp`.
* **MCP rejects `full` schema profiles**, and an unset
  `REA_MCP_OUTPUT_SCHEMA_PROFILE` now means `off`. The image sets
  `REA_MCP_INPUT_SCHEMA_PROFILE=compact` (never `full`) and leaves the output
  profile unset, which the harness's real `initialize` → `tools/list` handshake
  proves still yields 263 tools.
* **IDA attached registrations must say `"protocol": "native"`**, and the removed
  `ida-pro-mcp` 1.4 `"legacy"` protocol is refused. The image's template
  (`ida/README.md`) and `scripts/setup-ida-mcp.sh` already emit `native`.
* **Ghidra/Hopper `analysis_profile.parameters.producer`** replaces the
  hand-bumped markers. No harness assertion reads those fields.
* **`inspect-managed-members --detail summary`**: `--evidence-bundle` →
  `--evidence_output`. Neither the harness nor the docs used the old flag.
* **Kuna 1.1000** (was 1.0.x): Kuna remains a caller-supplied provider and an
  accepted gap, so only the remediation string the doctor prints changed.

**Result — full sweep, all four images, 0 failures:**

| Engine | Passed | Failed | Skipped | Run |
| ------ | -----: | -----: | ------: | --- |
| `all` | 121 | 0 | 3 | `20261120T091917Z` |
| `ghidra` | 109 | 0 | 8 | `20261120T093113Z` |
| `hopper` | 102 | 0 | 7 | `20261120T094300Z` |
| `ida` | 94 | 0 | 11 | `20261120T094455Z` |

Identical to the 6.9.0 and 6.8.0 rounds on every image — the expected shape for a
release that adds capability inside REA (UEFI firmware volumes and AMI NVRAM,
Android boot images and OTA payloads, ELF dependency/DWARF/debug-link readers,
Maven/Gradle/NuGet metadata, CycloneDX SBOM export) while moving the engine rather
than asking the image for a new helper tool. In-image spot checks before the
sweep: Ghidra 12.2 with `ghidra-java` reporting `accepted a 64-bit full JDK 25 or
newer`, skill v63/263, and only the four documented BYO failures in
`rea doctor` (hopper, IDA registration, Kuna, skill identity). Raw logs:
[`docs/verify-engines.txt`](verify-engines.txt).

Also fixed while sweeping the pins: `scripts/check-updates.py`'s JDK row carried a
literal `openjdk-21` plus a `"21" not in pinned` substring test, and
`scripts/build.sh` / `image-name.sh` / `verify-all-engines.sh` each defaulted
`REA_TAG` to `6.9.0-linux-amd64`. Both classes are the same trap — a mirror that
silently verifies or tags the wrong version — so the JDK row now derives its major
from the `openjdk-<N>-jdk-headless` package the Dockerfile installs, and the three
`REA_TAG` defaults moved with the release.

## REA 6.9.0 (2026-11-13)

`rea-agents` moved 6.8.0 → **6.9.0** (2026-11-12; npm and the GitHub release
agree), so `make check-updates` reported `NEW REA` and the whole pin set was
re-derived from that release instead of being assumed. It ends at **0
actionable / 0 unverifiable**, with the six remaining `OUTDATED` rows being
upstream-only newer releases that wait for the next REA round by policy.

**What moved.** `NODE_VERSION` 24.22.1 → **24.22.3**. 6.9.0 keeps 6.8.0's
`engines.node` (`^22.23.4 || ^24.22.1 || >=26.12.1`), so this is the current patch
on an already-admitted line rather than a new floor — 24.22.1 would still start.
Nothing else pinned required a move: Ghidra is still the verified **12.1.4** /
Java 21, Hopper is still the vendor feed's **6.6.2** demo (`226800f1…`), and
unblob 26.6.4, binwalk 3.1.0, WABT 1.0.42, pwntools 4.15.0, jadx-headless-mcp
0.7.1 and Wakaru 1.14.0 (`664fa067…`) are all still what the release admits.

**The catalog grew: 229 → 255 MCP tools, bundled skill v49 → v62.** Read from the
shipped `dist/mcp-catalog.json` and from the image's own
`/usr/local/lib/node_modules/rea-agents/skills/reverse-engineer-anything/SKILL.md`
(`version: "62"`, `tool_count: 255`), not from the release notes. v62 also adds a
`desktop-build` reference. The installed client-side skill was resynced to the
image's copy with this repository's licence/keygen extension re-applied on top.

**Two 6.9.0 changes broke this image, and both were the release's own doing.**

* **Chromium keeps its sandbox.** 6.9.0 launches REA's browser *with* the
  sandbox unless `REA_BROWSER_NO_SANDBOX` is the **literal string `true`**
  (`ChromiumSandbox.js`: `environment[...] !== "true"`). The image shipped `1`,
  which is not that string, so a container launch died with
  `Failed to move to new namespace … Operation not permitted` / `Zygote process
  exited prematurely` and the Playwright scenario failed (120/1/3 on the first
  sweep). Fixed in the `Dockerfile` **and** both compose files (they set the
  variable too, so an image-only fix would have been overridden), then re-proved
  with the capture phase alone (14 passed / 0 failed) before the full sweep.
* **The Wakaru admission moved.** 6.9.0's remediation string points at
  `docs/guides/javascript/javascript-recovery.md`; the checker read
  `docs/javascript-recovery.md`, got a 404 and reported the digest row as
  `unknown` — the honest failure, not a silent `ok`. It now reads a **candidate
  list** of paths (so a pin on either side of a move resolves) and re-verifies
  `664fa067…` as the digest REA documents for Wakaru 1.14.0.

Also noted but not a break: `SUPPORTED_GHIDRA_VERSION` still 12.1.4, but
`ghidraReleaseCompatibility` now admits a same-major release with a **higher
minor** as *compatible* (reported on the provider identity with an
unverified-build limitation) instead of refusing it. We keep pinning the verified
build; the Ghidra row therefore stays `OUTDATED` against upstream 12.2 without
being actionable, and `docs/UPDATES.md` §B records the new semantics. Likewise
newly advertised but absent on purpose: `Kuna` (caller-supplied provider) and the
BYO engines remain the accepted gaps.

**Result — full sweep, all four images, 0 failures:**

| Engine | Passed | Failed | Skipped | Run |
| ------ | -----: | -----: | ------: | --- |
| `all` | 121 | 0 | 3 | `20261113T095627Z` |
| `ghidra` | 109 | 0 | 8 | `20261113T100847Z` |
| `hopper` | 102 | 0 | 7 | `20261113T102052Z` |
| `ida` | 94 | 0 | 11 | `20261113T102258Z` |

Identical to the 6.8.0 round on every image, which is the expected shape for a
release that adds capability inside REA (desktop build computers, UnityFS/Godot/
Zstandard/instrument-firmware/NTFS-journal/V8-code-cache readers, OpenAPI and
GraphQL inventory, Playwright trace import) rather than adding a helper tool the
image must supply. Raw logs: [`docs/verify-engines.txt`](verify-engines.txt).

## Hopper feed re-pin: 6.6.3 (2026-11-21, no REA move)

Same trigger as the previous two rounds, one Hopper release later: the vendor's
publisher-signed feed moved its Ubuntu/Mint entry from Hopper 6.6.2 to **6.6.3**
on 2026-11-20 17:41 UTC (changelog: "Fixes issues with package signature"), so
`make check-updates` reported `BEHIND-REA` on both Hopper rows (2 actionable, 0
unknown) while `rea-agents` stayed at 6.10.1 — still the newest npm release *and*
the newest GitHub tag (both published 2026-11-20). No REA bump, no Node move, no
engine capability change: the images keep `REA_VERSION=6.10.1` and the
`6.10.1-linux-amd64` tag and are rebuilt in place, exactly as the 6.6.1 and 6.6.2
rounds were.

The four pins were re-derived from the feed and then verified **against the
package, not against the feed's own claim**: `Hopper-6.6.3-Linux-demo.deb` was
downloaded (35,749,278 bytes, sha1 `4a37e279…`), its detached PGP signature
checked with the vendor key whose primary fingerprint is
`7C2D73BAFAF5B9A710A69DA1A26DF815099B1BCD` (REA's
`HOPPER_LINUX_PRIMARY_FINGERPRINT`; good signature from the signing subkey
`868AD58E…`), and `opt/hopper/bin/Hopper` hashed out of the unpacked package —
`4d789f44…`, matching the feed's `main_exe_hash`.

| pin | value |
| --- | --- |
| `HOPPER_DEMO_VERSION` | `6.6.3` |
| package | `Hopper-6.6.3-Linux-demo.deb`, 35,749,278 bytes |
| `HOPPER_DEB_SHA1` | `4a37e279e2c80ac289c5c4ee8a584ab19edcb8fc` |
| `HOPPER_LAUNCHER_SHA256` | `4d789f449865d27bd823f0e40d41f0dc999187c7ac87360526773032f6976475` |

The build re-checks all four against the live feed, verifies the download (byte
length + SHA-1) and the installed launcher, and bakes the signed evidence under
`/home/rea/.cache/rea/hopper-releases/4d789f44…/` (`archive`, `release.json`,
`public-key.asc`); `rea doctor --provider hopper --json` reports
`reported_release_version: "6.6.3"`, `launcher_sha256: 4d789f44…`,
`source: signed_package_cache` on both Hopper-carrying images.

Full harness on all four rebuilt images: **all 121/0/3 · ghidra 109/0/8 ·
hopper 102/0/7 · ida 94/0/11** — 0 failures, exit 0 on every image (runs
`20261121T092222Z` / `20261121T093420Z` / `20261121T094606Z` /
`20261121T094801Z`; full log in [`docs/verify-engines.txt`](verify-engines.txt)).
Counts are identical to the 6.10.1 round on every image, the expected result for
a package swap that adds no capability. `make check-updates` is back to
**0 actionable / 0 unknown / 0 unverifiable**.

Nothing else moved. Node 24.22.3 stays on REA 6.10.1's unchanged `engines.node`
range; mitmproxy 12.3.1, uv 0.13.9, pwndbg 2026.10.28, frida 17.27.4,
supergateway 4.2.2 and pwntools 4.15.1 are `OUTDATED`/`info` upstream-only moves
that wait for the next REA release by policy. The installed client-side skill is
still REA's bundled **v63 / 263 tools**, matching the image's own copy.

## Hopper feed re-pin: 6.6.2 (2026-11-07, no REA move)

Same trigger as the previous round, one Hopper release later: the vendor's
signed feed moved its Ubuntu/Mint entry from Hopper 6.6.1 to **6.6.2** on
2026-11-06, so `make check-updates` reported `BEHIND-REA` on both Hopper rows
(2 actionable, 0 unknown) while `rea-agents` stayed at 6.8.0 - still the newest
npm release and the newest GitHub tag. No REA bump, no Node move, no engine
capability change: the images keep `REA_VERSION=6.8.0` and the
`6.8.0-linux-amd64` tag and are rebuilt in place, exactly as the 6.6.1 round
did.

The four pins were re-derived from the feed and then verified **against the
package, not against the feed's own claim**: `Hopper-6.6.2-Linux-demo.deb` was
downloaded (35,749,280 bytes, sha1 `9b467881…`), its detached PGP signature
checked with the vendor key whose primary fingerprint is
`7C2D73BAFAF5B9A710A69DA1A26DF815099B1BCD` (REA's
`HOPPER_LINUX_PRIMARY_FINGERPRINT`), and `opt/hopper/bin/Hopper` hashed out of
the unpacked package - `226800f1…`, matching the feed's `main_exe_hash`.

| pin | value |
| --- | --- |
| `HOPPER_DEMO_VERSION` | `6.6.2` |
| package | `Hopper-6.6.2-Linux-demo.deb`, 35,749,280 bytes |
| `HOPPER_DEB_SHA1` | `9b46788160ba0b37f9050e0aa23a1372b3ecff53` |
| `HOPPER_LAUNCHER_SHA256` | `226800f154d766664bad5c45912f3a606ffa894316f97464f3c37f01fab5fb82` |

The build re-checks all four against the live feed, verifies the download (bytes
+ SHA-1) and the installed launcher, and bakes the signed evidence under
`/home/rea/.cache/rea/hopper-releases/226800f1…/` (`archive`, `release.json`,
`public-key.asc`); `rea doctor --provider hopper --json` reports
`reported_release_version: "6.6.2"`, `launcher_sha256: 226800f1…`,
`source: signed_package_cache` on both Hopper-carrying images.

Full harness on all four rebuilt images: **all 121/0/3 · ghidra 109/0/8 ·
hopper 102/0/7 · ida 94/0/11** - 0 failures, exit 0 on every image (runs
`20261107T091717Z` / `20261107T092924Z` / `20261107T094115Z` /
`20261107T094312Z`; full log in [`docs/verify-engines.txt`](verify-engines.txt)).
Counts are identical to the 6.6.1 round on every image, the expected result for
a package swap that adds no capability. `make check-updates` is back to
**0 actionable / 0 unknown / 0 unverifiable**.

Node stays at 24.22.1: 24.22.2 is newer upstream, but by policy a merely-newer
release waits for the next REA release, and 24.22.1 already satisfies 6.8.0's
`engines.node`. frida 17.26.1, uv 0.13.7, supergateway 4.2.1, mitmproxy 12.3.1,
pwndbg 2026.10.28, Ghidra 12.2 and Node 24.22.2 are `OUTDATED` for the same
reason.

## Hopper feed re-pin: 6.6.1 (2026-10-31, no REA move)

This round was triggered by the **vendor's signed feed**, not by a REA release:
on 2026-10-29 the feed's Ubuntu/Mint entry moved from Hopper 6.6.0 to 6.6.1, so
`make check-updates` reported `BEHIND-REA` on both Hopper rows — the image was
already wrong, and the build layer itself would have refused with
`Hopper feed moved: Hopper-6.6.1-Linux-demo.deb is no longer
Hopper-6.6.0-Linux-demo.deb`. `rea-agents` 6.8.0 is still the newest release on
npm *and* on GitHub, so `REA_VERSION`, the bundled skill (v49 / 229 tools) and
the Node pin did not move with it.

The four values were re-derived from the feed and then checked independently of
it: the package was downloaded and unpacked, and `opt/hopper/bin/Hopper` hashed
**out of the package** (`74b51599…`) rather than trusting the feed's
`main_exe_hash` to agree with itself.

| pin | value |
| --- | --- |
| `HOPPER_DEMO_VERSION` | `6.6.1` |
| package | `Hopper-6.6.1-Linux-demo.deb`, 35,749,234 bytes |
| `HOPPER_DEB_SHA1` | `a2c28339b768609dc7766869f51d25a38b49fd2a` |
| `HOPPER_LAUNCHER_SHA256` | `74b51599fa2b72cf927aa9d089c7046ee0942fb1c29eb0750ac166b3dff97999` |

The build re-checks all four against the live feed, verifies the download (bytes
+ SHA-1) and the installed launcher, and bakes the signed evidence under
`/home/rea/.cache/rea/hopper-releases/74b51599…/`; `rea doctor --provider hopper
--json` then reports `hopper-version` healthy with
`reported_release_version: "6.6.1"`, `launcher_sha256: 74b51599…`,
`source: signed_package_cache` — admission from the retained evidence, not from a
network call at run time.

`make check-updates` is back to **0 actionable / 0 unknown**. Node stays at
24.22.1: 24.22.2 is newer upstream, but by policy a merely-newer release waits
for the next REA release, and 24.22.1 already satisfies 6.8.0's `engines.node`.
frida 17.25.0, uv 0.13.6, supergateway 4.2.1, mitmproxy 12.3.1, pwndbg
2026.10.28, Ghidra 12.2 and Node 24.22.2 are all `OUTDATED` for the same reason.

## Target admission on REA 6.8.0

* **The Node.js range moved, and it is a gate rather than advice.** 6.8.0
  declares `engines.node: ^22.23.4 || ^24.22.1 || >=26.12.1` (read from the
  published `package.json` *and* `src/domain/runtimeVersion.ts`, which the
  checker re-derives). The previous pin, 24.22.0, satisfied 6.7.0 and is
  **refused** by 6.8.0, so `NODE_VERSION` moves to **24.22.1** in the same
  commit — a REA bump that leaves the runtime behind installs a package that
  will not start.
* **No engine admission moved.** `src/ghidra/GhidraReleasePolicy.ts` is
  byte-identical between 6.7.0 and 6.8.0 (`SUPPORTED_GHIDRA_VERSION` 12.1.4,
  Java major 21), and Hopper is still whatever the vendor's signed feed
  currently offers (6.6.0, launcher `b2271008…` at the time of this bump; the
  feed has since advanced twice - see *Hopper feed re-pin: 6.6.2* above). The engine
  pins therefore did not move with this release, and the harness re-proved both
  providers on the rebuilt images.
* **The binwalk/unblob requirement left the prose.** In 6.8.0 the literal
  `Binwalk 3.1.x (verified with 3.1.0)` remediation string is gone from
  `CapabilityInventory.ts`; the values now live as structured data in
  `src/contracts/firmware/firmwareToolRequirements.ts`
  (`version: [3, 1, 0]`, `[26, 6, 4]`) and the prose is generated from them. A
  checker that only scraped the prose would have printed `ok` with an empty
  admission for both rows, so `scrape_rea` reads `defineToolRequirement({…})`
  blocks first and falls back to the prose — after the bump both rows show
  `REA 3.1 (verified with 3.1.0)` / `REA 26.6 (verified with 26.6.4)` again.
* **The bundled skill moved to v49 / 229 tools** (was v42 / 207). Verified from
  the shipped catalog (`dist/mcp-catalog.json` → 229 tools), not from the
  release notes; a client that keeps the old skill describes seven fewer
  operational families than the server advertises.
* **`extract-artifact` narrowed to one positional.** 6.8.0 picks the
  destination itself (`output_root` in the result) and refuses a second
  positional outright — the harness check failed with
  `Unexpected positional arguments`. Rather than loosen it, the check now
  asserts the extraction itself: `containment_verified`, `coverage.status ==
  complete`, `cleanup.verified`, every reported artifact `created` with
  `bytes_written > 0`, and then that those files exist under the reported
  `output_root`. That is a stronger claim than the old "exit 0" check made.

## Target admission on REA 6.7.0

* **Hopper is admitted through a signed feed, not a fixed allowlist.** REA 6.6.0
  replaced `SUPPORTED_RELEASES`/`SUPPORTED_HOPPER_SHA256` with the vendor's
  publisher-signed release feed, whose only Linux entry is the *current* demo
  (Hopper 6.6.0, launcher `b2271008…`). A build REA admitted under 6.5.0 is
  refused now, so the image ships the feed's release; the harness asserts the
  launcher digest against the build-time marker
  (`/usr/local/share/rea/hopper-launcher.sha256`) and the operation-level checks
  confirm REA reports `hopper launcher-sha256:b2271008…` in the analysis profile.
  The image also retains the signed evidence, so the same checks hold without
  network access; a *licensed* Hopper goes in through `vendor/` and is admitted by
  its own publisher evidence, which is why that assertion SKIPs rather than fails
  for it.
* **The Ghidra policy file was renamed.** `SUPPORTED_GHIDRA_VERSION` moved from
  `src/ghidra/GhidraInstallationPolicy.ts` to `src/ghidra/GhidraReleasePolicy.ts`
  in the 6.6.x line. The admitted build is still 12.1.4 and the accepted release
  line is 12.1.x; the update checker had to be repointed, or the Ghidra row would
  have gone quiet instead of failing.
* **Kuna is a new caller-supplied provider** (REA 6.6.0+). Like IDA and JEB it is
  never installed by the image, so it reports `provider_missing` by design and is
  recorded as an accepted gap in `docs/UPDATES.md` rather than as a `MISSING` row.

## Target admission on REA 6.5.0

* **RISC-V64 and PowerPC ELF are now admitted.** Through 6.4.0 the harness
  recorded these fixtures as refused with `target_unavailable: unsupported ELF
  architecture`; 6.5.0 adds bounded Ghidra RISC-V and PowerPC profiles, so the
  fixture string is now found on every architecture the harness builds for —
  x86-64, AArch64, ARMv7, MIPS32 BE/LE, RISC-V64, PowerPC, Windows PE32+.
  The harness still reports any future `unsupported ELF architecture` refusal as
  SKIP-with-reason rather than failure, so the check stays honest either way.
* **Browser views must be HTTP(S) origin pages** — `file://` is refused
  (`target_not_allowed`), so the fixture page is served on
  `http://127.0.0.1:8099` for the CDP and Playwright checks.
* **Playwright scenarios require `browser.executable_path`** plus an HTTP(S)
  URL; the fixture points at the bundled Playwright Chromium.

## Recorded runs

| Run | Result |
| --- | ------ |
| **Local per-engine sweep, REA 7.2.0 (2026-12-17)** | all **123/0/3** · ghidra **111/0/8** · hopper **104/0/7** · ida **96/0/11** — 0 failures on all four, exit 0 on every image; runs `20261217T094108Z` / `20261217T095312Z` / `20261217T100504Z` / `20261217T100702Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). `rea-agents` moved **7.1.0 → 7.2.0** (published 2026-12-17 01:59Z; npm `latest` and the tag agree). `make check-updates` is 0 actionable / 0 unverifiable after the bump; no admission moved (Ghidra 12.2 / Java 25, Hopper 6.7.0, binwalk 3.1.0, unblob 26.6.4, WABT 1.0.42, jadx 0.8.0, mitmproxy 12.3.1, pwntools 4.15.0, apktool 2.12.1, Wakaru 1.14.0, yara 4.x; `engines.node` unchanged, Node stays 24.22.3). Catalog **285 → 288** MCP tools (bundled skill **v63 → v64**, 288 tools); the local client skill was resynced by 3-way merge with the 7.1.0 package as base. Counts are identical to the 7.1.0 round — 7.2.0's breaking changes are output shapes the harness does not assert on. |
| `20261013T165832Z` (quick) | 47 passed / 8 failed / 6 skipped — produced the diagnosis below |
| `20261013T170107Z` (first full) | 82 passed / 3 failed / 14 skipped; every failure was a harness/fixture defect since fixed: missing `check_rea` command argument, `grep -c` exit status, `binary_overview` string assertions, `file://` browser targets, missing Playwright `executable_path`, and the MCP probe choosing a tool that errors on a directory |
| `20261013T182120Z` (final full, single image) | **88 passed / 0 failed / 14 skipped, exit 0** before the engine split; checked in at [`docs/verify-summary.txt`](verify-summary.txt) |
| per-engine full sweep (first, pre-healthcheck-fix images) | all 94/0/14 · ghidra 83/0/18 · hopper 77/0/16 · ida 70/0/19 — **0 failures on all four**; it also caught the leftovers that are now fixed (healthcheck demanding Hopper on every image, `engine.env` shadowed by the `./config` mount, `set -u` aborts on single-engine images) |
| per-engine full sweep (final images) | see `docs/verify-engines.txt` |
| **Local per-engine sweep, Hopper feed re-pin (2026-12-16)** | all **123/0/3** · ghidra **111/0/8** · hopper **104/0/7** · ida **96/0/11** — 0 failures on all four, exit 0 on every image; runs `20261216T093614Z` / `20261216T094824Z` / `20261216T100020Z` / `20261216T100219Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). `rea-agents` 7.1.0 moved nothing (still newest on npm and GitHub); the trigger was the vendor's signed Hopper feed advancing **6.6.4 → 6.7.0** on 2026-12-15, so the previous pin was refused at run time and by the build layer. The new pin was verified against the **package** rather than the feed's claim: the `.deb`'s detached PGP signature verifies under the vendor key `7C2D73BA…099B1BCD` (REA's primary fingerprint), and `opt/hopper/bin/Hopper` hashed out of the unpacked package equals the feed's `main_exe_hash` (`9a811a25…`). Counts are **identical to the 7.1.0 round on every image**; `doctor` reports `6.7.0` with `source: signed_package_cache`. |
| **Local per-engine sweep, Hopper feed re-pin (2026-11-21)** | all **121/0/3** · ghidra **109/0/8** · hopper **102/0/7** · ida **94/0/11** — 0 failures on all four, exit 0 on every image; runs `20261121T092222Z` / `20261121T093420Z` / `20261121T094606Z` / `20261121T094801Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). `rea-agents` 6.10.1 moved nothing (still newest on npm and GitHub); the trigger was the vendor's signed Hopper feed advancing **6.6.2 → 6.6.3** on 2026-11-20, so the previous pin was refused at run time and by the build layer. The new pin was verified against the **package** rather than the feed's claim: the `.deb`'s detached PGP signature verifies under the vendor key `7C2D73BA…099B1BCD` (REA's primary fingerprint), and `opt/hopper/bin/Hopper` hashed out of the unpacked package equals the feed's `main_exe_hash` (`4d789f44…`). Counts are **identical to the 6.10.1 round on every image**; `doctor` reports `6.6.3` with `source: signed_package_cache`. |
| **CI, GitHub-hosted runner (quick profile)** | **59 passed / 0 failed / 13 skipped** — run [38474640500](https://github.com/alexmi256/rea-agent-docker/actions/runs/38474640500), ghidra image built on the runner in 8m52s, harness executed as the runner's uid (not the image's), artifact `verification-report-ghidra` uploaded. This run is also the regression test for the two defects CI found: the entrypoint dying on a foreign uid, and the un-gated Hopper state-dir check. |
| **CI publish run (all four, REA 6.4.0)** | run [38481777484](https://github.com/alexmi256/rea-agent-docker/actions/runs/38481777484) — every engine image built on a hosted runner (ida 10m0s, hopper 9m10s, ghidra 11m42s, all-engines longest), quick harness green on each, then published to `ghcr.io/alexmi256/rea-agent[-ghidra\|-hopper\|-ida]` with tags `6.4.0-linux-amd64` and `latest`. Public access verified independently of the CI log: `docker manifest inspect` on all four tags succeeds **anonymously** (no `ghcr.io` credentials on the machine doing the check). |
| **Local per-engine sweep, REA 6.5.0** | all 107/0/3 · ghidra 95/0/8 · hopper 88/0/7 · ida 80/0/11 — **0 failures on all four**, exit 0 on every image. The first pass caught one harness defect (`sigrok decoder inventory` asserted `uart` appeared in the decoder catalog's default 50-of-111 page); fixed by searching with `inspect-signal-decoders --query uart` and re-run. Also newly green relative to 6.4.0: sqlite, wasm, go-binary, pcap ×3, signal ×2, frida, and the RISC-V64/PowerPC ELF searches. |
| **Local per-engine sweep, dependency round (2026-10-15)** | all **120/0/3** · ghidra **108/0/8** · hopper **101/0/7** · ida **93/0/11** — 0 failures on all four, exit 0 on every image; full log in [`docs/verify-engines.txt`](verify-engines.txt). This is the round that bumped Node to 24.22.0, frida to 17.23.3, uv to 0.13.1, supergateway to 4.2.0 and added **Wakaru 1.14.0**, so the count includes 13 new checks: five assert REA's admission rules for the Wakaru binary (absolute path, readable+executable, the `wakaru <semver>` banner, the audited SHA-256, util-linux prlimit) and eight run the operation itself — a minified bundle fixture is recovered, the Evidence is asserted on schema fields (provider `wakaru`, `status: complete`, `failed: 0`, module `decompiled`, and the fingerprinted digest **`664fa067…` proving REA ran the audited asset**), the published module file is checked, and the recovered tree is then analysed with `analyze-javascript-application`. |
| **Local per-engine sweep, Hopper feed re-pin (2026-11-07)** | all **121/0/3** · ghidra **109/0/8** · hopper **102/0/7** · ida **94/0/11** — 0 failures on all four, exit 0 on every image; runs `20261107T091717Z` / `20261107T092924Z` / `20261107T094115Z` / `20261107T094312Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). `rea-agents` 6.8.0 moved nothing again — the trigger was the vendor's signed Hopper feed advancing **6.6.1 → 6.6.2** (launcher `226800f1…`) on 2026-11-06, so the previous pin was refused at run time and by the build layer. The new pin was verified against the **package** rather than the feed's claim: the `.deb`'s detached PGP signature verifies under the vendor key `7C2D73BA…099B1BCD` (REA's primary fingerprint), and `opt/hopper/bin/Hopper` hashed out of the unpacked package equals the feed's `main_exe_hash`. Counts are **identical to the 6.6.1 round on every image**; `doctor` reports `6.6.2` with `source: signed_package_cache`. |
| **Local per-engine sweep, Hopper feed re-pin (2026-10-31)** | all **121/0/3** · ghidra **109/0/8** · hopper **102/0/7** · ida **94/0/11** — 0 failures on all four, exit 0 on every image; runs `20261031T092059Z` / `20261031T093304Z` / `20261031T094453Z` / `20261031T094650Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). No REA move this time — `rea-agents` 6.8.0 was still the newest release on npm and GitHub — the trigger was the vendor's signed Hopper feed advancing to **6.6.1** (launcher `74b51599…`), which the previous pin (6.6.0, `b2271008…`) could no longer satisfy: REA refuses a launcher that is not the feed's current `main_exe_hash`, and the build layer refuses when the feed's row no longer matches the pin. Counts are **identical to the 6.8.0 round on every image**, the expected result for a package swap that adds no capability; the Hopper checks themselves are what moved (the launcher-digest check prints `74b51599…`, `doctor` reports `6.6.1` from `signed_package_cache`). |
| **Local per-engine sweep, REA 6.9.0 (this bump)** | all **121/0/3** · ghidra **109/0/8** · hopper **102/0/7** · ida **94/0/11** — 0 failures on all four, exit 0 on every image; runs `20261113T095627Z` / `20261113T100847Z` / `20261113T102052Z` / `20261113T102258Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). `rea-agents` moved **6.8.0 → 6.9.0** and Node moved 24.22.1 → 24.22.3 (same `engines.node` range); the catalog grew **229 → 255** tools (bundled skill v49 → v62), and no engine or helper admission moved. The first sweep of the round failed exactly one check on the `all` image — `playwright launch + click + DOM capture` — because 6.9.0 keeps Chromium's sandbox unless `REA_BROWSER_NO_SANDBOX` is the literal `true` (the image passed `1`), so the launch died with `Failed to move to new namespace … Operation not permitted`; fixed in the Dockerfile and both compose overlays and re-proved with the capture phase alone (14/0) before re-running the sweep. The Wakaru digest gate also moved with REA's docs (`docs/javascript-recovery.md` → `docs/guides/javascript/javascript-recovery.md`), which the checker now reads as a candidate list. |
| **Local per-engine sweep, REA 6.8.0** | all **121/0/3** · ghidra **109/0/8** · hopper **102/0/7** · ida **94/0/11** — 0 failures on all four, exit 0 on every image; runs `20261025T093139Z` / `20261025T094344Z` / `20261025T095536Z` / `20261025T095733Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). Every image carries **one more check** than the 6.7.0 round, and it is an addition rather than a capability: `extract-artifact` lost its second positional in 6.8.0, so the old exit-status check became a JSON assertion on the extraction plus one that the reported files exist under the reported `output_root`. Node moved to 24.22.1 (6.8.0's range refuses 24.22.0), the catalog grew 207 → 229 tools (skill v42 → v49), and no engine admission moved. |
| **Local per-engine sweep, REA 6.7.0** | all **120/0/3** · ghidra **108/0/8** · hopper **101/0/7** · ida **93/0/11** — 0 failures on all four, exit 0 on every image; runs `20261019T014730Z` / `20261019T015922Z` / `20261019T021101Z` / `20261019T021249Z`, full log regenerated in [`docs/verify-engines.txt`](verify-engines.txt). Counts are **identical to the previous round** on every image, which is the expected result: 6.6.0/6.7.0 added no tool family and removed none. The bump's real work was a change of gate — Hopper moved from a fixed launcher-digest allowlist to the vendor's signed release feed (so the pinned 6.4.2 build is refused outright and the image now ships 6.6.0 plus its retained evidence), the Ghidra policy source was renamed, and both had to be re-derived in `scripts/check-updates.py`, which is back to `0 actionable / 0 pending / 0 unknown`. frida moved to 17.24.1. |
| **Build failures this round caught** | Two, both real and both fixed rather than worked around: the Node layer died with `sha256sum: no properly formatted checksum lines found` because `/var/cache/rea-dl` held the *previous* version's `SHASUMS256.txt` under a version-less name (the cached filename is now version-qualified, and the stale file was deliberately left in place to prove the fix, not the cache clean); and `pip` refused `unicorn==2.1.4` with `ResolutionImpossible` because pwntools 4.15.0 declares `unicorn !=2.1.3, !=2.1.4` — so unicorn stays at 2.1.2 and the checker now reports it as `held on 2.1.2: <reason>` instead of as an available update. Neither reached GHCR: the publish step runs only after verification. |

The committed summary of the last full single-image run is in
[`docs/verify-summary.txt`](verify-summary.txt); the per-engine table from the
final sweep is in [`docs/verify-engines.txt`](verify-engines.txt).

