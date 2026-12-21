Steps Overview (TOC)
====================


> [!NOTE]
> This is the default, stop-everything flow. Hosts that have run `make bg-init` deploy instead with near-zero downtime: see [Blue/Green deployment](Blue-Green-Deployment). `make prod` refuses to run on those hosts (it would delete the database volume).
1. [Preparation](#preparation)
1. [Backup](#backup)
1. [New Deployment](#new-deployment)

## Preparation

### As early as possible

Preferably, this should be done on the previous day(s). Tasks marked with a tick may be skipped safely.

- [x] If there were changes to models. On parkour-dev, `make update-fixtures`. Then, stage and commit anything needed.
  - Formatting will be done by pre-commit hook. (Differences like the JSON values that are lists spanning multiple lines can be staged to commit.)
---

> [!NOTE]
> We have two VMs. First, production (hostname: `parkour`), and secondly, a staging environment (hostname: `parkour-dev`). In both cases, the directory that holds the repo is `~/parkour2` <!--if you were to use a different folder name some makefile rules could be broken-->.
>
> **Server git note:** The `git` on the VMs is too old for `git -C`. Use `git --git-dir=... --work-tree=...` or `cd` first.
>
> **Rollback images:** `docker compose build` re-tags `:latest`, leaving the currently running image untagged. A later `docker system prune -a -f` would delete it, breaking a quick rollback. If you need a rollback path, tag the old image before pruning: `docker tag parkour2-parkour2-django:latest parkour2-parkour2-django:prev-26.10.05` (and similarly for vite). The guide below runs `docker system prune -a -f` at the very end; skip it if you want to keep the old images.

## Backup

In order to minimize downtime, we can build the new images while going through the backup process. So, `ssh` into production VM and run:

```
# build the new images
mkdir -p ~/upgrade
cd ~/upgrade                                                                                            
git clone --depth=1 --branch 26.11.26 https://github.com/maxplanck-ie/parkour2
cd parkour2

# OPTIONAL: check free disk space before build (the build added ~22G in 2026-11-26)
df -h / | tail -1

# Tag current :latest for rollback (do this BEFORE docker compose build)
docker tag parkour2-parkour2-django:latest parkour2-parkour2-django:prev-$(git --git-dir="$HOME/parkour2/.git" --work-tree="$HOME/parkour2" describe --tags --abbrev=0)
# repeat for other services if needed: parkour2-parkour2-vite, parkour2-parkour2-nginx, etc.

docker compose build
```

> [!NOTE]
> Pin the clone to the **release tag** (`--branch 26.11.26`), not the `develop` branch head. The tag is pushed in Preparation step 7.

Leave that running. On another shell, `ssh` into production again, and then:

```
make --directory ~/parkour2 sweep

# The following two commands are idempotent: if ~/pk2_old was already removed, they safely no-op.
# `ls -ld` returns "No such file or directory" (exit 2) instead of showing a real directory.
# `rm -rf` on a non-existent path succeeds.
ls -ld ~/pk2_old/media 2>/dev/null || true   # MUST start with "l" (symlink to /root/pk2media). If "d": STOP, see warning below.
rm -rf ~/pk2_old

date >> ~/last.txt
docker ps >> ~/last.txt
git --git-dir="$HOME/parkour2/.git" --work-tree="$HOME/parkour2" log | head -1 >> ~/last.txt
```

> [!WARNING]
> **Media must never live inside a release folder.** Uploads live in `/root/pk2media`; every release folder only holds a `media` *symlink* to it. `rm -rf ~/pk2_old` removes a symlink without following it, so the uploads survive. But if `~/pk2_old/media` is a real directory (`ls -ld` shows `d`), that `rm -rf` destroys every upload in it. That happens when the `ln -s /root/pk2media ~/parkour2/media` step of **New Deployment** is skipped: `make prod` only prints a warning and creates an empty local `./media`, and the app then silently stores uploads in the release folder. Never put a trailing slash on it (`~/pk2_old/media/`), and never `rm -rf` anything under `/root/pk2media`.

Meanwhile, go into your development/ staging VM (e.g. `parkour-dev`) and start the app that's a mirror (code and data) of production:

```
ssh root@parkour-dev
cd parkour2
make down
git pull --ff-only   # fast-forward only; if it refuses, STOP and investigate
# Pick the PREVIOUS release tag (lexical sort + version sort, not `tail -2 | head -1`):
PREV_TAG=$(git tag | sort -V | tail -2 | head -1)
echo "Checking out previous release: $PREV_TAG"
git checkout "$PREV_TAG"   # e.g. 26.10.05
make import-pgdb dev db-migras
docker exec parkour2-django python manage.py check
```

> [!NOTE]
> `git tag | tail -2 | head -1` sorts lexically and breaks once the new tag (e.g. `26.11.26`) is fetched. Use `git tag | sort -V | tail -2 | head -1` instead.
>
> `import-pgdb` runs `make save-postgres` on **production** as a side effect (it SSHes to `parkour` and creates a fresh dump there, repointing `latest.sqldump`). This is expected and authorized; it only adds a file and the app keeps running.

Open this app in a browser tab, navigate submodules (Library Preparation, Index Generator, Pooling, Load Flowcells, etc.); and confirm that all numbers look the same as production. We'll come back to this mirror to check everything is good, once we finish the whole process...


> [!IMPORTANT]
> **Give a heads-up to both Bioinformatics and Sequencing Facility now** — you're about to stop production. Only send this notice at this point (not during the build), because `docker compose build` takes a long time and there's no need to warn users until you're actually pulling the plug.


```
docker exec parkour2-rsnapshot rsnapshot halfy
make --directory ~/parkour2 save-postgres tar-old-migras
ls -l ~/parkour2/misc/latest.sqldump   # MUST point at a dump written a minute ago (name has today's date and time)
cd ~/parkour2; docker compose -f docker-compose.yml -f misc/nginx.yml -f misc/rsnapshot.yml stop; cd -
make --directory ~/parkour2 clean
mv ~/parkour2 ~/pk2_old
```

> [!IMPORTANT]
> `tar-old-migras` must run *here*, while the old release is still the one checked out: it packs the migrations that match the schema of the `.sqldump` written just before. The tarball and the dump are a matched pair; never re-run it later against a different checkout. The final block of **New Deployment** re-saves both together for the new release.

The `~/pk2_old` folder is for quick and easy restoration: you will simply need to come back to this folder, rename it, and run the corresponding `make` commands to re-deploy the service with the proper backup data that's in place.

> [!IMPORTANT]
> `latest.sqldump` is the dump that `db-migras` restores into the new, empty database. If `save-postgres` failed, the link still points at an older dump and the restore silently loses everything written since then.

> [!NOTE]
> If the production server carries a hotfix that was never committed to GitHub (e.g. the checked-out commit `5abec95` differs from the tag `26.10.05` at `073d4b6`), document the hotfix in the changelog or in a separate `HOTFIXES.md` file so it isn't lost on the next upgrade. Run `git --git-dir="$HOME/pk2_old/.git" --work-tree="$HOME/pk2_old" status --short` after the `mv`: anything it lists is **not** in the new release. On 2026-12-21, `parkour` ran `26.11.26` with uncommitted changes in `frontend/src/components/TabulatorTableFull.vue` and `frontend/src/utilities/utilityFunctions.js`.

## New Deployment

> [!WARNING]
> Only move to this section after the `docker compose build` has finished. Ideally, this was run in previous days and a new recent re-build would only take 2-3 minutes.

#### Install

```
mv ~/upgrade/parkour2 ~/
ln -s /parkour/backups ~/parkour2/misc/rsnapshot/backups
ln -s /root/pk2media ~/parkour2/media
```

Check that the media link points to the persistent directory, **before** running `make prod`:

```
readlink -f ~/parkour2/media   # MUST print /root/pk2media
```

> [!NOTE]
> Our rsnapshot backups go to `/parkour/backups`, for that matter we're using a symbolic link ;) Media files work the same way: `/root/pk2media` is the permanent, persistent-across-releases directory, and `~/parkour2/media` is just this release's symlink to it. rsnapshot backs up the whole `media` directory (see `backup /data/` in `misc/rsnapshot/config`), so every snapshot, e.g. `/parkour/backups/halfy.0/localhost/data/parkour2_media`, holds a full copy of the uploads. See [Backup & Restore](Backup-&-Restore) for the media safety rules.

#### Config & Go LIVE!

**Recommended:** Edit the file `misc/parkour.env.ignore` to update `INSTANCE_VERSION`. Else, having it empty, will have it set to current date when running `make prod` (and reset it on new deployments.)

```
cp ~/pk2_old/misc/parkour.env.ignore ~/parkour2/misc/
cp ~/pk2_old/misc/migras.tar.gz ~/parkour2/misc/
cp -av ~/pk2_old/misc/*.sqldump ~/parkour2/misc/
cp ~/pk2_old/misc/*.pem ~/parkour2/misc/
sync
make --directory ~/parkour2 prod clearpy
docker stop parkour2-nginx              # no traffic until the database is complete (see warning below)
make --directory ~/parkour2 db-migras
docker exec parkour2-django python manage.py migrate --check && echo "all migrations applied"
docker exec parkour2-django python manage.py check
docker start parkour2-nginx
```

> [!WARNING]
> **Keep nginx stopped until `db-migras` has finished.** `make prod` deletes the database volume and starts gunicorn *and* nginx on an empty database; `db-migras` only fills it afterwards. Any request in between gets a `500` (no `django_session` table yet), with a traceback in the logs. On 2026-11-26 the first `db-migras` stopped halfway (see the migration warning below), and while it was fixed by hand 16 requests got a `500` between 14:31 and 14:34 UTC (card #551). With nginx stopped, users get "connection refused" instead, which the heads-up has announced. The old command was `make prod clearpy prod db-migras`; its second `prod` never ran (make runs a goal only once), so dropping it changes nothing.
>
> **Expect a slow start.** `parkour` uses Docker's `vfs` storage driver: on 2026-11-26 it took about 8.5 minutes from creating the containers to starting postgres. That is downtime on top of `db-migras` (about 12 minutes that day, including the manual fix).

> [!IMPORTANT]
> Check that everything looks "normal" _(e.g. compare to our `parkour-dev` mirror.)_ Once everything checks, we're ready to move forward.

Also confirm the app serves media from the persistent directory and that no upload went missing:

```
readlink -f ~/parkour2/media                                  # /root/pk2media
find -L ~/parkour2/media -type f | wc -l                      # must equal the next line
find /root/pk2media -type f | wc -l
```

> [!WARNING]
> **`db-migras` and old migrations that build their SQL from live code.** `db-migras` replays the *previous* release's migrations (from `misc/migras.tar.gz`) on the empty database, restores the dump, then applies the new ones. Until the frozen-SQL fix (PR #448), ten migrations that rebuild the library and sample tables (`library` 0009, 0011, 0015, 0016, 0019; `sample` 0011, 0015, 0020, 0021, 0025) imported their SQL from `backend/common/sql.py`. During the replay those old files run with the **new** release's `sql.py`, which can name columns that the replay has not created yet. The replay then stops halfway with `column ... does not exist`.
>
> - **2026-11-26 (`26.10.05` → `26.11.26`):** the `26.10.05` tarball's `library/0015` and `sample/0020` also lacked the dependency on `request.0016_request_submitted_at`, and `db-migras` stopped with `column r.submitted_at does not exist`. It was fixed with `docker compose exec parkour2-django python manage.py migrate request` and a second `make --directory ~/parkour2 db-migras`.
> - **Next release (from `26.11.26`):** `26.11.26` added that dependency, but its `library` 0015/0016 and `sample` 0020/0021 still call the live `library_select_sql()` / `sample_select_sql()`. On `develop` these read the secondary-organism columns, which `library.0018` / `sample.0024` only add later in the replay. Without the fix, expect `db-migras` to stop with a missing-column error again. That comes from reading the code: it was not reproduced with the `26.11.26` tarball.
> - **With the fix:** each migration carries its own SQL, and a test fails if one imports `common.sql` again. For tarballs written before the fix, `put-old-migras` replaces every old migration file that imports `common.sql` with the new release's frozen copy, and prints one line per file (`put-old-migras: backend/... imports common.sql, using its frozen version from HEAD`). It also refuses to start while files under `backend/*/migrations/` have uncommitted changes, because the tarball would overwrite them. Before you deploy, check that the release has the fix: `grep -c 'using its frozen version' ~/parkour2/Makefile` must print `1`.
>
> **If `db-migras` still stops halfway:** leave nginx stopped. The traceback names the failing migration and the missing column. The `migrate request` workaround above only fixes the `r.submitted_at` case. Don't edit `django_migrations` by hand (an ad-hoc query on it failed with an SQL error on 2026-11-26). If it cannot be fixed within the announced window, go back to `~/pk2_old` (see [Backup & Restore](Backup-&-Restore)).

```
make --directory ~/parkour2 save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
docker system prune -a -f
```

> [!NOTE]
> The final `tar-old-migras` packs the **new tag's** migrations (the guide intends that the tarball and dump are a matched pair for the new release). The `docker system prune -a -f` deletes all unused images, including the untagged old `:latest` image. If you want to keep a rollback image, tag it first (see **Rollback images** note at the top).

## The End

Just a few last things that need to be taken care of...

- [ ] Edit the `Pre-release`, switch the checkboxes at bottom of that page, and make it the actual `Latest` release.
- [x] Update parkour-demo (at least once per year.)
- [x] If there was a new TLS certificate, check its expiration date and set a calendar reminder.
- [ ] `parkour-dev` VM is running on the previous release. Fix that:
      ```bash
      ssh root@parkour-dev
      cd parkour2
      make down
      git checkout -   # server git has no `git switch`; use `git checkout -`
      make dev-migras
      ```
      `dev-migras` uses the dev box's own tarball (which should match its code; on dev we keep the patched tarball).
- [ ] Develop new features, viel spaß 👍🏽