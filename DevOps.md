## Makefile Rulez

* List most common available routines: `make help`

* Turning it on: `make prod`. Turning it off: `make down`. Or, without removing containers: `make stop`

* Instant back-up of running instance: `make save-postgres save-media`

* Instant restoration of running instance: `make load-backup deploy-ready`

* Re-deploy locally with latest database snapshot: `make import-pgdb dev-easy db`

* Re-deploy in staging VM with latest database snapshot: `make import-pgdb dev db`

* Same as above, but having updated code that entails new migrations: `make import-pgdb dev db-migras`. This requires `misc/migras.tar.gz`, that can be generated with `export-migras` beforehand, on the code version that matches the production database schema (e.g. on your production VM; or via `git checkout <tag to version number>`)...