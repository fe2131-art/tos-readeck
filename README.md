# Readeck for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Readeck](https://readeck.org/) — the open-source bookmark and
read-it-later application: save web pages from the web interface
and read them later, distraction-free, with labels, favorites
and full-text search — for TerraMaster NAS devices running
TOS 7.0+.

Single container with embedded SQLite. Packaged from the
official Readeck container image,
`codeberg.org/readeck/readeck:0.23.6` (package version is
0.23.6).

## License

Readeck is licensed under the **AGPL-3.0** license (see
`upstream-LICENSE.txt`). There is no commercial carve-out in
the shipped image.

## First run

No account is packaged. On first use, create the administrator
account in the web interface promptly. Until that first account
exists, anyone who can reach the port could create it first, so
keep it on a trusted LAN and do not expose it beyond the LAN
until setup is complete.

The TOS data folder holds the generated `config.toml` (with a
randomly generated secret key), the embedded SQLite database
and the saved articles. Back the whole TOS data folder up with
the rest of the NAS data, and keep the backup private because
it contains the secret key.

Only the web interface port is published (18131 → 8000).

## Package contents

The submitted package (`readeck-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide: `config.ini`, `readeck-fe2131art.lang`,
`readeck-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- Readeck installation documentation:
  https://readeck.org/en/docs/compose
- Readeck website: https://readeck.org/
