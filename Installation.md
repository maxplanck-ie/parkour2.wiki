### Pre-requisites

To carry out the deployment (ideally, on a server) of this Django application,
we're using [Docker](https://docs.docker.com/engine/install/) with
`docker-compose-plugin` (v2), and `docker-buildx-plugin`.

- If you're using 'Docker Desktop' on Linux, we are all set.

- On MacOS, you should also install "GNU sed" and make it available as `sed` instead of `gsed` (detailed instructions, [here](https://formulae.brew.sh/formula/gnu-sed)).

- On Windows, you should run this under [Git Bash](https://git-scm.com/downloads), or [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

> Note: If you prefer not to use Docker, then you may run this application with a Python virtual environment. Such instructions are provided at [here](https://github.com/maxplanck-ie/parkour2/wiki/Installation-without-docker).

## Steps

1. Install the system requirements 🐳, then download the [latest Parkour2 release](https://github.com/maxplanck-ie/parkour2/releases/latest).
1. Decompress this anywhere, and rename the folder with all the files to 'parkour2' instead of 'parkour2-x.y.z' (where `x.y.z` is the version number). Else, all the containers names and volumes would change, and the Makefile would be 'broken'.
1. Copy `misc/parkour.env.sample` file to `misc/parkour.env` and edit its contents accordingly. For the time being, and demo purposes, you can leave this as it is.
1. Run this command: `make`. Then, you may access the application at: <http://localhost:9980/> (not `127.0.0.1`!). You should see the application asking for user credentials. To log in, use any of the default credentials that were loaded with the 'sample' data in the application. There are 2 users...

These may come in handy,
- `parkour-staff@parkour-demo.ie-freiburg.mpg.de` with password `parkour-staff`.
- `parkour-admin@parkour-demo.ie-freiburg.mpg.de` with password `parkour-admin`.

Use the [Site Administration](http://127.0.0.1:9980/admin) to remove these users afterward, and populate your database according to your needs (_see the [user manual](https://github.com/maxplanck-ie/parkour2/wiki/Getting_Started#adjusting-parkour-content) for details_).

**To ease further _DevOps_ tasks, common routines are bundled as rules at a `Makefile`, run `make help` to see the most common. For example, to stop the containers, use `make down`.**

---

### Note

When you ran `make`, the default rule, `deploy` was triggered. This one, adjusted settings in webserver, and dockerfile, created a network namespace for the containers, installed django among other dependencies inside a python container, built another container with latest postgresql for the database, and last a container with the webserver (caddy). As a following step, all the static files (js, css, etc.) were copied over to the corresponding container to fully serve the application through hypertext protocol. Finally, the fixtures files (json) were loaded, including the two default users.

In a real scenario, you'll need to preserve data between docker runs, configure TLS certificates in the web server, add DNS records, adjust the backup policy (e.g. adding remote/ off-site), probably provision a mail server, etcetera.

Furthermore, it's up to the System Administrator to decide if a simple SQLite database is enough. Yet, this kind of deployment wasn't tested in production, and we advise all contributors to stay away from changing the database provider.

Of course, the application could be run locally without any containerization, this is supported but will require some adjustments (e.g. loading parkour.env global vars for the settings)

<!-- 1. **Optionally**, you may load the database from our demo instance (as you would load any backup) with this "2 in 1" command: `docker cp demo.sqldump parkour2-postgres:/tmp/pg.dump && docker exec -it parkour2-postgres pg_restore
-d postgres -U postgres -c -1 /tmp/pg.dump`. This will also bring both the `parkour-staff` and `parkour-admin` users, as with any other data loaded in your database: it's up to you to keep (or remove) it. -->