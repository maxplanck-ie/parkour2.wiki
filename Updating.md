Before anything, don't we need to make a new release with a new version number assigned? Remember to...

<!-- - [ ] Add new code, without migrations. Load database, run `makemigrations`. Apply them.-->
- [ ] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
- [ ] Proofread updated `CHANGELOG.md` file contents, adjust release version with current date.
<!-- - [ ] Reset, `load_initial_data`, run `makemigrations`, and update fixtures with `save_initial_data`.-->
- [x] Add version number at `backend/common/templates/login.html`
- [ ] `git tag yy.mm.dd && git push --tags`
- [ ] Release!

---

We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`. This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: It would be wise to start a tmux session! don't close any panes, now this is your shell history. Also, give a heads-up to both Bioinformatics and Sequencing Facility that you're about to do this (Ideally, the time was already scheduled with them.) Make sure that Deepseq will be around in an hour (or less) to see everything is as expected (e.g. pooling that was underway) and no data was lost. It wouldn't hurt to go take some screenshots yourself in those app submodules before proceeding ;)

<!-- TODO: we should have a proper shutdown sequence, so that we give a heads-up to all non-staff users with an active session, like built-in notifications, saying that the service will be off in, say, 1 hour and for, say, 1 hour. So they can finish whatever they wer doing -->

## Backup

In order to minimize downtime, we can build the new images while going through the backup process:

```
# build the new images
cd ~
mkdir -p upgrade
cd upgrade                                                                                            
git clone --depth=1 https://github.com/maxplanck-ie/parkour2
cd parkour2
docker system prune -a
docker compose build
```

Leave that running. On another shell, then:

```
# backup process per se
cd ~/parkour2
make sweep
rm -rf ~/pk2_old  # if you had exported media it will be slow, continue in a new shell
date >> ~/last.txt
docker ps >> ~/last.txt
git log | head -1 >> ~/last.txt
make save-media
```

Once it's done, turn everything off:

```
docker exec parkour2-rsnapshot rsnapshot halfy
make save-postgres tar-old-migras
docker-compose -f docker-compose.yml -f nginx.yml -f rsnapshot.yml stop
make clean
mv ~/parkour2 ~/pk2_old
```

The `~/pk2_old` folder is for quick and easy restoration, you will simply need to come back to this folder, rename it, and run the `make` commands to re-deploy the service with the proper backup data that is in place.

## New Deployment

#### Install

```
mv ~/upgrade/parkour2 ~/
ln -s /parkour/backups ~/parkour2/misc/rsnapshot/backups
```

> NOTE: Our rsnapshot backups goes to the ZFS Volume mounted at `/parkour/backups`, for that matter we're using such a symbolic link ;)

#### Configuration

```
cp ~/pk2_old/misc/parkour.env ~/parkour2/misc/
cp ~/pk2_old/misc/migras.tar.gz ~/parkour2/misc/
cp -av ~/pk2_old/misc/*.sqldump ~/parkour2/misc/
cp ~/pk2_old/misc/*.pem ~/parkour2/misc/
```

#### Run

```
make prod clearpy apply-migrations
docker exec parkour2-django python manage.py check

# new:
ln -s ~/pk2_old/media_dump ~/parkour2/media_dump  ## testing, instead of the next line. we can't copy, it writes data. moving is faster on linux (inodes). How about this hack? Gotta test on next deployment...
#~~mv ~/pk2_old/media_dump media_dump  ## remember not to remove it in case of rollback!!~~ this was deprecated, if symlink works is safest.

make load-media  ## recycling the docker volume was so much quicker :( anyway, this can be left running in the back
make prod db-migras  ## assuming there were changes to any models' field, otherwise just `db` would be enough.
```

Done. Check that everything looks "normal".

```
make save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy  ## only run this if load-media has finished!
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
```

All good? Then log into staging VM(s) and run `make import-pgdb dev db`. Develop new features, viel spaß 👍🏽 

