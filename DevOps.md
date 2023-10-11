## Makefile Rulez

* List most common available routines: `make help`

* Turning it on: `make prod`. Turning it off: `make down`. Or, without removing containers: `make stop`

* Instant back-up of running instance: `make save-postgres save-media`

* Instant restoration of running instance: `make load-backup deploy-ready`

* Re-deploy locally with latest database snapshot: `make import-pgdb dev-easy db`

* Re-deploy in staging VM with latest database snapshot: `make import-pgdb dev db`

* To achieve the same as above, while having updated code that entails new migrations, you'd run: `make import-pgdb dev db-migras`. Basically, `db-migras` is a drop-in replacement for `db`. It requires `misc/migras.tar.gz`, that can be generated with `tar-old-migras` beforehand, on the code version that matches the production database schema (e.g. on your production VM; or via `git checkout <tag to version number>`)... when the code has new migrations compared to the production deployment and its database snapshot, we'll run `db-migras` which is an alias for `put-old-migras db put-new-migras`. The `put-old-migras` removes your migrations and puts in place the ones in `misc/migras.tar.gz`. (The same chaining could be done for `load-fixtures` if needed, like: `put-old-migras load-fixtures put-new-migras`...)