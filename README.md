# tasmofleet for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for tasmofleet 0.60.0-4,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/hellwand/tasmofleet
Help / documentation: https://github.com/hellwand/tasmofleet
Source repository: https://github.com/fe2131-art/tos-tasmofleet
Publisher: fe2131-art

## Package contents

The submitted package (`tasmofleet-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `tasmofleet-fe2131art.lang`, `tasmofleet-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-tasmofleet#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-tasmofleet (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the firmware index is refreshed every 6 hours (at start and in the background) from api.github.com (arendst/Tasmota releases) and ota.tasmota.com (directory listings); firmware files are downloaded only when a user triggers an update, from release-assets.githubusercontent.com / objects.githubusercontent.com (GitHub release assets) or ota.tasmota.com. No telemetry, no app self-update check and no CDN use. The app also contacts Tasmota devices on the administrator-configured LAN only (HTTP polling of device IPs, /cm commands; no device is contacted until networks are configured). Optional MQTT broker, OIDC single sign-on, SMTP and notification webhooks are not configured and stay off unless an administrator reconfigures the container (they then use only the administrator-entered broker, IdP, server or webhook addresses). Device data, accounts and settings stay in the app data folder on this NAS. HTTPS with a self-signed certificate, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the firmware index is refreshed every 6 hours (at start and in the background) from api.github.com (arendst/Tasmota releases) and ota.tasmota.com (directory listings); firmware files are downloaded only when a user triggers an update, from release-assets.githubusercontent.com / objects.githubusercontent.com (GitHub release assets) or ota.tasmota.com. No telemetry, no app self-update check and no CDN use. The app also contacts Tasmota devices on the administrator-configured LAN only (HTTP polling of device IPs, /cm commands; no device is contacted until networks are configured). Optional MQTT broker, OIDC single sign-on, SMTP and notification webhooks are not configured and stay off unless an administrator reconfigures the container (they then use only the administrator-entered broker, IdP, server or webhook addresses). Device data, accounts and settings stay in the app data folder on this NAS. HTTPS with a self-signed certificate, trusted LAN only, never expose it to the internet.
