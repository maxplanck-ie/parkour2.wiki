This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`.

## Backup

```
make sweep
rm -rf ~/pk2_old
docker system prune -a
date >> ~/last.txt
docker ps >> ~/last.txt
cd parkour2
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
ln -s /parkour/backups ~/parkour2/rsnapshot/backups
```

> NOTE: Our rsnapshot backups goes to the ZFS Volume mounted at `/parkour/backups`, for that matter we're using such a symbolic link ;)

#### Configuration

```
cp ~/pk2_old/misc/parkour.env ~/parkour2/misc/
cp ~/pk2_old/misc/migras.tar.gz ~/parkour2/misc/
cp -av ~/pk2_old/misc/*.sqldump ~/parkour2/misc/
scp root@parkour-test:~/parkour2/misc/*.pem ~/parkour2/misc/
```

#### Run

```
cd ~/parkour2
make prod clearpy db-migras
docker exec parkour2-django python manage.py check
make load-media
mv media_dump ~/pk2_old/
```

Done. Check everything looks "normal".

```
make save-postgres tar-old-migras
docker exec parkour2-rsnapshot rsnapshot halfy
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
```

Log into staging VM and run `make import-pgdb dev db`.