## Usage
To use famapy, any user can assume different roles.


## Usage

### Create new plugins with the provide generator tool

FaMaPy framework provides a tools to generate structure for new plugins.

The tools is `famapy_admin.py`

You can create a new plugins with the next command:

```
famapy_admin.py --path PLUGIN_PATH NAME_PLUGIN EXTENSION_PLUGIN
# Example
famapy_admin.py --path /home/user/famapy-plugin1 plugin1 plug1
```

### Install existing plugins

The known plugins that you can install with pip are:

```
famapy-fm
famapy-sat
```

NOTE: If you have a new plugins and this plugins not appear in previous list, you can send a PR to add it.


### Command line CLI and HTTP API

With the hug python library, we have created two different endpoints:

* Command line CLI
* HTTP API

For execute the command line:

```
hug -f famapy/endpoint/diverso-lab.py -c help
# Example
hug -f famapy/endpoint/diverso-lab.py -c get_plugins
hug -f famapy/endpoint/diverso-lab.py -c get_operations_by_plugin
hug -f famapy/endpoint/diverso-lab.py -c use_operation_from_fm_file famapy.metamodels.pysat_metamodel Valid test.xml
```

For execute the HTTP API:

```
hug -f famapy/endpoint/diverso-lab.py  # mount the endpoint in port 8000
# Doc: hug generate doc in json when you access to no exist endpoint
http://localhost:8000/example/
# Example
http://localhost:8000/v1/get-plugins/
http://localhost:8000/v1/get-operations/famapy.metamodels.pysat_metamodel/
```

Extra: If you want expose your api at the world, you can use ngrok:

```
ngrok http 8000
```

### Manual operations and transformations from installed plugins

FaMaPy provides a discover to facilitate the operations with the installed plugins

IMPORTANT NOTE: this repository not work without metamodels, you need to install some metamodels

You can take a look to the execution at:

[![asciicast](https://asciinema.org/a/366394.svg)](https://asciinema.org/a/366394)


# As an end user

# As a developer