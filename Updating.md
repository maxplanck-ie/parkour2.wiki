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

> WARNING: The time the app is running without DB, there will be emails coming out as errors (`relation "django_session" does not exist`). To circumvent these, we'd need to take the apply-migrations implicit in the last step (`make db`) and run only this one right away. **Diagnosis and Fix are both to be tested on next iteration**

```
make prod clearpy
docker exec parkour2-django python manage.py check
mv ~/pk2_old/media_dump media_dump  ## remember not to remove it in case of rollback!!
make load-media ## need to investigate, without it some media files were missing *sigh*
make db  ## or db-migras, depending if there were changes to any models' field
```

Done. Check everything looks "normal".

```
make save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
```

All good? Then log into staging VM(s) and run `make import-pgdb dev db`. Develop new features, viel spaß 👍🏽 

## Releasing a new version

<!-- - [ ] Add new code, without migrations. Load database, run `makemigrations`. Apply them.-->
- [ ] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
- [ ] Proofread updated `CHANGELOG.md` file contents, adjust release version with current date.
<!-- - [ ] Reset, `load_initial_data`, run `makemigrations`, and update fixtures with `save_initial_data`.-->
- [ ] Add version number at `backend/common/templates/login.html`
- [ ] `git tag yy.mm.dd && git push --tags`
- [ ] Release!
