# planarally for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for planarally v2026.2,
packaged unmodified from the official upstream Docker image.
Official site: https://planarally.io/
Help / documentation: https://github.com/Kruptein/PlanarAlly
Source repository: https://github.com/fe2131-art/tos-planarally
Publisher: fe2131-art

## Package contents

The submitted package (`planarally-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `planarally-fe2131art.lang`, `planarally-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-planarally#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-planarally (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: upstream sends anonymous usage statistics to https://stats.planarally.io once a day by default (server/src/stats/, tag v2026.2: enabled = true, enable_export = true, 86400 s; events are server start/stop, user creation and campaign open/close, with hashed IDs). This package disables collection by seeding [stats] enabled = false into config.toml, so the packaged default contacts no third-party API. Automatic update check: none (verified by a full grep of the upstream source tree at tag v2026.2). Mail (SMTP) is disabled by default and only sends if the user configures it. Client fetches use relative paths only; external URLs in the client are links, not runtime fetches. Mods the user installs may contact services they define. No Docker socket is mounted. This package is not affiliated with or endorsed by the PlanarAlly project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: upstream sends anonymous usage statistics to https://stats.planarally.io once a day by default (server/src/stats/, tag v2026.2: enabled = true, enable_export = true, 86400 s; events are server start/stop, user creation and campaign open/close, with hashed IDs). This package disables collection by seeding [stats] enabled = false into config.toml, so the packaged default contacts no third-party API. Automatic update check: none (verified by a full grep of the upstream source tree at tag v2026.2). Mail (SMTP) is disabled by default and only sends if the user configures it. Client fetches use relative paths only; external URLs in the client are links, not runtime fetches. Mods the user installs may contact services they define. No Docker socket is mounted. This package is not affiliated with or endorsed by the PlanarAlly project.
