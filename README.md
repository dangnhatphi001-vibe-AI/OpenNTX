<p align="center">
  <img src="screenshots/banner.png" alt="OpenNTX Banner" width="850">
</p>

# OpenNTX

**A Windows application subsystem for Linux — double-click an `.exe`, and Linux handles the rest.**

> **Status: alpha, development paused since June 2026 — looking for support to continue.**
> The code works as a proof of concept, but it is not yet a product you should
> rely on. This README says plainly what exists, what does not, and what
> support would unlock.

## The problem

Wine can run Windows applications on Linux, and after 30 years it is very
good at translating the Windows API. What Wine does not give you is a
*subsystem*: every application lives in a hand-managed prefix, installers
scatter files with no record of what changed, nothing is sandboxed by
default, and double-clicking an `.exe` in a file manager is still an
exercise in wrapper scripts and forum posts.

OpenNTX is the layer that sits between a Windows application and the Linux
host. Wine remains the compatibility engine underneath — OpenNTX does not
try to replace it. OpenNTX handles identity, isolation, profiles, and
desktop integration, so running a Windows app feels like running a Linux
app.

## How it works

When you run an `.exe` on a system with OpenNTX installed:

1. The **Linux kernel** intercepts execution through `binfmt_misc` (the MZ
   header is registered as a known format) and redirects to the OpenNTX
   runtime.
2. The runtime **SHA-256 hashes** the PE file and looks it up in the
   compatibility profile database.
3. **Known app:** it launches in an isolated sandbox — cgroups v2 resource
   limits, namespace isolation, per-app registry stored as TOML, and a
   process reaper that cleans up zombies.
4. **Unknown app:** the first run is captured live with `inotify`. Every
   filesystem change is recorded, and a compatibility profile is generated
   automatically, so the second run is a known-app run.
5. A Slint GUI and a small REST API expose app management, deployment by
   drag-and-drop, and real-time monitoring. Packaging is a single `.deb`
   with a systemd daemon.

## What exists today

Built between April and June 2026, in Rust:

- **~21,000 lines of Rust** across 4 crates (`openntx-core`, `openntx-cli`,
  `openntx-appportal`, `openntx-gui`), **321 tests**
- Kernel integration via `binfmt_misc`, PE analysis, SHA-256 app identity
- Compatibility profile database with JSON persistence
- Real-time installer capture (`inotify`) with automatic profile generation
- Sandbox: cgroups v2 CPU/memory governance, mount/network namespaces,
  security tiers, process reaper
- Per-app virtual registry (TOML-backed HKLM/HKCU emulation)
- TUI AppPortal with live capture streaming over a Unix domain socket
- Slint GUI with drag-and-drop deployment and native file dialogs
- Automated `.deb` generation, systemd service, headless daemon mode
- 7 releases, latest **v3.0.0-alpha** (June 2026)

## What does not exist yet

Honesty matters more than hype, especially for an alpha:

- **No broad app compatibility testing.** The machinery runs, but it has
  not been validated against a matrix of real-world Windows applications.
  Expect breakage.
- **Graphics is a stub.** Virtual HWND allocation and a framebuffer exist;
  real GDI/DirectX window mapping is not done. Wine still renders.
- **No security audit.** The sandbox design is serious, but nobody
  independent has reviewed it. Do not run untrusted binaries expecting
  OpenNTX to contain them.
- **Storage is not deduplicated yet.** Each app currently gets its own
  Wine prefix (300–500 MB of duplicated system DLLs per app). The planned
  fix is an overlay design: one shared read-only base prefix, with only
  each app's differences stored in its own writable layer — the same
  layering containers use. That also makes resetting an app to a clean
  state a matter of dropping its layer.
- **One maintainer, no funding.** Development paused in June 2026 (see
  below).

## Why development paused

OpenNTX is built by one developer, in Vietnam, on consumer hardware, with
AI-assisted development. In mid-2026 the limiting factor stopped being
ideas and became tooling: the models available at the time were not strong
enough for the hardest parts of this codebase — sandbox security, kernel
integration edge cases, and compatibility debugging — and there was no
budget for better models, test hardware, or full-time hours.

The project did not die; it stalled at exactly the point where support
changes the outcome.

## What support would unlock

Sponsorship, grants, or programs like **Codex for Open Source** would go
directly to:

1. **Stronger AI models for development and security review** — the single
   biggest bottleneck identified above. Sandbox and namespace code is
   precisely where a careful second pair of eyes matters most.
2. **A real compatibility test matrix** — run the top Windows applications
   Linux users actually ask for, publish the results, and ship curated
   profiles for the ones that work.
3. **Overlay storage** — shared base prefix plus per-app writable layers,
   so ten apps cost little more disk than one.
4. **Graphics integration** — replace the window stub with real mapping so
   sandboxed apps integrate with the desktop properly.
5. **Regular releases** — the goal is a boring, dependable alpha that
   early adopters can install, break, and report against.

The near-term goal is deliberately narrow: **make 10 popular Windows
applications install and run reliably, with published test results** —
not "run everything." A subsystem earns trust one verified app at a time.

## Quick start

```bash
# Build from source (Rust toolchain required)
cargo build --release

# Or build the Debian package
./tools/build-deb.sh
sudo dpkg -i openntx.deb
```

Requires Wine (`wine-binfmt | wine`), systemd, and cgroups v2. See
[`docs/`](docs/) for architecture notes and [`ROADMAP.md`](ROADMAP.md) for
the full version history.

## Contributing

Issues, compatibility reports, and pull requests are welcome — a report
that says "app X fails at step Y on distro Z" is genuinely valuable at
this stage. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

Source-available under the **PolyForm Noncommercial License 1.0.0**; see
[`LICENSE`](LICENSE) and [`COMMERCIAL-LICENSE.md`](COMMERCIAL-LICENSE.md).
Commercial licensing is available from the maintainer — it is also one of
the ways this project can fund its own continuation.

---

*OpenNTX is not affiliated with Microsoft, WineHQ, or CodeWeavers. Wine is
the compatibility engine; OpenNTX is the subsystem around it.*
