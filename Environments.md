You may use Docker for everything, this is coupled in our **Makefile** (see: `make help`). By everything, we mean: running tests (e.g. rule `djtest`), and deploying with either production or development settings (e.g. `make dev-easy`).

#### Without Docker

Choose between these two:

##### option 1

First, install **Python 3.11** and use an environment, for example: `mamba create -n pk2 python=3.11`. Check which is the current python version(s) that we support [here](https://github.com/maxplanck-ie/parkour2/blob/d0fadcc2249bfed7056d15731149662ae6bdae53/.github/workflows/django.yml#L18) or issuing the command `grep python-version .github/workflows/django.yml`.

You are free to use your system's _pip+venv_ instead of conda/ mamba. Activate, and install dependencies inside this environment:

```
pip install --upgrade pip
pip install -r parkour_app/requirements/dev.txt
pip install pre-commit pip-compile-multi pip-tools
```

##### option 2

```
make env-setup-dev
source ./env/bin/activate
```

##### Done!

Finally, you are able to run tests or deploy the app. For example:

```
python parkour_app/manage.py makemigrations --no-input --check --dry-run
python -Wa parkour_app/manage.py test --buffer --failfast
```

The environment is useful to run **pre-commit hooks** too. Remember to always have this activated when working on the project. You can use _direnv_ or similar tools to this end.

