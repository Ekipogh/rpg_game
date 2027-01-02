# Local Ubuntu deployment guide

The deployment target is **Ubuntu 26.04, Python 3.14**, with an existing TeamCity
agent. The build and deployment configurations use the same marked agent host,
so downloaded wheels match the target architecture and operating system.

Ubuntu 26.04 supplies [Python 3.14](https://packages.ubuntu.com/resolute/python3).
Build new release artifacts on the Ubuntu 26.04 agent after upgrading the host;
Python 3.12 artifacts and old virtualenvs are not compatible with this deployment
target. Preserve database backups and rebuild any older revision you need to
restore using Python 3.14 rather than reusing its old virtualenv.

## First-time machine setup

Commit and push these deployment changes before building: release packaging uses
`git archive HEAD` and deliberately excludes uncommitted files.

The default Nginx template is `deployment/nginx.conf.template`. To customize it,
copy it to `deployment/nginx-config` and edit that file. Both templates must keep
the `${RPG_HTTP_PORT}` listener and `${RPG_APP_PORT}` upstream placeholders;
setup replaces only those placeholders, preserving Nginx variables such as
`$http_host` and `$scheme`. Existing custom configurations with hardcoded ports
must be updated to use the placeholders.

On the Ubuntu machine, check out the repository and run:

```bash
sudo bash deployment/setup-ubuntu.sh teamcity 192.0.2.50
```

Optional third and fourth arguments select the public Nginx port and the internal
Gunicorn port, respectively:

```bash
sudo bash deployment/setup-ubuntu.sh teamcity 192.0.2.50 9090 12000
```

Defaults on a new installation are 8080 and 8000. On subsequent runs omitted
arguments preserve the saved values in `/etc/rpg_game/environment`. Ports must
differ; the public port is 1-65535 and the unprivileged Gunicorn port is
1024-65535. Use decimal integers without leading zeros.

Replace `teamcity` with the Linux account that actually runs your TeamCity agent.
Replace the IP with the address or hostname you will use to open the game. Supply
no URL scheme or port. The account must already exist and must be separate from
root and the application account. If the agent is not installed yet, install and
authorize it with your TeamCity server first. Setup does not install a TeamCity
server, agent, or Java runtime.

The setup script installs Python/venv, Git, curl, Nginx, sudo, and util-linux. It
creates the application account, generates a random Django secret, installs a
root-owned deployment helper, enables three systemd services, and configures
Nginx on the configured public port. It starts/reloads Nginx but leaves application services alone
until the first deployment. Existing environment and game data are preserved on
reruns. Existing service definitions and the RPG Nginx site are replaced; back up
any custom versions before rerunning setup. The selected backend port must be
available for Gunicorn and the selected public port for this Nginx site.

The resulting layout is:

```text
/opt/rpg_game/releases/<timestamp>/   code, virtualenv, wheels, staticfiles
/opt/rpg_game/current                symlink to the active release
/var/lib/rpg_game/                   SQLite database and daemon state
/etc/rpg_game/environment            shared environment and secret
/var/backups/rpg_game/<timestamp>/    data snapshot and previous release pointer
/usr/local/sbin/rpg-game-deploy       restricted deployment entry point
/usr/local/lib/rpg_game/deploy.py     root-owned deployment implementation
```

Setup prints the game URL using the selected public port, for example
`http://192.0.2.50:9090/`. Setup does not change the firewall. If UFW is enabled,
allow the configured public port only from your
trusted LAN as appropriate. For HTTPS, use the TLS setup below.

## HTTPS with an existing certificate

Install a certificate and private key on the server, then run setup from the
updated checkout. For example (replace the agent account and game hostname):

```bash
sudo bash deployment/setup-ubuntu.sh teamcity rpg.example.test 80 8000 /etc/nginx/ssl/rpg.example.test.crt /etc/nginx/ssl/rpg.example.test.key
```

The certificate must cover `rpg.example.test` in its Subject Alternative Names;
its filename does not establish coverage. Clients must trust its issuing CA.
Setup uses `nginx-https.conf.template`, redirects HTTP to HTTPS on port 443,
serves static/media over TLS, and proxies to loopback Gunicorn. The optional
seventh argument changes the HTTPS port; redirects include that port.
Certificates are supplied by you; setup does not issue or renew them.
Keep the private key readable only by root and reload Nginx after renewal.

TLS paths and the HTTPS port are saved in `/etc/rpg_game/environment` and reused
when omitted on later setup runs. Custom `deployment/nginx-config` still takes
precedence and must include the TLS certificate/key and HTTPS port placeholders
when TLS is enabled. Substitution also supports `${RPG_GAME_HOST}` and
`${RPG_HTTPS_AUTHORITY}`; Nginx request variables are preserved.
Existing HTTP installs retain their saved HTTP port unless you explicitly pass 80.
Ensure `DJANGO_ALLOWED_HOSTS` includes the game hostname on existing installs.

Deploy the updated application and restart `rpg_game` if it is already running.
Setup sets `DJANGO_HTTPS=True`, which enables secure session/CSRF cookies and
trusts the HTTPS header overwritten by Nginx, following
[Django's proxy settings](https://docs.djangoproject.com/en/5.2/ref/settings/#secure-proxy-ssl-header).
Gunicorn must remain loopback-only. Public redirects happen in Nginx so deployment
readiness continues to work over loopback HTTP. Local development remains HTTP.
Allow the HTTP and HTTPS ports through your firewall as appropriate.

Verify on the server and in a browser:

```bash
sudo nginx -t
curl -I http://rpg.example.test/health/
curl --fail --cacert /path/to/issuing-ca.crt https://rpg.example.test/health/
```

Check the redirect Location, login, admin and game actions over HTTPS. For a
publicly trusted certificate, omit `--cacert`. Other services may share port 80/443
with distinct `server_name` values.

## TeamCity configuration

1. In the target agent's custom configuration parameters, add
   `rpg.deploy.target=local-ubuntu`. Alternatively put that line in the agent's
   `conf/buildAgent.properties` and restart the agent. Mark only the intended
   Ubuntu host with this value.
2. Manage the configurations in the TeamCity UI with synchronization disabled
   under **Versioned Settings**. Both configurations require
   `teamcity.agent.jvm.os.name=Linux` and `rpg.deploy.target=local-ubuntu`.
3. Configure **Build and test release** with a clean checkout of the Git VCS
   root on the default branch (`main`). Its Command Line step runs
   `bash deployment/build-release.sh`, and its artifact rule publishes
   `dist/rpg-game.tar.gz`.
4. Configure **Deploy game to local Ubuntu** as a deployment with a
   one-build concurrency limit and no VCS checkout. Add a snapshot dependency
   on **Build and test release** that fails to start on dependency failure and
   cancels on dependency cancellation. Add an artifact dependency from the
   same chain with `rpg-game.tar.gz => incoming` and destination cleanup.
   Its Command Line step runs
   `sudo -n /usr/local/sbin/rpg-game-deploy --artifact "%teamcity.build.checkoutDir%/incoming/rpg-game.tar.gz"`.
5. Keep the deployment VCS trigger disabled. To release, run **Deploy game to
   local Ubuntu** manually and verify the site and logs. TeamCity runs or reuses
   the matching successful release build and deploys its tested artifact.

The build creates a clean venv, installs production dependencies, runs Django
checks/migration-drift detection and tests plus deployment-helper tests, freezes
resolved versions, downloads their wheels, and publishes `rpg-game.tar.gz`.
Builds need access to the Python package index. Deployment installs those exact
resolved packages from the artifact with `--no-index`; it does not resolve new
versions or need package-index access. Direct dependencies are pinned in
`requirements.txt` and `requirements-production.txt` so local development, CI,
and production use the same framework versions. Transitive dependencies are
resolved at build time; every artifact records and retains its tested versions.
When upgrading dependencies, generate and commit any required migrations before
building. In particular, django-polymorphic 4.9+ removes the older explicit
base-manager options, recorded in item migration 0018. Gunicorn is explicitly
included in `requirements-production.txt`.

The TeamCity deployment configuration permits one running deployment; the helper
also takes a host-level file lock to block overlapping manual/CI deployments.
Do not run untrusted pull-request builds on an agent authorized to deploy: that
agent can install application code that can access the game's data and secret.
The sudo rule grants access to the fixed helper, not arbitrary root shell or
systemctl commands. Application installation and management commands run as the
unprivileged `rpg-game` user.

## Deployment sequence

The helper copies the artifact into root-only staging, rejects unsafe archive
paths/links/devices and incompatible Python/architecture manifests, and creates a
new release. It prepares the venv, checks dependencies/application configuration,
and collects static files before stopping the existing game.

It then stops web, battle, and healing services, copies persistent data to a
protected backup, runs migrations, switches `current`, and starts all three
services. On a new database only, it creates starter hero classes and battle
content. Existing installations retain customized classes and encounter content.

Deployment succeeds only when `/health/` responds with the expected Git revision
and all three services are active after a short startup interval. The endpoint
also performs a database query. This checks startup/readiness, not a full gameplay
session. A failed deployment returns nonzero to TeamCity.

If deployment fails during preparation, the running release is left alone. If it
fails after service shutdown, services remain stopped and a backup/recovery
instruction is printed. The helper does not start old code against a database
whose migrations may have partially changed. Keep all other database writers
stopped during deployment; only the three supplied services are managed.

## Bring an existing database across

Do this **before the first deployment**, otherwise a new empty game is initialized.
Stop the old web service and every old daemon/scheduled task that writes to the
old database. Keep a separate backup of that installation. Then, for example:

```bash
sudo systemctl stop rpg_game rpg_game-battle rpg_game-healing
sudo python3.14 - <<'PY'
import sqlite3
with sqlite3.connect('/var/www/rpg_game/db.sqlite3') as source:
    with sqlite3.connect('/var/lib/rpg_game/db.sqlite3') as destination:
        source.backup(destination)
PY
sudo chown rpg-game:rpg-game /var/lib/rpg_game/db.sqlite3
sudo chmod 640 /var/lib/rpg_game/db.sqlite3
```

Use your actual old path and verify it exists first: SQLite creates a database if
the path is missing. Copy existing `healing_state.json`, `daemon_commands.json`,
and `daemon_status.json` into `/var/lib/rpg_game/` if present, with ownership
`rpg-game:rpg-game` and mode 0640. Copy any other persistent data you maintain.
Review `/etc/rpg_game/environment`; preserve the old Django secret if existing
sessions need to survive. Do not keep old daemons pointed at the imported data.

## Environment and application administration

Edit `/etc/rpg_game/environment` as root. Settings consume:

| Variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | Stable generated secret; preserve during normal releases. |
| `DJANGO_DEBUG` | Setup sets `False`. |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hostnames/IPs, including localhost and 127.0.0.1 for readiness checks. Do not include ports or URL schemes. |
| `RPG_DATA_DIR` | Database and daemon-state directory; setup uses `/var/lib/rpg_game`. Defaults to the project directory for existing development workflows. |
| `RPG_HTTP_PORT` | Nginx's public port; new installations default to 8080. Set through setup to regenerate the Nginx configuration. |
| `DJANGO_HTTPS` | Enable trusted proxy HTTPS detection and secure cookies; setup sets this when TLS certificates are supplied. |
| `RPG_HTTPS_PORT` | TLS listener, defaults to 443. |
| `RPG_SSL_CERTIFICATE` / `RPG_SSL_KEY` | Absolute server-side TLS file paths, supplied as setup arguments 5 and 6. |
| `RPG_APP_PORT` | Gunicorn's loopback port and the deployment readiness-check port; new installations default to 8000. Set through setup to update Nginx's upstream too. |

The file is read by systemd and Bash, so use Bash-compatible `KEY=value` syntax
and quote values containing shell metacharacters. `.env` is not loaded
implicitly; `DATABASE_URL` is not used. After changing runtime environment values,
restart all application services. Changing only this file does not require
`daemon-reload`; changing unit files does.

To change ports on an existing installation, rerun setup with the desired ports,
then restart the web service (or deploy a release):

```bash
sudo bash deployment/setup-ubuntu.sh teamcity 192.0.2.50 9090 12000
sudo systemctl restart rpg_game
```

Setup regenerates/reloads Nginx and updates the shared environment; it does not
restart Gunicorn itself. A brief interruption can occur until that restart.
Editing port values in the environment file alone does not regenerate Nginx.
Use literal numeric values for ports; shell variable expressions are unsupported.

To create the first administrator after deployment:

```bash
sudo -u rpg-game bash -c 'set -a; source /etc/rpg_game/environment; set +a; cd /opt/rpg_game/current; exec .venv/bin/python manage.py createsuperuser'
```

Use the same wrapper for other management commands such as `check --deploy` and
`showmigrations`. Review deployment warnings against your exposure/TLS plan. See
[battle daemon operations](battle_daemon.md) for encounter configuration and
paused-fight recovery. The supplied healing service runs passive recovery.

## Verification and logs

```bash
sudo systemctl status rpg_game rpg_game-battle rpg_game-healing --no-pager
sudo journalctl -u rpg_game -u rpg_game-battle -u rpg_game-healing -n 100 --no-pager
sudo bash -c 'source /etc/rpg_game/environment; curl --fail "http://127.0.0.1:${RPG_APP_PORT}/health/"'
sudo bash -c 'source /etc/rpg_game/environment; curl --fail "http://192.0.2.50:${RPG_HTTP_PORT}/health/"'
cat /opt/rpg_game/current/RELEASE.json
```

Verify styles/images in the browser, log into admin, select/create a hero, and
confirm a battle advances. Nginx serves `/static/` from the active release's
`staticfiles`; Gunicorn only listens on loopback. No public media upload route is
configured by this setup.

## Manual build/deploy and updating deployment tools

From a committed checkout on the configured Ubuntu machine:

```bash
bash deployment/build-release.sh
sudo -n /usr/local/sbin/rpg-game-deploy --artifact "$PWD/dist/rpg-game.tar.gz"
```

Application releases do not overwrite the privileged helper or systemd units.
When changing deployment infrastructure, rerun `setup-ubuntu.sh` from a reviewed
checkout with sudo, then deploy the application. Setup preserves the environment
file, so a different hostname argument on a later run does not update existing
allowed hosts; edit the environment explicitly.

## Recovery and retention

On a failure after a successful previous release, deployment prints:

```bash
sudo rpg-game-deploy --restore 20261108T120000123456Z
```

Use the actual backup ID from the log. Restore stops the services, backs up the
current data again, restores the chosen data snapshot, switches to the recorded
previous release, and verifies startup. **Writes since the selected backup are
reverted.** Run restores only after deciding to discard those later writes.
A first-install backup has no previous release; fix the error and redeploy. If a
partially initialized database needs fresh starter content, run the documented
setup management commands explicitly after fixing migrations.

Environment secrets are not part of deployment snapshots. Back up
`/etc/rpg_game/` separately and keep the corresponding secret available. Releases
and backups are retained until an operator removes them; monitor disk space.
Do not delete the active release or releases referenced by backups you intend to
restore. Restore assumes the original operating system/Python 3.14 remains
compatible with the retained virtualenv.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| No compatible TeamCity agent | Check the custom `rpg.deploy.target` value and Linux agent requirement. |
| Sudo asks for a password/fails | Verify setup used the actual agent account and `/etc/sudoers.d/rpg-game-deploy` exists. |
| Wrong architecture or Python | Build on the marked Ubuntu 26.04/Python 3.14 host. |
| Artifact build ignores edits | Commit/push them: packaging intentionally uses `HEAD`. |
| HTTP 400 | Add the requested hostname/IP to `DJANGO_ALLOWED_HOSTS` and restart services. |
| Readiness fails | Inspect all three journals, conflicts on the saved `RPG_APP_PORT`, migrations, and the release revision. |
| Static files fail | Check Nginx configuration, collectstatic output, and read permissions under the active release. |
| SQLite locked/read-only | Stop stale writers and check data-directory ownership; do not delete SQLite journals to clear a lock. |
| First deploy fails on database | Check imported database permissions and migration compatibility; inspect the preserved snapshot. |

## Validation limits

Local automated checks cover Django behavior, archive rejection, data backup,
migration-failure shutdown, first-install seeding, and restoring a matching code
and database pair. Shell syntax is checked separately. Ubuntu package installation,
systemd/Nginx execution, offline wheel installation, and TeamCity DSL import must
still be verified on the actual Ubuntu machine; they cannot be exercised by the
Windows test run. Automatic deployment stays disabled until that supervised run.

TeamCity's dependency model is described in the official
[artifact dependency documentation](https://www.jetbrains.com/help/teamcity/artifact-dependencies.html).
