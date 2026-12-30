# Working on omarchy-boot-secure

`omarchy-boot-secure` manages opt-in UEFI Secure Boot setup, teardown, and
verification for Omarchy on x86_64 and aarch64. Read README.md first.

## Principles

- **Standard library only.** Keep `go.mod` free of external dependencies.
  CI tools live in `tools/go.mod` and run with `go tool -modfile=tools/go.mod`.
  The Blood package follows the same rule: `blood/package.blood` declares no
  external packages, only `std` services in `needs` rows.
- **Fail closed on firmware and signature state.** Never silently overwrite a
  custom `/etc/initcpio/post/sbctl`, never weaken the pinned Root CA check,
  and never disable Secure Boot entries while firmware Secure Boot is still
  enforced unless `--force` is passed.
- **Keep it small and flat.** Direct, obvious Go over layers and wrappers.

## Checks

Run before pushing:

```sh
go test -race -shuffle=on ./...
golangci-lint run
go tool -modfile=tools/go.mod deadcode ./...
go tool -modfile=tools/go.mod govulncheck ./...
go tool -modfile=tools/go.mod actionlint
```

When working in `blood/` (the Blood port, issue #1), run these from inside that
directory — Blood resolves the package there and reports `no Blood workspace or
package found` from the repository root:

```sh
cd blood
blood check
blood test
blood lint
blood build omarchy_boot_secure.main -o /tmp/obs-blood
```

Keep the fail-closed rules intact in the port, and prefer propagating or
reporting firmware and CA failures over `catch { _ => … }` arms: `blood lint`
flags those as `silent_catch` and `empty_catch_swallow`.
