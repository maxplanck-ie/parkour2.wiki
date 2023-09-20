This is a Work In Progress. Our current efforts, with lots of safety measures, go like this...

> NOTE: We have two VMs, production (hostname: `parkour`) and a staging environment (hostname: `parkour-test`). In both cases, the directory that holds the repo is `~/parkour2`.

## Backup

```
rm -rf ~/pk2_old
docker system prune -a
docker ps >> ~/last.txt
date >> ~/last.txt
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
wget https://github.com/maxplanck-ie/parkour2/archive/refs/tags/${TARGET_VERSION}.zip
unzip ${TARGET_VERSION}.zip
mv parkour2-${TARGET_VERSION} parkour2
cd parkour2
ln -s /parkour/backups ./rsnapshot/backups
```

> NOTE: Our rsnapshot backups goes to the ZFS Volume mounted at `/parkour/backups`, for that matter we're using such a symbolic link ;)

#### Configuration

```
cp ~/pk2_old/misc/parkour.env ~/parkour2/misc/
```

Answer `Y`.

```
scp root@parkour-test:~/parkour2/misc/*.pem ~/parkour2/misc/
yes | cp -av ~/pk2_old/misc/*.sqldump ~/parkour2/misc/
```

#### Run

```
make clearpy prod db collect-static  # Or, use db-migras
docker exec parkour2-django python manage.py check
```

Done. Check everything looks "normal".

```
make save-postgres export-migras
docker exec parkour2-rsnapshot rsnapshot halfy
```
