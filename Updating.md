This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`.

## BREAKING CHANGES!

The upcoming release renamed parkour_app to backend, so the migras.tar.gz file will be broken. TODO: extract to /tmp, rename this subfolder, re-targzip ;)

## Backup

```
cd parkour2
make sweep
rm -rf ~/pk2_old
docker system prune -a
date >> ~/last.txt
docker ps >> ~/last.txt
git log | head -1 >> ~/last.txt
make save-media
docker exec parkour2-rsnapshot rsnapshot halfy
make save-postgres tar-old-migras
docker-compose -f docker-compose.yml -f nginx.yml -f rsnapshot.yml stop
make clean
cd
mv ~/parkour2 ~/pk2_old
```

## New Deployment

> **WARNING:** the upcoming release introduced breaking changes with the new location of `./rsnapshot` under `./misc`!! -- need to adjust during next update, once the release is done; and remove this note.

#### Install

```
git clone https://github.com/maxplanck-ie/parkour2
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

Log into staging VM and run `make import-pgdb dev db`.

## Releasing a new version

<!-- - [ ] Add new code, without migrations. Load database, run `makemigrations`. Apply them.-->
- [ ] Proofread updated `CHANGELOG.md` file contents, adjust release version with current date.
- [ ] Look at [Actions](https://github.com/maxplanck-ie/parkour2/actions), everything should be passing.
<!-- 
- [ ] Run all tests once more, if they pass, commit these changes.
- [ ] Reset, `load_initial_data`, run `makemigrations`, and update fixtures with `save_initial_data`.-->
- [ ] Add version number at `parkour_app/common/templates/login.html`, and tag accordingly the commit.
- [ ] Release!
