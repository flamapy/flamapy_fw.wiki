### Basic

The prefered way of installation is to relying on the python pip package manager(Pypi: https://pypi.org/project/famapy/).

You need python version 3.9+

To install the core you can perform a

```
pip install famapy
```
but remember that to execute analysis operation you might need some other repositories. For example, to perform [AAFM](https://isa-group.github.io/aafm-quo-vadis/) over feature models you might also install

```
pip install famapy-fm famapy-sat
```
This will install both, the plugin that enables support for feature models and the plugin that install SAT support. 


### Advanced
You might also want to install without relying on any package manager, to do that, simply clone each repository of the organization and execute its install. For example, to install the core you might need to execute:
```
git clone https://github.com/diverso-lab/core
python setup.py install
```
