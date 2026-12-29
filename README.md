# Security advisories for cx packages

Known vulnerabilities in C and C++ packages, in the form that `cx audit` reads.
[cx](https://github.com/AKJ7/cortex) is a package manager and build tool for C and C++.

> There are no advisories yet.

## Checking a project

```sh
cx audit --db https://github.com/AKJ7/cx-advisories
```

To make it the default, set `audit.database` in `.cx/config.toml` or `~/.config/cx/config.toml`:

```toml
[audit]
database = "https://github.com/AKJ7/cx-advisories"
```

## Adding an advisory

Everything here is public. If a vulnerability isn't known to the public yet, report it to the library's
maintainers first, and add it here once there is a fix or they have published it.

Open a pull request with one file per advisory, `<package>/<id>.toml`. The ID is `CX-<year>-<number>`, with
the next free number of the year.

```toml
[advisory]
id = "CX-2026-0001"
package = "mathx"
title = "Integer overflow in mathx::add"
url = "https://example.com/advisories/42"    # optional: upstream's advisory or the CVE

[versions]
affected = [">=1.0.0, <1.2.0"]               # requirements, as in cx.toml; any of them matches
patched = [">=1.2.0"]                        # optional
```

- **`package`** is the package's name in the cx index.
- **`informational = "unmaintained"`** in `[advisory]` makes it a warning instead of a vulnerability.
- **`withdrawn = "2026-03-01"`** in `[advisory]` says that it no longer applies. Withdraw an advisory
  instead of deleting it.
