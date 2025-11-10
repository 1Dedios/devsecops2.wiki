# Python Init & Version Lock

1. first had to install correct pyenv version of 3.14 with `pyenv install <python-version>` 
2. I then setup local version for project with `pyenv local <python-version>`
3. then set local to a virtual env - `pyenv local <python-env-name>` - now the environment activates automatically when entering the directory.
4. now when i run `python —version` it points to 3.14.0
5. installed cfn-lint with `pip install cfn-lint` 
6. saved dependencies `pip freeze > requirements-dev.txt
