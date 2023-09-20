This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`.

## Backup

```
rm -rf ~/pk2_old
docker system prune -a
date >> ~/last.txt
docker ps >> ~/last.txt
cd parkour2
git log | head -1 >> ~/last.txt
docker exec parkour2-rsnapshot rsnapshot halfy
make save-postgres export-migras
docker-compose -f docker-compose.yml -f nginx.yml -f rsnapshot.yml stop
make clean
cd
mv ~/parkour2 ~/pk2_old
```

> NOTE: Docker volumes are not removed, we'll re-use them (this is particularly helpful for the `media`).

## New Deployment

#### Install

```
export TARGET_VERSION=1.0.0
git clone https://github.com/maxplanck-ie/parkour2
cd parkour2
## only if required: git switch ${TARGET_VERSION}
ln -s /parkour/backups ./rsnapshot/backups
```

> NOTE: Our rsnapshot backups goes to the ZFS Volume mounted at `/parkour/backups`, for that matter we're using such a symbolic link ;)

#### Configuration

```
cp ~/pk2_old/misc/parkour.env misc/
cp ~/pk2_old/misc/migras.tar.gz misc/
cp -av ~/pk2_old/misc/*.sqldump misc/
scp root@parkour-test:~/parkour2/misc/*.pem misc/
```

#### Run

```
make prod clearpy db-migras
docker exec parkour2-django python manage.py check
```

Done. Check everything looks "normal".

```
make save-postgres export-migras
docker exec parkour2-rsnapshot rsnapshot halfy
date >> ~/last.txt
echo -e "SUCCESS\n\n" >> ~/last.txt
```
