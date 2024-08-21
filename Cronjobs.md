This is what we have in every VM:

```
0 1 * * 6 find /tmp/ -ctime +180 -exec /bin/rm -rf {} +
0 2 * * 6 docker system prune -a -f --volumes
0 3 * * * nice -n 5 docker-compose -f /root/parkour2/docker-compose.yml build
0 4 * * * make -C /root/parkour2 sweep
```

This one is specific to production:

```
0 5 * * 6 docker-compose exec -it parkour2-django python manage.py clearsessions
```

And, this is what we have in one of our staging VMs so that internal staff can access a dev deployment for testing our latest developments on Parkour. These staging VMs also serve us, bioinformaticians, to test our ([short-](https://github.com/maxplanck-ie/dissectBCL) or [long-reads](https://github.com/maxplanck-ie/nanoporeReads_dataTransfer/)) demultiplexing, and ([secondary](https://github.com/maxplanck-ie/BigRedButton/)) analyses, pipelines that tightly integrate to our LIMS.

```
0 5 * * * make -C /root/parkour2 clean import-pgdb dev-migras
```