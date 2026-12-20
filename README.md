# gibsons-broadband-monitor for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for gibsons-broadband-monitor 0.5.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/gibbo1973/gibsons-broadband-monitor
Help / documentation: https://github.com/gibbo1973/gibsons-broadband-monitor
Source repository: https://github.com/fe2131-art/tos-gibsons-broadband-monitor
Publisher: fe2131-art

## Package contents

The submitted package (`gibsons-broadband-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `gibsons-broadband-fe2131art.lang`, `gibsons-broadband-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-gibsons-broadband-monitor#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-gibsons-broadband-monitor (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update check. Speed tests are its core function: the bundled speedtest-go binary connects to speedtest.net servers (default every 60 minutes, plus manual runs) and stores only the measured speed, latency and server info in the local database. Connectivity probes GET https://www.google.com/generate_204 and https://www.cloudflare.com/cdn-cgi/trace (default every 30 seconds) for outage detection. Optional ntfy alerts POST only if the user sets ALERT_NTFY_URL (unset by default). It runs as a non-root user (1000:1000) via an entrypoint bypass: the stock entrypoint needs chown/setuid to uid 10001. No login by default and no default password: set DASHBOARD_PASSWORD before any remote use, trusted LAN only. Plain HTTP by design. This package is not affiliated with or endorsed by the Gibsons-Broadband-Monitor project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update check. Speed tests are its core function: the bundled speedtest-go binary connects to speedtest.net servers (default every 60 minutes, plus manual runs) and stores only the measured speed, latency and server info in the local database. Connectivity probes GET https://www.google.com/generate_204 and https://www.cloudflare.com/cdn-cgi/trace (default every 30 seconds) for outage detection. Optional ntfy alerts POST only if the user sets ALERT_NTFY_URL (unset by default). It runs as a non-root user (1000:1000) via an entrypoint bypass: the stock entrypoint needs chown/setuid to uid 10001. No login by default and no default password: set DASHBOARD_PASSWORD before any remote use, trusted LAN only. Plain HTTP by design. This package is not affiliated with or endorsed by the Gibsons-Broadband-Monitor project.
