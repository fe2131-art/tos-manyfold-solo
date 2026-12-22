# manyfold-solo for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for manyfold-solo 0.156.0,
packaged unmodified from the official upstream Docker image.
Official site: https://manyfold.app
Help / documentation: https://manyfold.app
Source repository: https://github.com/fe2131-art/tos-manyfold-solo
Publisher: fe2131-art

## Package contents

The submitted package (`manyfold-solo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `manyfold-solo-fe2131art.lang`, `manyfold-solo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-manyfold-solo#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-manyfold-solo (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and has no update check. The app contacts nothing outside your NAS unless an administrator configures it: anonymous usage reporting is opt-in only (and then sends an anonymous ID, app version, git SHA, image tag and architecture to tracking.manyfold.app (the Manyfold project's own telemetry endpoint) once a day); printing services, federation, OIDC, S3 storage and email only when set up. Plugins installed from the web UI do not persist; place plugins in the config folder instead. It runs as a non-root user (1000:1000) with no root process. Plain HTTP by design; use it only on a trusted LAN.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and has no update check. The app contacts nothing outside your NAS unless an administrator configures it: anonymous usage reporting is opt-in only (and then sends an anonymous ID, app version, git SHA, image tag and architecture to tracking.manyfold.app (the Manyfold project's own telemetry endpoint) once a day); printing services, federation, OIDC, S3 storage and email only when set up. Plugins installed from the web UI do not persist; place plugins in the config folder instead. It runs as a non-root user (1000:1000) with no root process. Plain HTTP by design; use it only on a trusted LAN.
