Welcome to the core wiki!

# Generate pip package

Follow steps to Test Pypi: https://packaging.python.org/tutorials/packaging-projects/

The next step are similar, but use the official Pypi:

1. Create setup.py
2. Update wheel and setuptools: `python3 -m pip install --upgrade setuptools wheel`
3. Generate dist folder with distributing files: `python3 setup.py sdist bdist_wheel`
4. Register user in pypi: https://pypi.org/account/register/
5. Create API Token in pypi web (inside accounts settings)
6. With generated token, create the ~/.pypirc how to say the previous step
6. Install twine (tools to upload the distribution package): `python3 -m pip install --upgrade twine`
7. Run twine and upload files: `python3 -m twine upload --repository pypi dist/*`
8. We can install our package: pip install famapy


# Steps to create new version

1. Create new git tag

```
git tag -a vX.Y.Z -m "build: release X.Y.Z"
git push --tags
```

2. Add changelog in [releases](https://github.com/diverso-lab/core/releases)

3. Update Pypi package

```
# With the clean repository and previous steps finished
python3 setup.py sdist bdist_wheel
python3 -m twine upload --repository pypi dist/*
```