# Blood port (experiment)

A partial port of `omarchy-boot-secure` to the [Blood](https://blood-lang.org)
language. The Go implementation is still the real program. This package is a
test-bed for comparing Blood against Go on a small, fail-closed system tool.

## What is ported

| Go file | Blood file | Status |
|---|---|---|
| `main_test.go` helpers (`splitKernelCmdline`, `parseKernelBool`, `iommuPassthroughOff`, `kexecCmdlineDisabled`) | `cmdline.blood` | ported, tested |
| `preflight.go` (`isACPITableName`, `zbookSleepFixed`) | `hardware.blood` | ported, tested |
| `ca.go` fingerprint rule (`isValidSHA256Hex`, pinned hash) | `crypto.blood` | ported, tested |
| `esl.go` (`parseESLCerts`) | `esl.blood` | ported, tested |
| `pcr7.go` (`parseTPM2PCR7DBAuthorities`, legacy TCG 1.2, SHA-1/SHA-256 checks) | `pcr7.blood` | ported, tested |
| `crypto/sha256`, `crypto/sha1` | `crypto.blood` | implemented in Blood, test vectors |
| `main.go` CLI parsing (`--version`, usage, unknown options) | `main.blood` | ported |

`enable`, `disable`, `status`, `--check`, `--check-hardware`, and `guard-sbctl`
are wired to Blood implementations in `commands.blood`, `sys.blood`,
`preflight.blood`, and `sbctl.blood`. The implementations are functionally
ported but simplified in places (e.g. sbctl enrollment shells out to the
`sbctl` binary, and `cmd_status` performs a subset of Go's 15 checks).
The Go program remains the shipped binary until the port reaches parity.

## Run

```sh
cd blood
blood test
blood check
blood lint
blood build omarchy_boot_secure.main -o /tmp/obs-blood
```

## Notes

- Blood has no SHA-256 or X.509 parser in `std`, so `sha256`/`sha1` are
  implemented here and pinned by known-answer tests.
- Blood strings cannot be converted to owned values implicitly in slices;
  views use interpolation (`"${x}"`). See `cmdline.blood`.
- The Go program stays the shipped binary until the remaining pieces (X.509
  parsing, sysfs/efivarfs reads, process runner, sbctl flow) are ported.
