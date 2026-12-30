# Blood port (experiment)

A port of `omarchy-boot-secure` to the [Blood](https://blood-lang.org) language
(anomalyco/blood, pre-alpha). The Go implementation is still the shipped binary;
this package is the test-bed for comparing Blood against Go on a small,
fail-closed system tool.

The whole command surface is wired — `enable`, `disable`, `status`, `--check`,
`--check-hardware`, `--version`, and `guard-sbctl` — but the port is not yet at
parity with Go. See [Parity gaps](#parity-gaps-why-go-still-ships) below.

## What is ported

| Go source | Blood file | Status |
|---|---|---|
| `main_test.go` helpers (`splitKernelCmdline`, `parseKernelBool`, `iommuPassthroughOff`, `kexecCmdlineDisabled`) | `cmdline.blood` | ported, tested |
| `preflight.go` (`isACPITableName`, `zbookSleepFixed`, arch suffix, signed loader) | `hardware.blood` | ported, tested |
| `ca.go` fingerprint rule (`isValidSHA256Hex`, pinned hash) | `crypto.blood` | ported, tested |
| `crypto/sha256`, `crypto/sha1` | `crypto.blood` | implemented in Blood, known-answer vectors |
| `ca.go` `verifyCA` (PEM/DER read, fingerprint pin) | `x509.blood` | ported: PEM decode, DER shape check, `verify_ca` |
| `esl.go` (`parseESLCerts`) | `esl.blood` | ported, tested |
| `pcr7.go` (`parseTPM2PCR7DBAuthorities`, legacy TCG 1.2, SHA-1/SHA-256) | `pcr7.blood` | ported, tested |
| efivar reads (`efivarBool`, db/CA membership) | `efivar.blood` | ported |
| sysfs/ESP/state helpers (`sys_linux.go`, `sys_other.go`) | `sys.blood`, `config.blood` | ported: `Config`, `euid`, ESP/namespace discovery, atomic writes, root gate, type-1 conf validation |
| `preflight.go` (EFi signature check, TPM PCR bank, IOMMU/DMI, Steam Deck + ZBook quirks) | `preflight.blood` | ported |
| `sbctl.go` (backup, CA/KEK enrollment, post-guard script, tracked paths, immutable EFI vars) | `sbctl.blood` | ported; immutable flags go through `chattr` because Blood has no generic ioctl |
| `commands.go` (`enable`, `disable`, `status`, `--check`, `--check-hardware`, `guard-sbctl`) | `commands.blood` | ported; `cmd_status` covers all 15 of Go's status checks |
| `main.go` CLI parsing | `main.blood` | ported: `--version`, usage, unknown options exit 2 |
| Go test-suite vectors | `port_tests.blood`, `ca_tests.blood` | 22 tests |

Entry point: `omarchy_boot_secure.main` (`blood/package.blood`), capabilities
`[.Fs, .Process, .Env, .Stdio, .Clock, .Tty]`, no external package dependencies.

## Run

Run these from inside `blood/` — Blood resolves the package there, and reports
`no Blood workspace or package found` from the repository root.

```sh
cd blood
blood test
blood check
blood lint
blood build omarchy_boot_secure.main -o /tmp/obs-blood
/tmp/obs-blood --version   # -> omarchy-boot-secure dev
```

Verified 2026-12-30 on `feat/blood-port`: `blood test` 22 passed / 0 failed,
`blood check` ok, `blood lint` 103 warnings + 43 advice with 0 errors, build ok.
The Go suite is untouched on this branch; `go test -race -shuffle=on -count=1
./...` passes on the checkout that owns the `.go` sources.

## Parity gaps (why Go still ships)

- **Failure detail.** Blood collapses firmware and CA failures into coarse
  PASS/FAIL lines (`catch { _ => … }`), where Go prints the underlying error
  text — for example `omarchy CA in db` reports `CA verification failed`
  instead of the `verifyCA`/efivar error. `blood lint` flags this as 83
  warnings (`silent_catch` 59, `empty_catch_swallow` 24) across
  `preflight.blood` (48 findings), `commands.blood` (47), `sbctl.blood` (28),
  `sys.blood` (16), and `config.blood` (4). They matter here because the
  project principle is fail-closed *and* legible: a swallowed read error must
  not turn into a PASS.
- **Style advice (43 findings).** `unused_needs` 31 (unused `std.sys.Stdio`
  rows), `needless_clone` 9, `unmarked_copy` 1, `swappable_str_params` 1
  (`valid_type1_conf`), `bool_param_flag` 1; plus `unused_local` 4 and
  `clone_in_loop` 2 warnings.
- **Fuzz parity.** Go's `FuzzParseESLCerts` and `FuzzParseTPM2PCR7DBAuthorities`
  are not ported to `blood test --fuzz` yet.
- **Unaudited crypto.** `sha256`/`sha1` are in-package Blood code pinned by
  known-answer tests. Treat them as test-bed only.

## Notes (Blood quirks)

- Blood `std` has no SHA-256, SHA-1, or X.509 parser, so `crypto.blood` and
  `x509.blood` implement them and pin the results with test vectors.
- Blood `str` has no `+`; use interpolation. String slices need explicit owning
  (`"${x}"`) — see `cmdline.blood`.
- No generic ioctl, so immutable EFI variables are handled with `chattr`
  (`clear_efi_var_immutable`).
- Fixed system binaries (`sbctl`, `sbverify`, …) are driven through the process
  runner, mirroring Go's runner in `main.go`.
