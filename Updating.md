We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`. This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: It would be wise to start a tmux session ;) don't close any panes, now this is your shell history.

## Backup

In order to minimize downtime, before shutting the service off, clone the repo somewhere on the host, and run these commands:

```
cd parkour2
make sweep
rm -rf ~/pk2_old
docker system prune -a
date >> ~/last.txt
docker ps >> ~/last.txt
git log | head -1 >> ~/last.txt
make save-media  # will fail, fix up: cp -ruva media/* media_dump/
```

...and follow-up with `docker compose build` on this newly cloned repo. This way you can cache many container image layers. Once it's done, finish the backup, and turn everything off:

```
docker exec parkour2-rsnapshot rsnapshot halfy
make save-postgres tar-old-migras
docker-compose -f docker-compose.yml -f nginx.yml -f rsnapshot.yml stop
make clean
cd
mv ~/parkour2 ~/pk2_old
```

## New Deployment

#### Install

```
git clone --depth=1 https://github.com/maxplanck-ie/parkour2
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
make prod clearpy
docker exec parkour2-django python manage.py check
ln -s ~/pk2_old/media_dump media_dump
## make load-media ## apparently wasn't needed. TODO: re-check.
make db-migras
```

Done. Check everything looks "normal".

```
make save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
```

Once all was done, it's a good time to `mv ~/pk2_old/media_dump ~/parkour2/`, so that we can remove the backup the next time we come back to this document and its standard operation procedure.

All good? Then log into staging VM(s) and run `make import-pgdb dev db`. Develop new features, viel spaß 👍🏽 

## Releasing a new version

<!-- - [ ] Add new code, without migrations. Load database, run `makemigrations`. Apply them.-->
- [ ] Proofread updated `CHANGELOG.md` file contents, adjust release version with current date.
- [ ] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
<!-- 
- [ ] Run all tests once more, if they pass, commit these changes.
- [ ] Reset, `load_initial_data`, run `makemigrations`, and update fixtures with `save_initial_data`.-->
- [ ] Add version number at `parkour_app/common/templates/login.html`, and tag accordingly the commit.
- [ ] Release!
