You may use Docker for everything, this is coupled in our Makefile (see: `make help`). By everything, we mean: running tests (rules `check-migras`, and `test`), and deploying with either production or development settings.

Then, there's the 'pip-compile' tool, that can be installed in a virtual env (look for rules `env-setup-dev`, and `compile`).

Don't confuse the virtual env created by 'env-setup-dev' with the Django project environment (dev.in & dev.txt, for running in 'dev' mode) mind the 'hierarchical' difference. We're using `pip-compile-multi` to generate requirements 'txt' files. Also, please note that there are pre-commit hooks to keep a tidy repo (especially while switching between production and development deployments).

#### Without Docker

First, install python 3.8 and use an environment, for example: `mamba create -n pk2 python=3.8`. You are free to use pip+venv instead of conda/ mamba. Then, install dependencies inside this environment:

```
pip install --upgrade pip
pip install -r parkour_app/requirements/dev.txt
```

Finally, you are able to run tests or deploy the app. For example:

```
python parkour_app/manage.py makemigrations --no-input --check --dry-run
python -Wa parkour_app/manage.py test --buffer --failfast
```

This environment is useful to run pre-commit hooks too. Remember to always have this activated when working on the project. You can use `direnv` or similar tools to this end. We have a pre-commit hook that checks for unapplied migrations.

