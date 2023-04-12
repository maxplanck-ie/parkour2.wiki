You may use Docker for everything, this is coupled in our **Makefile** (see: `make help`). By everything, we mean: running tests (rules `check-migras`, and `test`), and deploying with either production or development settings.

<!-- Then, there's the 'pip-compile' tool, that can be installed in a virtual env (look for rules `env-setup-dev`, and `compile`). We're using `pip-compile-multi` to generate requirements 'txt' files. This allows updating dependencies, **it's not meant to be run by all contributors**. Don't confuse the virtual env created by 'env-setup-dev' with the Django project environment (dev.in & dev.txt, for running in 'dev' mode) bear in mind the 'hierarchical' difference (so-to-speak). In any case, this **venv** also installs Django and our project dependencies, out of convenience for contributors. -->

Also, please note that there are **pre-commit hooks** to keep a tidy repo (especially while switching between production and development deployments). Where and how you install this is up to you (as choosing an IDE). Look into next section for a suggestion.

#### Without Docker

Choose between these two:

##### option 1

First, install **Python 3.8** and use an environment, for example: `mamba create -n pk2 python=3.8`. You are free to use your system's _pip+venv_ instead of conda/ mamba. Activate, and install dependencies inside this environment:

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

