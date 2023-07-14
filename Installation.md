### Pre-requisites

To carry out the deployment (ideally, on a server) of this Django application,
we're using [Docker](https://docs.docker.com/get-started/) with
`docker-compose-plugin` (v2). If you're using 'Docker Desktop' on Linux, we are all set.

On MacOS, you should also install "GNU sed" and make it available as `sed` instead of `gsed` (detailed instructions, [here](https://formulae.brew.sh/formula/gnu-sed)).

On Windows, you should run this under [Git Bash](https://git-scm.com/downloads), or [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

> Note: If you prefer not to use Docker, then you may run this application with a Python virtual environment. We are not providing such instructions, because that would be something that a Python programmer wants (and probably already knows) how to do. Although, there are some guidelines in our [Contributing](https://github.com/maxplanck-ie/parkour2/wiki/Contributing) wiki page.

## Steps

1. Install the system requirements 🐳, then download the [latest Parkour2 release](https://github.com/maxplanck-ie/parkour2/releases/latest).
1. Decompress this anywhere, and rename the folder with all the files to 'parkour2' instead of 'parkour2-x.y.z' (where `x.y.z` is the version number). Else, all the containers names and volumes would change, and the Makefile would be 'broken'.
1. Copy `misc/parkour.env.sample` file to `misc/parkour.env` and edit its contents accordingly. For the time being, and demo purposes, you can leave this as it is.
1. **Optionally**, add your email and password in the aforementioned file using the variables `SETUP_ADMIN_EMAIL` and `SETUP_ADMIN_PASSWORD`.
1. Run this command: `make`. Then, you may access the application at: <http://127.0.0.1:9980/> (not `localhost`!). You should see the application asking for user credentials. To log in, use the admin account from `parkour.env` (previous step) or create a super-user (next step)... <!-- you'll need to set user(s) and password(s)...this could be imported with the database (next step), created on premise (the following step), or set-up in `parkour.env` (third step, already past). All these steps are optional, but you would at least pick one 😝 -->
1. **Optionally**, create any extra admin user(s) with the following command: `docker compose run parkour2-django python manage.py createsuperuser`.

Finally, you may want to edit the JSON data to be loaded through the use of [fixtures](https://docs.djangoproject.com/en/3.2/howto/initial-data/) (Pro tip: there's a `load-fixtures` GNU Make rule), or just use the [Site Administration](http://127.0.0.1:9980/admin) to populate your database according to your needs (_see the [user manual](https://github.com/maxplanck-ie/parkour2/wiki/Getting_Started#adjusting-parkour-content) for details_).

**To ease further _DevOps_ tasks, common routines are bundled as rules at a `Makefile`, run `make help` to see the most common. For example, to stop the containers, use `make down`.**

---

### Note

When you ran `make`, the default rule, `deploy` was triggered. This one, adjusted settings in webserver, and dockerfile, created a network namespace for the containers, installed django among other dependencies inside a python container, built another container with latest postgresql for the database, and last a container with the webserver (caddy). As a final step, all the static files (js, css, etc.) were copied over to the corresponding container to fully serve the application through hypertext protocol.

In a real scenario, you'll need to preserve data between docker runs, configure TLS certificates in the web server, add DNS records, adjust the backup policy (e.g. adding remote/ off-site), probably provision a mail server, etcetera.

Furthermore, it's up to the System Administrator to decide if a simple SQLite database is enough. Yet, this kind of deployment wasn't tested in production, and we advise all contributors to stay away from changing the database provider.

Of course, the application could be run locally without any containerization, this is supported but will require some adjustments (e.g. loading parkour.env global vars for the settings)

<!-- 1. **Optionally**, you may load the database from our demo instance (as you would load any backup) with this "2 in 1" command: `docker cp demo.sqldump parkour2-postgres:/tmp/pg.dump && docker exec -it parkour2-postgres pg_restore
-d postgres -U postgres -c -1 /tmp/pg.dump`. This will also bring both the `parkour-staff` and `parkour-admin` users, as with any other data loaded in your database: it's up to you to keep (or remove) it. -->