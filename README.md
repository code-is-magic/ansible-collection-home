<!--
Copyright: (c) 2026, Richard Lynch
SPDX-License-Identifier: GPL-3.0-or-later
-->

# richard_lynch.home

Home automation roles and plugins: Home Assistant configuration, dashboards, secrets, updates and backup schedule through its own APIs; declared Zigbee (ZHA) bindings reconciled against the live devices; and a Canon PIXMA printer's settings, password and maintenance jobs through its Remote UI.

## Roles

| Role | Description |
| ---- | ----------- |
| `canon_printer` | Manage a Canon PIXMA printer through its Remote UI admin API |
| `config_zigbee_bindings` | Converge Zigbee direct bindings (switch -> light) via ZHA |
| `homeassistant_backup` | Set Home Assistant's native backup schedule via the websocket API |
| `homeassistant_config` | Deploy Home Assistant's hand-authored YAML from a source directory to HAOS |
| `homeassistant_lovelace` | Deploy Home Assistant Lovelace dashboards in YAML mode, with a drift gate |
| `homeassistant_secrets` | Manage a marked block of Home Assistant's secrets.yaml from 1Password |
| `homeassistant_update` | Update Home Assistant Core, OS or Supervisor, with backup and rollback |

## Install

Use ansible-core 2.19 or newer. In the estate, select the approved OpenArtifact
Galaxy v3 group as the only server. Use read-only access and keep credentials
out of the project. Run this command once the release is available there.

```sh
ansible-galaxy collection install richard_lynch.home:1.1.1
```

To pin the collection in `requirements.yml`, use

```yaml
collections:
  - name: richard_lynch.home
    version: "1.1.1"
```

To use public Ansible Galaxy instead, choose it explicitly as the only server.
Check that the version and all dependencies are available before running the
same command. Publication to Galaxy can lag behind an internal release.
Stop on a checksum mismatch.

### Recover from GitHub Releases

From the GitHub release tagged `v1.1.1`, download `richard_lynch-home-1.1.1.tar.gz`
and `SHA256SUMS` into an empty directory. Use the collection asset, never a source
archive. Compare the SHA-256 with your independently reviewed release pin.
The checksum file alone only checks the download.

For a complete offline install, put these dependency archives in the same directory.
Obtain the original packages from a trusted snapshot and verify every digest against
`ansible/collections.lock.json` from the reviewed release commit. The lock records
the versions used for testing. Other versions allowed by `galaxy.yml` may also work.
With an empty collection path, run

```sh
sha256sum --check --strict SHA256SUMS &&
ansible-galaxy collection install --offline -p ./collections \
  ./richard_lynch-home-1.1.1.tar.gz \
  ./community-general-13.5.2.tar.gz \
  ./community-library_inventory_filtering_v1-1.1.5.tar.gz \
  ./richard_lynch-common-1.2.0.tar.gz &&
ansible-galaxy collection list -p ./collections
```

Check every installed name and version before using `./collections`.

## Development

```sh
make check                          # every check CI runs, in the devcontainer
make ansible-sanity ansible-test    # ansible-test on its own
make ansible-build                  # the tarball a release publishes: tracked files only, into ansible/dist
```

CI, the disclosure gate and releases are the Ansible stack of
[template-core](https://github.com/Richard-Lynch/template-core)
([docs/template/ansible.md](docs/template/ansible.md)). A release is a merged pull
request that bumps `version` in `galaxy.yml` and adds the matching
`CHANGELOG.md` section.

On a trusted checkout, `make check` uses OpenArtifact by default. The host
verifies original dependency archives against `ansible/collections.lock.json`
before the devcontainer installs them offline. Set `OPENARTIFACT_READ_VAULT` and
`OPENARTIFACT_READ_ITEM` to the approved 1Password vault and item title. Never supply registry credentials to a pull request.
A separate workflow on the default branch refreshes verified archives after
each push to that branch, monthly and on request. Same-repository pull requests
use the artifact matching the exact lock and recheck every archive offline.
If you change a pinned version, ask a maintainer to refresh the artifact for
that pull request with `make ansible-refresh PR=<number>` and rerun the check.

To recover from a registry outage, put only the dependency archives listed
above in `logs/registry-github/` and run `ANSIBLE_LOCK_SOURCE=github make check`.
This verifies local files and makes no GitHub download. To verify the same
locked versions and digests from public Galaxy instead, run `ANSIBLE_LOCK_SOURCE=galaxy make check`.
Neither path is selected automatically. Return to the default with `make check`
after unsetting `ANSIBLE_LOCK_SOURCE`.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).

## module_utils

`homeassistant` (REST client behind `homeassistant_info`), `canon_rui` (Canon printer RUI client) and
`ha_websocket` (an authenticated Home Assistant WebSocket client for the registry, zones and helpers).
