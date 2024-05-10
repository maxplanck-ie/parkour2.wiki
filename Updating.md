Before anything, don't we need to make a new release with a new version number assigned? Remember to...

<!-- - [ ] Reset, `load_initial_data`, run `makemigrations`, and update fixtures with `save_initial_data`.-->
- [ ] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
- [x] Proofread [updated `CHANGELOG.md` file contents](https://github.com/maxplanck-ie/parkour2/blob/develop/CHANGELOG.md), adjust release version with current date. Add version number at `backend/common/templates/login.html`, `add, commit, and push` those changes!
- [ ] `git tag yy.mm.dd && git push --tags`
- [ ] Make a pre-release on GitHub

---

We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`. This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

<!-- TODO: we should have a proper shutdown sequence, so that we give a heads-up to all non-staff users with an active session, like built-in notifications, saying that the service will be off in, say, 1 hour and for, say, 1 hour. So they can finish whatever they wer doing -->

## Backup

Give a heads-up to both Bioinformatics and Sequencing Facility that you're about to do this (Ideally, the time was already scheduled with them.)

Check that the VM has enough storage, `df -h`, it should be able to accommodate ~2 copies of your `media_dump`.

In order to minimize downtime, we can build the new images while going through the backup process:

```
# build the new images
mkdir -p ~/upgrade
cd ~/upgrade                                                                                            
git clone --depth=1 https://github.com/maxplanck-ie/parkour2
cd parkour2
docker compose build
echo OK
```

Leave that running. On another shell, then:

```
# backup process per se
make --directory ~/parkour2 sweep
rm -rf ~/pk2_old  # if you had exported media it will be slow, continue in a new shell
date >> ~/last.txt
docker ps >> ~/last.txt
git -C ~/parkour2 log | head -1 >> ~/last.txt
make --directory ~/parkour2 save-media  ## this will take quite some time
echo OK
```

Meanwhile, go into your development/ staging VM (e.g. `parkour-test`) and start the app that's a mirror (code and data) of production:

```
#ssh root@parkour-test && git pull && make clean down import-pgdb dev db-migras
```

Open this app in a browser tab, navigate submodules (Library Preparation, Index Generator, Pooling, Load Flowcells, etc.); and confirm that all numbers look the same as production. We'll come back to this mirror to check everything is good, once we finish the whole process...

Finally, turn everything off:

```
docker exec parkour2-rsnapshot rsnapshot halfy
make --directory ~/parkour2 save-postgres tar-old-migras
cd ~/parkour2; docker-compose -f docker-compose.yml -f nginx.yml -f rsnapshot.yml stop; cd -
make --directory ~/parkour2 clean
mv ~/parkour2 ~/pk2_old
```

The `~/pk2_old` folder is for quick and easy restoration, you will simply need to come back to this folder, rename it, and run the corresponding `make` commands to re-deploy the service with the proper backup data that's in place.

Obviously, only move to the next section after the `docker compose build` has finished.

## New Deployment

#### Install

```
mv ~/upgrade/parkour2 ~/
ln -s /parkour/backups ~/parkour2/misc/rsnapshot/backups
```

> NOTE: Our rsnapshot backups goes to the ZFS Volume mounted at `/parkour/backups`, for that matter we're using such a symbolic link ;)

#### Configuration

```
cp ~/pk2_old/misc/parkour.env.ignore ~/parkour2/misc/
cp ~/pk2_old/misc/migras.tar.gz ~/parkour2/misc/
cp -av ~/pk2_old/misc/*.sqldump ~/parkour2/misc/
cp ~/pk2_old/misc/*.pem ~/parkour2/misc/
sync
```

**Ready, set...**

```
make --directory ~/parkour2 prod clearpy apply-migrations
```

Database was not loaded yet. No user is able to log in for now. Meanwhile, load the media files (slow process, again...)

```
docker exec parkour2-django python manage.py check
ln -s ~/pk2_old/media_dump ~/parkour2/media_dump
make --directory ~/parkour2 load-media
```

#### Go!

Re-deploy everything, and re-use docker volume for loaded media files. Here we are now assuming there were changes to any models' field, otherwise just `db` would be enough.

```
make --directory ~/parkour2 prod db-migras
```

**Done? Not so fast...**

- Check that everything looks "normal" _(e.g. compare to our `parkour-test` mirror.)_

Now...

```
make --directory ~/parkour2 save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy  ## only run this if load-media has finished!
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
docker system prune -a -f
rm ~/parkour2/media_dump  ## clear symlink
mv ~/pk2_old/media_dump ~/parkour2/  ## move things over!
```

All good? Then log into staging VM(s) and run `git switch -; make import-pgdb dev db`.

## The End

One last thing, though:

- [ ] Edit the Pre-release on GitHub and make it the actual Latest release.

---

Develop new features, viel spaß 👍🏽 