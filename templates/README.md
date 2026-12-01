# Installing Otix on Unraid

Two templates are published at <https://github.com/dksilv4/otix-releases/tree/main/templates> (source: `infra/templates/unraid/`, published with `scripts/ops/publish-templates.sh`):

| Template | Image | Purpose | Default port |
| --- | --- | --- | --- |
| `otix-stack.xml` | `ghcr.io/dksilv4/otix-stack` | Web UI + API (SQLite by default) | 3000 |
| `otix-node.xml` | `ghcr.io/dksilv4/otix-node` | Library/saves daemon (optional, can run on another machine) | 8090 |

Install `otix-stack` first. The node is optional.

> **Status:** the node install and pairing (section 4) was verified on a real Unraid 7.2 server with the image from GHCR (2026-12-01, pre-alpha image). The `otix-stack` template has not been verified on a server yet.

## 1. Add the template

Otix is not in Community Apps yet, so install the template by hand. The templates are published in the public repo [otix-releases](https://github.com/dksilv4/otix-releases/tree/main/templates). Open a terminal on the Unraid server and download it:

```sh
cd /boot/config/plugins/dockerMan/templates-user
wget https://raw.githubusercontent.com/dksilv4/otix-releases/main/templates/otix-stack.xml   # not published yet: only the node template is public for now
wget https://raw.githubusercontent.com/dksilv4/otix-releases/main/templates/otix-node.xml   # optional
```

Then in the web UI go to **Docker > Add Container**, open the **Template** drop-down and pick `otix-stack` under **User templates**.

## 2. Paths and ports (`otix-stack`)

| Setting | Container | Default | Notes |
| --- | --- | --- | --- |
| Web UI and API port | `3000/tcp` | `3000` | Change the host port if 3000 is taken. |
| Appdata | `/app/data` | `/mnt/user/appdata/otix` | SQLite database, uploads, secrets, initial admin password file. Back this up. |
| `TMDB_API_KEY` | env | empty | Optional, enables movie/TV metadata. |
| `DATABASE_URL` | env | SQLite in appdata | Set a PostgreSQL URL to use an external database. |
| `OTIX_BOOTSTRAP_ADMIN` / `OTIX_ADMIN_USERNAME` / `OTIX_ADMIN_PASSWORD` | env | `true` / `admin` / empty | See [first boot](#3-first-boot). |
| `OTIX_REGISTRATION` | env | `closed` | Who can create new accounts: `closed`, `invite` or `open`. An admin can change it later in Settings > Registration. See [SELF_HOSTED_SETUP.md](./SELF_HOSTED_SETUP.md#registration-and-invites). |
| `ALLOWED_HOSTS` | env | `*` | Restrict to your hostname behind a reverse proxy. |

Click **Apply**. The template sets a container health check against `/api/v1/health`.

## 3. First boot

On the first start Otix creates an `admin` user with a random password:

1. Open the container log (Docker tab, container icon, **Logs**). Find the box headed `OTIX INITIAL ADMIN CREATED`; it shows the username and password once.
2. Or read the file `/mnt/user/appdata/otix/initial-admin-password` (owner-only).
3. Open `http://<unraid-ip>:3000`, sign in as `admin`, and set a new password when asked. Nothing else works until you do, and the password file is deleted afterwards.

Registration is **closed** by default, so only that admin can sign in. Open it, or create invite codes, under **Settings > Registration**.

To pick the password yourself, set `OTIX_ADMIN_PASSWORD` before the first start (it must still be changed at first login). More detail: [SELF_HOSTED_SETUP.md](./SELF_HOSTED_SETUP.md).

## 4. Add the node (optional)

Template `otix-node`:

| Setting | Container | Default |
| --- | --- | --- |
| Port | `8090/tcp` | `8090` |
| Config and appdata | `/config` | `/mnt/user/appdata/otix-node` |
| Game library share | `/games` | `/mnt/user/games` |
| Movies, TV, Music (optional, read only) | `/movies`, `/shows`, `/music` | `/mnt/user/Media/Movies`, `/mnt/user/Media/TV`, `/mnt/user/Media/Music` |
| Cloud save backups | `/saves` | `/mnt/user/appdata/otix-node/saves` |
| Downloads (optional) | `/downloads` | `/mnt/user/downloads` |
| Emulators (optional) | `/emulators` | `/mnt/user/Emulators` |
| `OTIX_REGISTRY_URL` | env | `https://otix.app/api` |

Point the three media paths at your own shares (change the host paths in the template; set the mode to Read/Write only if you want Otix to organize files).

**Pairing (verified on Unraid 7.2 with the 0.1.0 node image, device-code flow).** Set `OTIX_REGISTRY_URL` to your Otix server API (`http://<unraid-ip>:3000/api` for a self-hosted stack, or leave the default for Otix Cloud). Start the container, open its log (Docker tab > container icon > **Logs**) and find the line `pairing code XXXXXXXX (enter it at ...; valid 600 s)`. Sign in to Otix, open **Settings > Nodes**, enter the code. Within a few seconds the node shows as online and sends signed heartbeats. The old Claim PIN (printed as `Claim PIN` in the same log, or in the node WebUI) still works; older node images need it before Otix can manage the node's library folders from the app (see Known issues). Pairing problems: [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#pairing-codes).

**Add the media folders.** In Otix open the node's library settings and add `/movies` (kind video), `/shows` (video) and `/music` (music). The node scans them, matches titles to the Otix catalog and syncs the file list to your account (it may take a minute). The container health check (`curl http://127.0.0.1:8090/health`) turns healthy about ten seconds after start.

`OTIX_PUBLIC_URL` and `OTIX_LOCAL_URL` are only needed when something outside the LAN must reach the node (`OTIX_LOCAL_URL` is the URL the app uses on your LAN, for example `http://<unraid-ip>:8090`). `PUID`, `PGID` and `UMASK` default to Unraid's `nobody:users` (99:100, 002).

### Private images and offline install

The `otix-node` image is public and pulls without a login. If pulling `otix-stack` is refused, that package is still private: log in once from the Unraid terminal with a GitHub token that has only `read:packages`: `echo <TOKEN> | docker login ghcr.io -u <github-user> --password-stdin` (details: [runbooks/ghcr-publish.md](./runbooks/ghcr-publish.md)). Without a registry you can copy the image from another machine instead: `docker save ghcr.io/dksilv4/otix-node:prealpha | ssh root@<unraid-ip> docker load`, then set the template Repository to `ghcr.io/dksilv4/otix-node:prealpha`.

### Known issues

- With the 0.1.0 node image, a node that was only paired with the code could not be managed from the app (list or change library folders) or streamed from; claiming it with the Claim PIN as well worked around this. Newer code signs the server's requests to code-paired nodes, so the PIN should no longer be needed once both the server and the node image are up to date. This has not been checked on a real Unraid server yet.
- The template points at shares named like the defaults above; adjust them or the container will create empty folders.

## 5. Updating

1. Docker tab, **Check for Updates**, then **apply update** on `otix-stack` (and `otix-node`). Unraid pulls the new `latest` image and recreates the container.
2. Your appdata is kept. Database migrations run automatically on start, and the initial admin step does nothing once an admin exists.
3. Before a major update, copy `/mnt/user/appdata/otix` somewhere safe.

## Troubleshooting

- **No password in the log:** an admin already exists, or the log rotated. Read `initial-admin-password` in appdata. If it is gone, see "If you lose the password" in [SELF_HOSTED_SETUP.md](./SELF_HOSTED_SETUP.md).
- **Container unhealthy:** `docker logs otix-stack`; the health check is `curl http://127.0.0.1:3000/api/v1/health`.
- **Node cannot reach the stack:** use the Unraid IP, not `localhost`, in `OTIX_REGISTRY_URL` when both run in bridge mode as separate Unraid containers.
