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
rm -rf ~/pk2_old
date >> ~/last.txt
docker ps >> ~/last.txt
git --git-dir="$HOME/parkour2/.git" --work-tree="$HOME/parkour2" log | head -1 >> ~/last.txt

```

> [!NOTE]
> **One-time migration (do this only during the first release after adopting
> the media bind mount):** check `df -h` has enough free space to accommodate
> one full copy of the current media volume, then run
> `make --directory ~/parkour2 save-media` now, in parallel with the steps
> below. Once it finishes, confirm `/root/pk2media` does not already exist
> (e.g. from a previously retried migration — otherwise this `mv` would nest
> the copy inside it instead of creating it), then run
> `mv ~/parkour2/media_dump /root/pk2media`. From this release onward, media
> lives permanently at `/root/pk2media` on the host and the steps below never
> touch it again.

> [!WARNING]
> Do not run the `ln -s /root/pk2media ~/parkour2/media` step further down in **New Deployment** until this migration's `mv` has actually finished. Same rule as the `save-media`/`docker compose build` pattern above: only proceed once the parallel background task has completed.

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

Open this app in a browser tab, navigate submodules (Library Preparation, Index Generator, Pooling, Load Flowcells, etc.); and confirm that all numbers look the same as production. We'll come back to this mirror to check everything is good, once we finish the whole process...

Now, take some last backup measures, and turn everything off:

```
docker exec parkour2-rsnapshot rsnapshot halfy
make --directory ~/parkour2 save-postgres tar-old-migras
cd ~/parkour2; docker-compose -f docker-compose.yml -f misc/nginx.yml -f misc/rsnapshot.yml stop; cd -
make --directory ~/parkour2 clean
mv ~/parkour2 ~/pk2_old

```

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

> [!NOTE]
> Our rsnapshot backups goes to the ZFS Volume mounted at `/parkour/backups`, for that matter we're using such a symbolic link ;) Media files work the same way: `/root/pk2media` is the permanent, persistent-across-releases directory, and `~/parkour2/media` is just this release's symlink to it. Because of that, when the *next* release runs `rm -rf ~/pk2_old` (in the Backup section above), it only deletes this release's `media` symlink — not the real, persistent `/root/pk2media` directory it points to — so that `rm -rf` is safe.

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

> [!NOTE]
> In this command, we are now assuming there were changes to any models' field, otherwise just `db` would be enough instead of `db-migras`.

> [!IMPORTANT]
> Check that everything looks "normal" _(e.g. compare to our `parkour-dev` mirror.)_ Once everything checks, we're ready to move forward.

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
- [ ] `parkour-dev` VM is running on the previous release. Fix that: `make down; git switch -; make dev-migras`
- [ ] **If this was the one-time media migration release:** the old `parkour2_media` Docker volume is now orphaned (media lives at `/root/pk2media` instead). Keep it around as a rollback safety net until this release is confirmed working, then remove it with `docker volume rm parkour2_media`.
- [ ] Develop new features, viel spaß 👍🏽 