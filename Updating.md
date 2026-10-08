Steps Overview (TOC)
====================

1. [Preparation](#preparation)
1. [Backup](#backup)
1. [New Deployment](#new-deployment)

## Preparation

### As early as possible

Preferably, this should be done on the previous day(s). Tasks marked with a tick may be skipped safely.

- [ ] Give a heads-up to both Bioinformatics and Sequencing Facility that you're about to do this.
- [x] If there were changes to models. On parkour-dev, `make update-fixtures`. Then, stage and commit anything needed.
  - Formatting will be done by pre-commit hook. (Differences like the JSON values that are lists spanning multiple lines can be staged to commit.)
- [x] If there was a new TLS certificate issued, replace `misc/cert.pem` with it.
  - Permissions on these files were never an issue, but it's an insidious error if it ever happens. Furthermore, in our case, both key and chain usually stay the same. If that's not the case, check the file `misc/key.pem` with your `cat` 🐱 
- [x] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
- [ ] Proofread [updated `CHANGELOG.md` file contents](https://github.com/maxplanck-ie/parkour2/blob/develop/CHANGELOG.md), it should reflect the most relevant PRs.
- [ ] `git tag yy.mm.dd && git push --tags`
- [ ] Make a pre-release on GitHub, with date/ version number as title and changelog contents as description.

---

> [!NOTE]
> We have two VMs. First, production (hostname: `parkour`), and secondly, a staging environment (hostname: `parkour-dev`). In both cases, the directory that holds the repo is `~/parkour2` <!--if you were to use a different folder name some makefile rules could be broken-->.

## Backup

In order to minimize downtime, we can build the new images while going through the backup process. So, `ssh` into production VM and run:

```
# build the new images
mkdir -p ~/upgrade
cd ~/upgrade                                                                                            
git clone --depth=1 https://github.com/maxplanck-ie/parkour2
cd parkour2
docker compose build

```

Leave that running. On another shell, `ssh` into production again, and then:

```
make --directory ~/parkour2 sweep
ls -ld ~/pk2_old/media   # MUST start with "l" (symlink to /root/pk2media). If it starts with "d": STOP, read the warning below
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
git pull
git checkout $(git tag | tail -2 | head -1)  # previous release
make import-pgdb dev db-migras
docker exec parkour2-django python manage.py check

```

> [!NOTE]
> `db-migras` has a failure mode on releases that change the SQL behind the `complete_*_data` views, see the warning under **Config & Go LIVE!** below.

Open this app in a browser tab, navigate submodules (Library Preparation, Index Generator, Pooling, Load Flowcells, etc.); and confirm that all numbers look the same as production. We'll come back to this mirror to check everything is good, once we finish the whole process...

Now, take some last backup measures, and turn everything off:

```
docker exec parkour2-rsnapshot rsnapshot halfy
make --directory ~/parkour2 save-postgres tar-old-migras
cd ~/parkour2; docker-compose -f docker-compose.yml -f misc/nginx.yml -f misc/rsnapshot.yml stop; cd -
make --directory ~/parkour2 clean
mv ~/parkour2 ~/pk2_old

```

> [!IMPORTANT]
> `tar-old-migras` must run *here*, while the old release is still the one checked out: it packs the migrations that match the schema of the `.sqldump` written just before. The tarball and the dump are a matched pair; never re-run it later against a different checkout. The final block of **New Deployment** re-saves both together for the new release.

The `~/pk2_old` folder is for quick and easy restoration, you will simply need to come back to this folder, rename it, and run the corresponding `make` commands to re-deploy the service with the proper backup data that's in place.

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
> Our rsnapshot backups go to `/parkour/backups`, for that matter we're using a symbolic link ;) Media files work the same way: `/root/pk2media` is the permanent, persistent-across-releases directory, and `~/parkour2/media` is just this release's symlink to it. rsnapshot backs up the whole `media` directory (see `backup /data/` in `misc/rsnapshot/config`), so every snapshot, e.g. `/parkour/backups/halfy.0/localhost/data/parkour2_media`, holds a full copy of the uploads. Check with `findmnt -T /parkour/backups` that it is a volume separate from `/`: on 2026-10-08 it was a plain directory on the same root filesystem as `/root/pk2media`, so the snapshots guard against deletion and corruption but not against loss of that disk.

#### Config & Go LIVE!

**Recommended:** Edit the file `misc/parkour.env.ignore` to update `INSTANCE_VERSION`. Else, having it empty, will have it set to current date when running `make prod` (and reset it on new deployments.)

```
cp ~/pk2_old/misc/parkour.env.ignore ~/parkour2/misc/
cp ~/pk2_old/misc/migras.tar.gz ~/parkour2/misc/
cp -av ~/pk2_old/misc/*.sqldump ~/parkour2/misc/
cp ~/pk2_old/misc/*.pem ~/parkour2/misc/
sync
make --directory ~/parkour2 prod clearpy prod db-migras
```

> [!WARNING]
> `db-migras` replays the **old** release's migrations (from `migras.tar.gz`) and then applies the new ones. Some old migrations (`library` `complete_library_data_*`, `sample` `complete_sample_data_*`) build their SQL at import time from the **new** checkout's `common/sql.py`. If a release changes that SQL, replaying the old migrations fails with e.g. `ProgrammingError: column r.submitted_at does not exist` (seen with the 26.10.05 tarball on an empty database). The command stops with that traceback and nothing is restored. Do not "fix" it by switching to plain `db` unless the release has no model changes (`db` restores data into the schema of the *new* migrations); ask the developers instead. A failed `db-migras` also leaves the old migrations unpacked in the working tree: run `git checkout -- backend/*/migrations/` before retrying.
>
> On dev/staging VMs the fix is to patch the tarball copy there (never production's), see [DevOps](DevOps).
>
> If the release has no model changes, plain `db` is enough instead of `db-migras`.

> [!IMPORTANT]
> Check that everything looks "normal" _(e.g. compare to our `parkour-dev` mirror.)_ Once everything checks, we're ready to move forward.

Also confirm the app serves media from the persistent directory and that no upload went missing:

```
readlink -f ~/parkour2/media                                  # /root/pk2media
find -L ~/parkour2/media -type f | wc -l                      # must equal the next line
find /root/pk2media -type f | wc -l

```


```
make --directory ~/parkour2 save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
docker system prune -a -f

```


## The End

Just a few last things that need to be taken care of...

- [ ] Edit the `Pre-release`, switch the checkboxes at bottom of that page, and make it the actual `Latest` release.
- [x] Update parkour-demo (at least once per year.)
- [x] If there was a new TLS certificate, check its expiration date and set a calendar reminder.
- [ ] `parkour-dev` VM is running on the previous release. Fix that: `make down; git switch -; make dev-migras` _(only while `misc/migras.tar.gz` and `misc/latest.sqldump` belong to the checked-out release; otherwise `make dev db`)_
- [ ] Develop new features, viel spaß 👍🏽 