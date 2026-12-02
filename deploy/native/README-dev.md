# dev.hnst.marketing

A second copy of the site, beside the live one, for trying things without
touching hnst.marketing. Set up on 2 Dec 2026 to keep the pre-pivot site (dock,
app icons, packages and the earlier pages) reviewable.

|                  | Live (hnst.marketing)                         | Dev (dev.hnst.marketing)                              |
| ---------------- | --------------------------------------------- | ----------------------------------------------------- |
| Service          | `hnst-web` on :3100, plus `hnst-worker`       | `hnst-dev-web` on :3101, no worker                    |
| Code             | `/srv/hnst/current`, updated by `hnst-update` | `/srv/hnst-dev/current`, updated by `hnst-dev-update` |
| Settings         | `/etc/hnst/hnst.env`                          | `/etc/hnst/hnst-dev.env`                              |
| Database         | `hnst`                                        | `hnst_dev`                                            |
| Uploads and wall | `/srv/media`, `/srv/hnst/wall`                | `/srv/media-dev`, `/srv/hnst-dev/wall`                |
| GoHighLevel      | Connected                                     | None: forms save on dev and go nowhere                |
| Search engines   | Indexed                                       | `X-Robots-Tag: noindex, nofollow`                     |

## Updating dev

```sh
sudo hnst-dev-update          # origin/main
sudo hnst-dev-update <ref>    # a branch, tag or commit
```

It refuses to run if `hnst-dev.env` points at any database but `hnst_dev` or has
`GHL_` settings. It shares the build folder with `hnst-update`, so the two wait
for each other. Live updates never change dev, and dev updates never change live.

## Setting it up again

1. `hnst-dev.env`: a copy of `hnst.env` with `NEXT_PUBLIC_BASE_URL` set to
   `https://dev.hnst.marketing`, `DATABASE_URL` ending in `/hnst_dev`,
   `MEDIA_DIR=/srv/media-dev/uploads` (readable by nginx, like `/srv/media`), `WALL_MEDIA_DIR=/srv/hnst-dev/wall`,
   and every `GHL_` line removed. Owner root, group hnst, mode 640.
2. The database: `createdb -O hnst hnst_dev`, then `pg_restore --no-owner
   --no-privileges` a dump from `/srv/hnst/backups` into it as hnst.
3. `install -m 755 hnst-dev-update /usr/local/bin/`; install
   `hnst-dev-web.service` in `/etc/systemd/system/`, `daemon-reload`, enable.
4. `sudo hnst-dev-update`, then point the dev server block at :3101
   (`nginx-hnst.conf`), `nginx -t`, reload.
