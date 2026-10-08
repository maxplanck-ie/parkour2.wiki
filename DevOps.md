> [!IMPORTANT]
> Is the production server unreachable? Follow this simple steps:

1. See `docker ps` and `docker compose logs -tf`...
1. Check if it's possible to either:
   - create a database back-up with `save-postgres`.
   - use `convert-backup` (if the container parkour2-rsnapshot was running, as it should.) Adjust volume in `convert-backup.yml` if you wanted any interval/ time different from the previous day at 00:00, `daily.0`. _(See `misc/rsnapshot/config/rsnapshot.conf` for details!)_
1. Confirm the database you're about to load is the desired one: `file misc/latest.sqldump`.
1. Restart everything `make prod load-backup`.
1. See that `parkour2-rsnapshot` container is running, create one snapshot: `docker exec parkour2-rsnapshot rsnapshot halfy`.

---

> [!NOTE]
> We are providing a `Makefile` with rules that wrap some of the common operations that admins and developers would need. Try `make -n <rule>` to see what's going to be run, and decide/ adjust accordingly.

* List most common available routines: `make help`.

* Instant back-up from running instance: `make save-postgres`. Media files are no longer a Docker volume shuttled by a `make` rule — they live as a plain directory on the host (`/root/pk2media` on the VMs, bind-mounted into the container as `./media`), so backing them up is just backing up a directory (`cp`/`rsync`/whatever host-level approach you use elsewhere). In practice you don't need to do this by hand at all: `misc/rsnapshot.yml` already covers it, since the `parkour2-rsnapshot` container has that same host directory mounted and includes it in its regular snapshots.

* Turning it off: `make down`. Or, without removing containers: `make stop`.

* Turning it on: `make prod`. Or, on staging VM (e.g. `parkour-test`): `make dev`. Or, on dev's laptop: `make dev-easy`.

* Instant SQL restoration to running instance: `make db`. Assuming there's a previous SQL back-up (`misc/*.sqldump` file.)

* Instant restoration of media files: no `make` rule needed anymore — since media is a plain host directory (`/root/pk2media`), restoring it is a matter of pointing `./media` at (or copying into) the desired backup copy of that directory, e.g. from the `parkour2-rsnapshot` container's snapshots.

> [!NOTE]
> We have two VMs. First, production (hostname: `parkour`), and secondly, a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`.

* Re-deploy locally with latest database snapshot: `make import-pgdb dev-easy db`.

* Re-deploy in staging VM with latest database snapshot: `make import-pgdb dev db`.

* To re-deploy in staging VM with latest database snapshot, while having updated code that entails new migrations, you'd run: `make import-pgdb dev db-migras`.
  * Basically, `db-migras` is a drop-in replacement for `db`. It requires `misc/migras.tar.gz`, that can be generated with `tar-old-migras` beforehand, on the code version that matches the production database schema (e.g. on your production VM; or via `git checkout <tag to version number>`).
  * When the code has new migrations compared to the production deployment and its database snapshot, we'll run `db-migras` which is an alias for `put-old-migras db put-new-migras`. The `put-old-migras` removes your migrations and puts in place the ones in `misc/migras.tar.gz`, so that the correct database schema is in place when loading the SQL dump. After that, the current migrations are restored and applied, thanks to `put-new-migras`.
  * The same chaining could be done for `load-fixtures` if because of reasons you were using JSON files instead of SQL dump: `put-old-migras load-fixtures put-new-migras`...

> [!WARNING]
> `db-migras` is only safe when replaying the old migrations still works against the **current** checkout. Some old migrations (`complete_library_data_*`, `complete_sample_data_*`) build their SQL at import time from `common/sql.py` of the checkout. If your branch changed that SQL (or a column it uses) relative to the release in `misc/migras.tar.gz`, `db-migras` aborts on an empty database with e.g. `ProgrammingError: column r.submitted_at does not exist`. Observed on 2026-10-08: staging on `develop` with the 26.10.05 tarball, because its `library/0015` and `sample/0020` lacked the dependency `("request", "0016_request_submitted_at")` that `develop` has.
>
> **Fix: patch the tarball on dev/staging only.** Unpack `misc/migras.tar.gz`, add the missing dependency to the affected migration(s) (copy the line from the same file on `develop`), and repack under the same file name. The staging VMs (`parkour-dev`, `parkour-test`) and the local checkout carry such a patched 26.10.05 tarball (only those two `dependencies` lines differ; originals in `/root/migras_orig/`). `import-pgdb` does not overwrite it, because `rsync -u` skips files that are newer on the receiver. Never patch the tarball on production: it must stay a verbatim `tar-old-migras` of the deployed release. After the next release, production's `tar-old-migras` includes the dependency, a new tarball arrives through `import-pgdb`, and the patch is no longer needed. Fallback when you cannot patch: `make dev db` (current migrations; fine as long as the dump's data fits the current schema). If a failed `db-migras` left old migrations in the tree, run `git checkout -- backend/*/migrations/` first.
>
> `make import-pgdb` is not read-only for production: it runs `save-postgres` on the production VM and rsyncs the new dump and the migrations tarball back. Do not run it casually, and never run `tar-old-migras` on production outside the release procedure ([Updating](Updating)): the tarball and the dump must stay a matched pair.
>
> `make load-postgres` (called by `db`) aborts on any `pg_restore` error other than the 4 known duplicate-key ones, see [Backup & Restore](Backup-&-Restore).