# croncrow for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for croncrow 0.2.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/achedon12/croncrow
Help / documentation: https://github.com/achedon12/croncrow
Source repository: https://github.com/fe2131-art/tos-croncrow
Publisher: fe2131-art

## Package contents

The submitted package (`croncrow-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `croncrow-fe2131art.lang`, `croncrow-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-croncrow#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-croncrow (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default the server sends anonymous usage statistics once a day to https://stats.leoderoin.fr/v1/ping (random instance id, version, architecture, OS, deploy mode, and coarse usage ranges such as host/job counts and which notification channels are enabled; never a host name, command, address, email or URL). This package sets CRONCROW_ANONYMOUS_STATS=false, so no statistics are sent. No update check. SMTP and webhook/Discord/Slack/ntfy/Telegram/Gotify/Matrix/Pushover alerts are optional and user-configured only; nothing is sent unless you set them up. Agents connect outbound to the server over HTTPS only (plain HTTP is refused); agent linking needs an HTTPS reverse proxy. The agent install command downloads the agent binary from GitHub releases when you run it on a monitored host.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default the server sends anonymous usage statistics once a day to https://stats.leoderoin.fr/v1/ping (random instance id, version, architecture, OS, deploy mode, and coarse usage ranges such as host/job counts and which notification channels are enabled; never a host name, command, address, email or URL). This package sets CRONCROW_ANONYMOUS_STATS=false, so no statistics are sent. No update check. SMTP and webhook/Discord/Slack/ntfy/Telegram/Gotify/Matrix/Pushover alerts are optional and user-configured only; nothing is sent unless you set them up. Agents connect outbound to the server over HTTPS only (plain HTTP is refused); agent linking needs an HTTPS reverse proxy. The agent install command downloads the agent binary from GitHub releases when you run it on a monitored host.
