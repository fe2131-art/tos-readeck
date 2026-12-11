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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-readeck#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
