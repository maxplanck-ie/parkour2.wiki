### This is what we have in every VM:

Correspondingly,

1. clean-up `/tmp` from files older than 6 months.
1. remove all docker dangling images, networks, and volumes.
1. re-build images to cache new layers to speed up any deployments.
1. remove any instant backups (`*.sqldump`) that are older than a week.

```
0 1 * * 6 find /tmp/ -ctime +180 -exec /bin/rm -rf {} +
0 2 * * 6 docker image prune -a -f
0 3 * * * nice -n 5 docker-compose -f /root/parkour2/docker-compose.yml build
0 4 * * * make -C /root/parkour2 sweep
0 5 * * * uv cache prune  # only if you have it
```

> [!WARNING]
> Use `docker image prune -a -f`, not `docker system prune -a -f --volumes`: the system form also removes stopped containers and their images, which on a host using [blue/green deployment](Blue-Green-Deployment) would delete the rollback color.

***

### These are specific to production:


Correspondingly,

1. `(Recommended)`  To keep the `django_session` database table under control.
1. `(Optional)` To remove historical records that have existed for a certain amount of time.
1. `(Optional)` To remove historical records that are duplicated (a record is created on each `Model.save()`, regardless of any changes, so..) if you find a lot, prune 'em at every hour.

```
0 5 * * 6 make -C /root/parkour2 manage CMD="clearsessions"
0 4 * * 6 make -C /root/parkour2 manage CMD="clean_old_history --days 800 --auto"
0 * * * * make -C /root/parkour2 manage CMD="clean_duplicate_history --minutes 90 --auto"
```

> [!NOTE]
> `make manage` runs the command in whichever backend is live. The old `docker-compose exec -it parkour2-django ...` lines fail under cron (no TTY) and name a container that no longer exists on blue/green hosts.
> [!NOTE]
> On production, there's also the [backup strategy](https://github.com/maxplanck-ie/parkour2/wiki/Backup-&-Restore) with a periodicity of its own that's bundled in the `rsnapshot` container.

***

### And, this is what we have in one of our 'staging' VMs:

To re-deploy the app with a new database snapshot from production so that staff can access a dev deployment for testing.

```
0 5 * * * BRANCH=develop /root/parkour2/misc/bg-nightly.sh   # on parkour-test: see [Blue/Green deployment](Blue-Green-Deployment#nightly-refresh-of-a-staging-host)
```

> [!NOTE]
> This 'staging' VM also serve us, bioinformaticians, to test our ([short-](https://github.com/maxplanck-ie/dissectBCL) or [long-reads](https://github.com/maxplanck-ie/nanoporeReads_dataTransfer/)) demultiplexing, and ([secondary](https://github.com/maxplanck-ie/BigRedButton/)) analyses, pipelines that tightly integrate to our LIMS.