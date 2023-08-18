* Overview of these commands

`make help`

* Instant back-up of running instance

`make save-postgres save-media`

* Turning it off

`make down`

* Turning it off, without removing containers

`make stop`

* Turning it on

`make prod`

* Instant restoration of running instance

`make load-backup deploy-ready`


* Re-deploy parkour-test with latest database snapshot

`make import-pgdb dev db`