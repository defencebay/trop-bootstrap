# TROP Standalone

Run on the Linux host (Ubuntu or Debian with `systemd`). Required: `curl`, `sudo`, internet access and a DefenceBay TROP token. Choose a [profile and host size](docs/requirements.md) first.

See [network and firewall requirements](docs/network.md) for client ports and when public access is needed. LAN/VPN installations do not need public application ports.

For browser video, see [WebRTC addresses and DNS](docs/network.md#webrtc-addresses-and-dns),
including installations whose public DNS is configured later.

## Fresh install

![Install and setup terminal demo](docs/media/install.gif)

```bash
mkdir -p "$HOME/trop-bootstrap" && cd "$HOME/trop-bootstrap"
curl -fL https://github.com/defencebay/trop-bootstrap/releases/latest/download/trop-bootstrap -o trop-bootstrap
chmod +x trop-bootstrap
./trop-bootstrap
```

```text
TROP token: [hidden input]
TROP release tag [latest stable]: [Enter]
Verified release-assets directory [/opt/trop/releases/<release>]: [Enter]
Choose an option [1]: 1
Installation profile: 3             # 1 Server; 2 Platform; 3 Platform + TOC + Crisis
Setup mode: 1                       # Standard
TROP Server hostname: trop.example.com
LAN address for TROP: 192.168.20.10 # client-facing interface
Install global TROP operator tools on this server? true
```

```bash
readlink -f /opt/trop/current
trop status
trop health
trop-doctor install-validate
```

Profile selection comes from the signed private release. In the updated installer,
profile `3` is the recommended Server/XMPP/TOC/Crisis installation: CloudTAK is an
internal backend, legacy Server UI is not deployed, and AI is disabled. RAVEN,
Kraken and Colata are enabled; RAVEN initially uses shadow mode. Crisis adds n8n,
Tile38 and a database in existing PostGIS. TOC/Crisis use shared SSO and persistent
sessions. External logs and GlitchTip remain opt-in. Existing installed
configurations preserve their explicit flags during upgrade.

The public bootstrap remains a one-file launcher: it downloads and verifies the
private bundle; the private installer owns profile selection and deployment. These
profile changes require a new signed release, not a launcher code change. Check the selected release notes for publication and qualification status before
assuming an older downloaded release has the new profile.

The wizard asks for host integrations separately; review its plan. `install-validate` prompts for administrator credentials. Configure DNS for other LAN clients separately.

### Python and Go

There are two self-contained launcher files:

- `trop-bootstrap.sh` (release asset `trop-bootstrap`) installs and updates Python.
- `trop-bootstrap-go.sh` (release asset `trop-bootstrap-go`) installs and updates Go.

The existing Python download command stays unchanged. Go commands require a
published launcher release version 0.5.0 or later whose assets actually include
`trop-bootstrap-go`, plus a matching private Go release. Check release assets;
do not assume the current `latest` contains the Go file. For such a release:

```bash
curl --proto '=https' --tlsv1.2 -fL \
  https://github.com/defencebay/trop-bootstrap/releases/latest/download/trop-bootstrap-go \
  -o trop-bootstrap-go
chmod +x trop-bootstrap-go
./trop-bootstrap-go
```

Each launcher has a fixed backend, its own application package and release list.
Read-only `--list-releases` works even when the host runs the other backend,
without downloading Zarf or inspecting the installed application package.
There is no Python/Go menu or `--backend` flag. For a download checkpoint or a
release listing, use the corresponding file:

```bash
./trop-bootstrap-go --release latest --fetch-only
./trop-bootstrap --list-releases
```

Go includes native TOC, TROP-ID, TAK bridge, PostgreSQL, XMPP and media.
The guided setup offers Crisis when the signed Go package bundles it. Enter a
dedicated DNS hostname to enable it on a fresh Go host, or leave the prompt blank.
For a specific signed release, use:

```bash
./trop-bootstrap-go --release rNN-YYYYMMDD --crisis-hostname crisis.example.com
```

Resolve the Crisis hostname to the Standalone LAN address, give browsers trust
in the installation CA, and open Crisis from TOC as an administrator. The hostname
must differ from the Go TOC/API and XMPP names. To enable Crisis during an upgrade,
use the retained Go configuration as described in the
[backend guide](https://github.com/defencebay/trop-infra/blob/master/docs/standalone-backends.md).

Use `trop-bootstrap-go --settings FILE` to pass Go package settings and
credential-file references to a compatible verified installer. The installer
validates and retains the settings for later deployments. See the
[Go Standalone settings format](https://github.com/defencebay/trop-infra/blob/master/docs/standalone-backends.md#go-site-settings).
For settings that reference credentials, prepare the root-owned
`/etc/trop/site-credentials` directory and its files before running the
launcher. The same flow works on a fresh install and on an upgrade.
Use `workloads.<name>.config` for application environment settings. Those
settings use the workload's Kubernetes ConfigMap and can change on the same
signed release.

Go setup leaves hosts-file changes, system CA trust and global operator tools
disabled; qualify these integrations separately before using the Python-oriented
`trop`/doctor examples below for Go. Use the verified release's `trop-install.sh`
commands for Go maintenance, and `trop-bootstrap-go` for its next signed release.

On a managed installed host, each launcher verifies the active signed application
package and checks that it matches its own backend. The matching launcher reuses
configuration and runs `update` rather than setup. The other launcher refuses to
switch the installed backend; that needs a separate migration. `--config` imports
legacy Python configuration only. Existing system configuration without a
verified active Go release stops the Go launcher before installer execution;
inspect/recover partial state instead of rerunning setup. To stage another backend on an installed host,
use its launcher with `--fetch-only` and a separate `--dest` outside managed releases.

This requires both the updated launcher and a matching signed private release;
downloading the launcher alone does not publish Go releases or qualify ARM64,
backup/restore or client interoperability. See the
[backend guide](https://github.com/defencebay/trop-infra/blob/master/docs/standalone-backends.md)
for qualification and migration limits.

```text
./trop-bootstrap                        public launcher, before install
/opt/trop/releases/<release>/           verified bundle after download
/etc/trop/zarf-config.yaml              private config after setup
/usr/local/bin/trop, trop-doctor        during deploy if INSTALL_OPERATOR_TOOLS=true
/opt/trop/current, trop-install         after a successful health gate
```

`trop` is optional, never a bootstrap prerequisite. Its presence during deploy does not prove the final health gate passed. On an older host, check `trop --help` and `trop-doctor version`; r70 bundles doctor 0.4.5 with `--release` and `config apply`.

## Upgrade

![Upgrade terminal demo](docs/media/upgrade.gif)

```bash
trop health
trop upgrade
readlink -f /opt/trop/current
trop health
```

The guided command fetches the launcher, prompts for the token and lists stable releases. It reuses `/etc/trop`. For an older helper, download `./trop-bootstrap` as above and run it on the installed host. For a specific tag: `./trop-bootstrap --release rNN-YYYYMMDD` or, on a newer helper, `trop upgrade --release rNN-YYYYMMDD`.

## Apply config

![Config apply terminal demo](docs/media/config-apply.gif)

```bash
sudoedit /etc/trop/zarf-config.yaml
trop config apply
trop health
```

For SOPS installations, edit `/etc/trop/zarf-config.enc.yaml` with the site's key workflow. `config apply` performs the rollout.

## Use your own enrollment certificate

Requires a signed platform release with custom enrollment TLS support;
updating the public launcher alone does not add it.

In advanced setup, select operator-provided Enrollment TLS and supply a fullchain
PEM plus unencrypted private key for `TROP_SERVER_HOSTNAME`. Setup saves
`ENROLLMENT_TLS_MODE=custom`, `ENROLLMENT_TLS_CERT_PATH` and
`ENROLLMENT_TLS_KEY_PATH` under `package.deploy.set`, using absolute host paths.

Keep PEMs outside `/etc/trop` and `/opt/trop` (for example, `/etc/trop-tls`),
restrict the key to its operator/root (normally mode 0600), and back them up
separately. SOPS config encryption does not protect external PEM files.
After external renewal, replace the files and run `trop config apply`, then
`trop health`. Do not rerun setup: it regenerates installation secrets.
Clients need DNS and TCP 8446; private CA certificates require explicit trust
on clients and the operator host.

## Change CPU and memory resources

With a signed platform release that supports per-service resources, edit
`/etc/trop/resources.yaml`, then run `trop config apply` and `trop health`.
The installer reuses the file during upgrades. See the
[CPU/RAM configuration guide](docs/resources.md) for an example, every service key,
and how to check the resulting settings. Older releases, including r81, do not
support this file; downloading a newer public launcher alone does not add support.

## Restart

![Restart terminal demo](docs/media/restart.gif)

```bash
trop restart-all
trop health
```

`restart-all` restarts local k3s and waits for workloads. For a host reboot: `sudo reboot`.

## Debug and advanced

```bash
trop status
trop health
trop-doctor failing-pods
trop-doctor debug-bundle
sudo cat /opt/trop/operation-state
```

[Operator examples](docs/operator-examples.md) has manual deploy, resume, automation and custom `--dest` commands. The default managed bundle path is `/opt/trop/releases/<release>`; `/opt/trop/current` selects the healthy release. A custom `--dest` is a download/checkpoint directory, not a relocation of the managed install. Application data lives in k3s volumes. Keep the active bundle; upgrades are not data rollbacks.

Animations are illustrative. Regenerate with `python3 scripts/render-terminal-demos.py` after installing Pillow.

## Optional external log collection

The signed platform release includes `external-observability` and a pinned Alloy
image for its architecture. Bootstrap fetches and verifies the complete platform
package as usual; the component requires no separate download or bootstrap flag.

The private installer asks for explicit consent to send TROP namespace logs to a
central HTTPS endpoint. This defaults to **false** in every installation profile
and when importing a configuration that has no observability flag. Opt-in needs
an installation ID, an approved `/loki/api/v1/push` URL, and an existing
namespace-local Secret with `username` and `password`. Credentials are not part
of the public bootstrap token or the installer review.

For a fresh host, install with the default disabled state first, provision the
Secret, then set these keys under `package.deploy.set` in the protected deployment
configuration and run `trop config apply`. Use the installation ID and endpoint
provided by your operator; the values below are placeholders:

```yaml
ENABLE_EXTERNAL_OBSERVABILITY: "true"
EXTERNAL_OBSERVABILITY_INSTALLATION_ID: "installation-id"
EXTERNAL_OBSERVABILITY_LOKI_ENDPOINT: "https://logs.example.com/loki/api/v1/push"
EXTERNAL_OBSERVABILITY_CREDENTIALS_SECRET: "external-observability-credentials"
```

Normal verified upgrades preserve the choice. Set the flag to `false` and apply
the config to remove the collector. Doctor v0.5.0 adds `trop observability status`
which checks local Alloy health and log-send counters over 10 seconds without
reading credentials or creating pods. `trop observability test` is an alias.
No new sends may simply mean applications are quiet. The tools version is pinned
by the private platform release, so fetching an older release does not add this
feature.
