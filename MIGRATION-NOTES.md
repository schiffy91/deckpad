# Migrate to btrc's restructured standard library (Wave 10)

## What changed

All 27 `.btrc` sources went through btrc's migration codemod (`python3 -m src.devex.migrate`); ten were then finished by hand. The manifests, both `btrc.lock` files, the native headers and the Nix files are unchanged.

Codemod:

- Imports moved: `Library.Network` to `Library.Net.Sockets`, `Library.HTTP` to `Library.Net.HTTP`, `Library.USB.*`, `Library.Bluetooth.*` and `Library.HID` to `Library.Hardware.*`, `Library.Tray` to `Library.UI.Native.Tray`, `Library.Crypto.SecureChannel` to `Library.Crypto.Channel`, and `Library.FileSystem`, `Library.Process`, `Library.Console`, `Library.CLI`, `Library.Platform` to `Library.System.*`. Imports of prelude modules (`Bytes`, `Vector`, `Map`, `Timer`) are gone.
- `.len`, `.len()`, `.length()` and `.count()` on collections are now the `.length` property.
- `a.equals(b)` is now `a == b`, and `new Vector<T>()` is `[]`.

By hand:

| Old | Now | Where |
| --- | --- | --- |
| `import Library.Crypto;` (the whole old package) | `Library.Crypto.Keys` for `SigningKey`, `PublicKey`, `TrustedKeys`; `Library.Crypto.Channel` for `SecureChannel`; `Library.Core.Bytes.Base64`; `Library.Crypto.Primitives.SystemRandom` | `src/Control.btrc`, `src/Host.btrc`, `src/Main.btrc`, `src/NetworkLink.btrc`, `src/Trust.btrc`, `tests/ServerTests.btrc`, `tests/UnitTests.btrc` |
| `Sodium.require(); Sodium.randomBytes(24)` | `SystemRandom.bytes(24)`: libsodium is retired, the stdlib's own generator needs no setup call | `src/Control.btrc` |
| `self.server.fd` on an `HTTPServer` (now private) | `self.server.isListening()` and `self.server.handle()` | `src/Control.btrc` |
| `pairing.trusted().count()` | `pairing.trusted().length` | `tests/UnitTests.btrc` |
| `int main(int argc, char** argv)` with `CLIArgs(argc, argv)` | `int main(Vector<string> given)` with `CLIArgs.from(given)` (the constructor is private now) | `src/Main.btrc`, `src/Screen.btrc`, `tests/ServerTests.btrc`, `tests/BluetoothHostTests.btrc`, `tests/FakeDeck.btrc` |

## Defects in the new stdlib that block this branch

btrc `a299d644c` does not compile four stdlib modules deckpad needs. All four are in btrc, and nothing in this repository can work around them.

| Module | Error | Fix that made it compile in a scratch copy |
| --- | --- | --- |
| `Hardware/Bluetooth/L2CAP.btrc:99`, `:189` | `Argument 's' to 'Strings.copy()' expects 'string' but got 'const char*'` (`btrcBluetoothErrorText` in `Poll.h` returns `const char*`) | cast the result to `char*` |
| `Interop/DBus/DBusCookie.btrc` | `'Bytes' is defined in Bytes.btrc but DBusCookie.btrc does not import it` | `import Library.Core.Bytes;` |
| `Hardware/USB/Linux/USBGadgetProvider.btrc` | `'FileSystem' is defined in FileSystem.btrc but USBGadgetProvider.btrc does not import it` | `import Library.System.FileSystem;` |
| `Hardware/USB/Linux/USBHostProvider.btrc` | same, for `FileSystem` | `import Library.System.FileSystem;` |

The first shows on every target. The other three are in Linux providers, so they only show when compiling for Linux. With the unchanged stdlib only `src/Screen.btrc` transpiles for Linux; `Main`, `Tray` and all four test programs stop in one of these modules.

## What was checked

Through the Python reference compiler of btrc `a299d644c`, with `--target linux-aarch64`. Linux headers came from a scratch sysroot: symlinks to the glibc, kernel-header, libX11 and xorgproto store paths this Mac already holds, with a cflags-only pkg-config stand-in for `x11`. That type-checks and lowers the Linux providers and reads deckpad's real `Posix.h`, `Awake.h` and `Screen.h`. It compiles and links nothing.

| Entry | Unchanged stdlib | Scratch stdlib with the four fixes above |
| --- | --- | --- |
| `src/Main.btrc` | stops in `USBGadgetProvider` | transpiles, no diagnostics |
| `src/Screen.btrc` | transpiles, no diagnostics | transpiles, no diagnostics |
| `src/Tray.btrc` | stops in `DBusCookie` | transpiles, no diagnostics |
| `tests/UnitTests.btrc` | stops in `DBusCookie` | transpiles, no diagnostics |
| `tests/ServerTests.btrc` | stops in `USBHostProvider` | transpiles, no diagnostics |
| `tests/BluetoothHostTests.btrc` | stops in `DBusCookie` | transpiles, no diagnostics |
| `tests/FakeDeck.btrc` | stops in `USBGadgetProvider` | transpiles, no diagnostics |

So every stdlib call in the tree type-checks against the new API, including USB/IP, the USB gadget, HIDP, pairing, `SecureChannel`, `TrustedKeys`, `HTTPServer` and the tray.

The unit suite was also built and run on macOS. That needed a second scratch copy in which the `Posix.h` bindings were offered on macOS and `Screen.h` and `Awake.h` were reduced to their signatures; with it and the L2CAP fix, `tests/UnitTests.btrc` compiles with `cc -std=c11` and prints `PASS: deckpad reports, descriptors, feature commands, haptics, USB and Bluetooth views, pairing, shared links, stop chord, pad use and report pace`.

## What was not checked

- No C was compiled or linked for Linux.
- `unit-deckpad` (the server test over loopback, the tray and the screen on a virtual display) and `vm-links` (KVM) were not run.
- `nix/package.nix` still lists `libsodium` and `dbus` as build inputs. The new stdlib has its own cryptography and D-Bus client and its manifests ask for neither on Linux, so both are probably unused now. They were left in place because only a Linux build can confirm it. The comment above `deckpad` in that file ("Beyond libc it links libsodium ... and libdbus") should be corrected in the same change.
- Keys and tokens: `SigningKey`, `TrustedKeys` and `SecureChannel` kept their names and file formats according to the stdlib sources (OpenSSH Ed25519 keys, `BTRCSC01` channel magic). Whether a machine paired under the old libsodium-backed build still pairs with a new build was not tested; `vm-links` and one real pairing should settle it.

## Remaining steps

1. Fix the four stdlib modules in btrc (see above).
2. Bump the `btrc` flake input to the revision that lands the restructured stdlib with those fixes (`nix flake update btrc`) and commit `flake.lock`.
3. `nix flake check --no-build` (the `lint` job).
4. `ci/checks.sh unit` (`unit-deckpad`).
5. `ci/checks.sh vm` on a Linux machine with KVM (`vm-links`).
6. Drop `libsodium` and `dbus` from `nix/package.nix` if the build no longer needs them.

## Merge order

This repository is a flake input of schiffy91/nixos. Merge this branch before the nixos migration bumps its `deckpad` input, and after btrc lands with the four stdlib fixes.
