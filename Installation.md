To carry out the deployment (ideally, on a server) of this Django application,
we're using [Docker](https://docs.docker.com/get-started/) with
`docker-compose-plugin` (v2). If you're using 'Docker Desktop' on Linux, we are all set. On MacOS, you should also install "GNU sed" and make it available as `sed` instead of `gsed` (detailed instructions, [here](https://formulae.brew.sh/formula/gnu-sed)).

## Steps

1. Install the system requirements 🐳, then download/ clone the latest version of this repo.
1. Copy `parkour.env.sample` file to `parkour.env` and edit its contents accordingly. For the time being, and demo purposes, you can leave this as it is.
1. **Optionally**, add your email and password in the aforementioned file using the variables `SETUP_ADMIN_EMAIL` and `SETUP_ADMIN_PASSWORD`.
1. Run this command: `make`. Then, you may access the application at: <http://127.0.0.1:9980/> (not `localhost`!). You should see the application asking for user credentials. To log-in, use the admin account from `parkour.env` (previous step) or create a super-user (next step)... <!-- you'll need to set user(s) and password(s)...this could be imported with the database (next step), created on premise (the following step), or set-up in `parkour.env` (third step, already past). All these steps are optional, but you would at least pick one 😝 -->
1. **Optionally**, create any extra admin user(s) with the following command: `docker compose run parkour2-django python manage.py createsuperuser`.
1. Access <http://127.0.0.1:9980/admin> and edit the data needed to get going (_see the user manual for details_).

To ease further _DevOps_ tasks, common routines are bundled as rules at a `Makefile`, run `make help` to see the most common that are readily available. **For example:** To stop the containers, use `make down`. You may use `make dev` to deploy an (insecure) development installation, and `make prod` for production.

Finally, you may want to edit the JSON data to be loaded through the use of [fixtures](https://docs.djangoproject.com/en/3.2/howto/initial-data/) (tip: there's a `load-fixtures` GNU Make rule), or just use the 'Site Administration' to populate your database according to your needs.

> NOTE: In a real scenario, you'll need to preserve data between docker runs, configure TLS certificates in the web server, add DNS records, adjust the backup policy (e.g. adding remote/ off-site), probably provision a mail server, etcetera.

<!-- 1. **Optionally**, you may load the database from our demo instance (as you would load any backup) with this "2 in 1" command: `docker cp demo.sqldump parkour2-postgres:/tmp/pg.dump && docker exec -it parkour2-postgres pg_restore
-d postgres -U postgres -c -1 /tmp/pg.dump`. This will also bring both the `parkour-staff` and `parkour-admin` users, as with any other data loaded in your database: it's up to you to keep (or remove) it. -->