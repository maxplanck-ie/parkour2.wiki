## Makefile Rulez

* Overview of most fundamental commands: `make help`

* Instant back-up of running instance: `make save-postgres save-media`

* Turning it off: `make down`

* Turning it off, without removing containers: `make stop`

* Turning it on: `make prod`

* Instant restoration of running instance: `make load-backup deploy-ready`

* Re-deploy locally with latest database snapshot: `make import-pgdb dev-easy db`

At any time, you may use `dev` instead of `dev-easy` to deploy in a staging environment (e.g. VM clone of production) instead of locally.

<!-- ## Upgrades

### Without changing Database Schema

### Including unapplied Migrations
-->