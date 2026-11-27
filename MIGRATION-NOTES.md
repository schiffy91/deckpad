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

## A defect in the new stdlib blocks this branch

btrc `a299d644c` does not compile `Library.Hardware.Bluetooth.L2CAP` for a program that reaches `L2CAPChannel`'s connect or `L2CAPListener.listen`:

```
error: Argument 's' to 'Strings.copy()' expects 'string' but got 'const char*'
   --> src/stdlib/Hardware/Bluetooth/L2CAP.btrc:99:73
   --> src/stdlib/Hardware/Bluetooth/L2CAP.btrc:189:81
```

`btrcBluetoothErrorText` in `Hardware/Bluetooth/Poll.h` returns `const char*`. `tests/UnitTests.btrc` stops there with the unchanged stdlib, and so will every deckpad program that includes the Bluetooth link. This has to be fixed in btrc before the flake input is bumped; nothing in this repository can work around it.

## What was checked

deckpad's native bindings are declared for Linux only, so no program here transpiles as it stands on macOS. The check ran on a scratch copy with two changes that are not part of this branch:

- the stdlib copy had the two L2CAP lines above cast to `char*`;
- the manifest offered the `Posix.h` bindings on macOS too, and `Screen.h` (X11) and `Awake.h` (uinput) were replaced by headers with the same signatures and empty bodies.

With that, through the Python reference compiler (btrc `a299d644c`, macOS aarch64):

| Entry | Result |
| --- | --- |
| `src/Main.btrc` | transpiles, no diagnostics |
| `src/Screen.btrc` | transpiles, no diagnostics |
| `src/Tray.btrc` | transpiles, no diagnostics |
| `tests/UnitTests.btrc` | transpiles; compiled and run on macOS: `PASS: deckpad reports, descriptors, feature commands, haptics, USB and Bluetooth views, pairing, shared links, stop chord, pad use and report pace` |
| `tests/ServerTests.btrc` | transpiles, no diagnostics |
| `tests/BluetoothHostTests.btrc` | transpiles, no diagnostics |
| `tests/FakeDeck.btrc` | transpiles, no diagnostics |

So every stdlib call in the tree type-checks against the new API, including USB/IP, the USB gadget, HIDP, pairing, `SecureChannel`, `TrustedKeys`, `HTTPServer` and the tray.

## What was not checked

- Nothing was compiled for Linux. The real `Screen.h` and `Awake.h`, and the Linux providers of USB, Bluetooth, D-Bus and the tray, were not built.
- `unit-deckpad` (the server test over loopback, the tray and the screen on a virtual display) and `vm-links` (KVM) were not run.
- `nix/package.nix` still lists `libsodium` and `dbus` as build inputs. The new stdlib has its own cryptography and D-Bus client and its manifests ask for neither on Linux, so both are probably unused now. They were left in place because only a Linux build can confirm it. The comment above `deckpad` in that file ("Beyond libc it links libsodium ... and libdbus") should be corrected in the same change.
- Keys and tokens: `SigningKey`, `TrustedKeys` and `SecureChannel` kept their names and file formats according to the stdlib sources (OpenSSH Ed25519 keys, `BTRCSC01` channel magic). Whether a machine paired under the old libsodium-backed build still pairs with a new build was not tested; `vm-links` and one real pairing should settle it.

## Remaining steps

1. Fix `Library.Hardware.Bluetooth.L2CAP` in btrc (see above).
2. Bump the `btrc` flake input to the revision that lands the restructured stdlib with that fix (`nix flake update btrc`) and commit `flake.lock`.
3. `nix flake check --no-build` (the `lint` job).
4. `ci/checks.sh unit` (`unit-deckpad`).
5. `ci/checks.sh vm` on a Linux machine with KVM (`vm-links`).
6. Drop `libsodium` and `dbus` from `nix/package.nix` if the build no longer needs them.

## Merge order

This repository is a flake input of schiffy91/nixos. Merge this branch before the nixos migration bumps its `deckpad` input, and after btrc lands with the L2CAP fix.
