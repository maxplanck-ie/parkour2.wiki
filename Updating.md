Before anything, don't we need to make a new release with a new version number assigned? Remember to...

<!-- - [ ] Reset, `load_initial_data`, run `makemigrations`, and update fixtures with `save_initial_data`.-->
- [ ] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
- [x] Proofread updated `CHANGELOG.md` file contents, adjust release version with current date. Add version number at `backend/common/templates/login.html`, `add, commit, and push` those changes!
- [ ] `git tag yy.mm.dd && git push --tags`
- [ ] Make the release on GitHub

---

We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`. This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: It would be wise to start a tmux session! don't close any panes, now this is your shell history. Also, give a heads-up to both Bioinformatics and Sequencing Facility that you're about to do this (Ideally, the time was already scheduled with them.) Make sure that Deepseq will be around in an hour (or less) to see everything is as expected (e.g. pooling that was underway) and no data was lost. It wouldn't hurt to go take some screenshots yourself in those app submodules before proceeding ;)

<!-- TODO: we should have a proper shutdown sequence, so that we give a heads-up to all non-staff users with an active session, like built-in notifications, saying that the service will be off in, say, 1 hour and for, say, 1 hour. So they can finish whatever they wer doing -->

## Backup

In order to minimize downtime, we can build the new images while going through the backup process:

```
# build the new images
mkdir -p ~/upgrade
cd ~/upgrade                                                                                            
git clone --depth=1 https://github.com/maxplanck-ie/parkour2
cd parkour2
docker compose build
```

Leave that running. On another shell, then:

```
# backup process per se
make --directory ~/parkour2 sweep
rm -rf ~/pk2_old  # if you had exported media it will be slow, continue in a new shell
date >> ~/last.txt
docker ps >> ~/last.txt
git --C ~/parkour2 log | head -1 >> ~/last.txt
make --directory ~/parkour2 save-media  ## this will take quite some time
```

<!-- TODO: in the past, instead of having media_dump copied over out and inside container(s), we had done nothing. Thus, we were reutilizing the docker volumes between parkour2 versions. Somehow, this failed for some file attachments that were lost. It could be the case that it was related to a hectic updating process that happened before the current version of these refined instructions. I never fully understood if that was the case, and I didn't dare to risk missing files on production deployment (to be fair, they weren't lost, we retrieved them from the rsnapshots.) One alternative, would be skip the save-media here, and instead of load-media, let the docker volumes recycle (this is actually happening anyway, oh! we could see in them at this point..) (anyway, I was saying..), and rebuild the media library from the rsnapshots like we did once manually when the issue of missing file attachments was reported. Also, that report came by chance, it was just a comment that an end-user told Ward. The thing is that parkour would not let people download the files, but instead of giving a 404 it would fail silently... so, we should also look into having a proper 'report issues' link somewhere that would allow users send email to settings.ADMIN_EMAIL -->

Once that it's done, turn everything off:

```
docker exec parkour2-rsnapshot rsnapshot halfy
make --directory ~/parkour2 save-postgres tar-old-migras
cd ~/parkour2; docker-compose -f docker-compose.yml -f nginx.yml -f rsnapshot.yml stop
make --directory ~/parkour2 clean
mv ~/parkour2 ~/pk2_old
```

The `~/pk2_old` folder is for quick and easy restoration, you will simply need to come back to this folder, rename it, and run the `make` commands to re-deploy the service with the proper backup data that is in place.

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
```

**Ready, set...**

```
sync
make --directory ~/parkour2 prod clearpy apply-migrations
docker exec parkour2-django python manage.py check
ln -s ~/pk2_old/media_dump ~/parkour2/media_dump
make --directory ~/parkour2 load-media
```

Database was not loaded yet. No user is able to log in for now.

#### Go!

Re-deploy everything, and re-use docker volume for loaded media files. Here we are now assuming there were changes to any models' field, otherwise just `db` would be enough.

```
make --directory ~/parkour2 prod db-migras
```

Done. Check that everything looks "normal" (e.g. compare to screenshots from Library Preparation, Index Generator, Pooling, Load Flowcells, etc.)

```
make --directory ~/parkour2 save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy  ## only run this if load-media has finished!
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
docker system prune -a -f
rm ~/parkour2/media_dump  ## clear symlink
mv ~/pk2_old/media_dump ~/parkour2/  ## move things over (Optional)
```

All good? Then log into staging VM(s) and run `make import-pgdb dev db`. Develop new features, viel spaß 👍🏽 

