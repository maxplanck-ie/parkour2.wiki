### Pre-requisites

> [!NOTE]
> In a server, you'll need TLS certificates in either Caddy or Nginx (reverse proxies), add proper DNS records on your domain registrar, adjust the backup policy (e.g. with a remote/ off-site server holding snapshots), probably provision a mail server, etcetera.

The following instructions are only meant to give you a glimpse into the ease of running our Web Application, ignoring many system administration details. We highly recommend you get in contact to your IT department for a persistent installation, specially if this is your first time deploying a dynamic web application. Nonetheless, the steps to get it up and running would be the following, with these software requirements.

#### Software requirements

Our main deployment strategy is using [Docker](https://docs.docker.com/engine/install/) with
`docker-compose-plugin` (v2), and `docker-buildx-plugin`.

- on Linux, install 'Docker Desktop', and we are all set.

- On MacOS, you should also install "GNU sed" and make it available as `sed` instead of `gsed` (detailed instructions, [here](https://formulae.brew.sh/formula/gnu-sed)).

- On Windows, you should run these commands under [Git Bash](https://git-scm.com/downloads), or [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

> [!NOTE]
> Other containerization stacks should work fine too (i.e. [rootless containers](https://rootlesscontaine.rs/)). If you prefer not to use Docker; or any other containerization, then you may run this application with a Python virtual environment. Such instructions are provided at [here](https://github.com/maxplanck-ie/parkour2/wiki/Installation-without-docker).

### Quickstart

#### Steps

1. Install the system requirements 🐳, then download the [latest Parkour2 release](https://github.com/maxplanck-ie/parkour2/releases/latest).
1. Decompress this anywhere, and rename the folder with all the files to 'parkour2' instead of 'parkour2-x.y.z' (where `x.y.z` is the version number). Else, all the containers names and volumes would change, and the Makefile would be 'broken'.
1. Run this command: `make`. Then, you may access the application at: <http://localhost:9980/> (not `127.0.0.1`!). You should see the application asking for user credentials.
1. Create a 'super' administrative user: `docker compose exec parkour2-django python manage.py createsuperuser`.

That's it.

#### Further customization

Finally, use the cog icon in the top-right corner to access the 'Site Admin' panel. From there you can configure the system manually, load starter fixtures, or use a combination of both. Loading fixtures is optional; they are provided as editable JSON starter data and can be customized directly in the fixtures or converted to YAML if preferred. Check the corresponding Wiki Post-Install sub-page: [Loading Initial Data](https://github.com/maxplanck-ie/parkour2/wiki/Initial-data) to bootstrap this process and get some guidelines.

#### System Administration

> [!IMPORTANT]
> **To ease common _Development-n-Operations_ tasks, routines are encapsulated as rules in a `Makefile` at the repo root. Run `make help` to see some of the available behaviors.** Check the Wiki Post-Install sub-page: [DevOps](https://github.com/maxplanck-ie/parkour2/wiki/DevOps) for further details.

Last, but not least, review `misc/parkour.env.ignore` settings and edit its contents accordingly. This file is re-read on each deployment via docker-compose. Oh! And check our Wiki's Post-Install sub-page on [Backups](https://github.com/maxplanck-ie/parkour2/wiki/Backup-&-Restore) sooner rather than later ;)

---

> [!NOTE]
> When you ran `make`, the default rule, `deploy` was triggered. This one, adjusted settings in webserver, and dockerfile, created a network namespace for the containers, installed django among other dependencies inside a python container, built another container with latest postgresql for the database, and last a container with the webserver (caddy). As a following step, all the static files (js, css, etc.) were copied over to the corresponding container to fully serve the application through hypertext protocol.
> 
> Pre-populating the database with fixtures is optional. Parkour2 can start from an empty database and be populated manually through Django admin, via fixtures, or via a combination of both. If you want a starter dataset, use the fixtures JSON files; you can also edit them directly or convert them to YAML for your own customization workflow.
> 
> Remember, most `make` commands prepend `docker exec [-it] <container-name> <command>`. You'll need to use this to run commands inside the container. For example, starting an interactive root bash shell: `docker exec -it parkour2-django bash`, and then you may run anything else... for example `python manage.py shell_plus --ipython` is a handy command for any developer or contributor. If you're looking forward to being one, please check our Wiki's sub-page [CONTRIBUTING](https://github.com/maxplanck-ie/parkour2/wiki/Contributing).
> 
> <!-- 1. **Optionally**, you may load the database from our demo instance (as you would load any backup) with this "2 in 1" command: `docker cp demo.sqldump parkour2-postgres:/tmp/pg.dump && docker exec -it parkour2-postgres pg_restore
-d postgres -U postgres -c -1 /tmp/pg.dump`. This will also bring both the `parkour-staff` and `parkour-admin` users, as with any other data loaded in your database: it's up to you to keep (or remove) it. -->