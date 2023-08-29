After completing installation (with or without Docker), and running the basic local deployment... you may be wondering: *How do I start contributing new code?* Let's address this here.

All the information in this Wiki page should be enriched with your own reading of documentation and tutorials of both Python and Django development. This is just meant to clarify some details and work as a quick-start for onboarding new developers.

> Note that to see what a Makefile rule (and all of its dependant rules) is about to do, you can execute them first in "dry run" mode by adding `-n`. For example: `make -n env-setup-dev`.

## Environment

Before proceeding, please check which Python version you're using, issuing the command `python -V`. It should match one of the versions supported by the application, listed in the output of: `grep python-version .github/workflows/django.yml`. If you need to install a different python version, do so before creating the environment.

If the version you saw was `2.7`, consider using `python3 -V`, and adjust accordingly all the commands in our Wiki and Makefile. Dealing with Python version(s) and environments varies from developer to developer, and their platforms (Windows for example may use Anaconda). This is beyond our guide, sorry for the inconvenience. We try our best to provide best practice guidelines.

There are two python packages that should be available in your shell: `pip-compile-multi`, and `pre-commit`. Let's call these, "developer dependencies" and differentiate them from our Django application dependencies. Both are installable with `pip`, and the recommended way is to use a virtual environment (either `pip` + `venv`, or `conda`). Both of these packages are optional, and not required at all for most Contributors.

- We're using `pip-compile-multi` to generate requirements `*.txt` files. This allows updating dependencies, or adding new dependencies if it's required. If you needed to add new dependencies to the `requirements/*.txt` files, please do so by the means of the `*.in` files and use the `pip-compile-multi` tool to "compile" (lock version numbers) to the `*.txt` file(s).

- Also, **we are using `pre-commit`, please remember to install the tool and the hook after cloning the repo** so that all the scripts (e.g. [Black](https://github.com/psf/black) code formatter) are run before any code is added to an actual commit.

If `python -V` matches one of [the currently supported versions](https://github.com/maxplanck-ie/parkour2/tree/develop/.github/workflows/django.yml#L18), run `make env-setup-dev` to install both `pre-commit` and `pip-compile-multi` under a python virtual environment, in the root of the repo, and on a path that's already added to the git ignore. For this rule to work, in some distros you'll need `python3-venv` package (of course, package name varies between OS/ platforms/ distro/ ...)

> The Django application dependencies are recommended to be dealt with Docker, but this is optional. If you prefer not to use Docker, you may install all the application dependencies (`parkour_app/requirements/dev.txt`) in the same environment that has the developer dependencies.

## Run Parkour2 locally

First, activate your "developer environment" (containing tools described in the previous section) with `source ./env/bin/activate`. Then...

### With Docker

Use `make dev-easy schema`, and then run `manage.py createsuperuser` (inside the container, of course). All your changes to the code will be automatically reloaded, for live debugging. If you encounter errors during your work, a shell is available thanks to Werkzeug.

> Remember, most `make` commands prepend `docker exec [-it] <container-name> <command>`. But you'll need to use this yourself if you need to run commands (not covered on the Makefile rules) inside the container. For example, starting an interactive root bash shell: `docker exec -it parkour2-django bash`, then you may run `python manage.py <command>`.

Be sure to check `make help` to see management commands readily available.

### Without Docker

You can also work without Docker, for that you'd need to use `DJANGO_SETTINGS_MODULE=wui.settings.dev` in `misc/parkour.env`, and create a python virtual environment with all the dependencies from `parkour_app/requirements/dev.txt`. For this, you may reuse the recently created virtual environment, execute: `pip install -r parkour_app/requirements/dev.txt`. Finally, load the environmental variables with `set +a; source misc/parkour.env; set -a`, and run the server with `python parkour_app/manage.py runserver_plus 0.0.0.0:8000` or run tests:

```
python parkour_app/manage.py makemigrations --no-input --check --dry-run
python -Wa parkour_app/manage.py test --buffer --failfast
```


## Version Control

1. Please create your PRs against our `develop` branch (is marked as default anyway), and have them in sync beforehand.
1. Be sure to keep `CHANGELOG.md` up-to-date with your contribution.
1. **As much as possible, refrain from committing migrations (`parkour_app/**/migrations/*`)**. Consider this a best practice that should be followed. Such a PR can leave us in a state of application where we can't load the production database anymore (as we do in our staging deployment, where new features are tried out by staff users)... This way we can keep backwards compatibility with our production database documented with these git tags.

### Creating a new version release

- [ ] Run `makemigrations`, and update fixtures with `save_initial_data`.
- [ ] Proofread updated `CHANGELOG.md` file contents, adjust release version with current date.
- [ ] Commit these changes, tag with the corresponding date.
