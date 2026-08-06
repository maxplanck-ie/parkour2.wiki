Work In Progress, sorry. In the meantime, you can take a look at how we do it with docker, the process wouldn't be much different. Please [get in contact with us](https://github.com/maxplanck-ie/parkour2/discussions/new?category=general) if you proceed under this scenario. We'll be happy to assist you, and we very much look forward to updating this wiki page.

> [!NOTE]
> Media storage is simpler here than in the Docker-based guide: there's no
> volume abstraction to migrate away from in the first place. Just point
> `MEDIA_ROOT` at a persistent host directory (e.g. `/root/pk2media`, matching
> the Docker deployment's convention) from the start, and nothing needs to
> move between releases.
