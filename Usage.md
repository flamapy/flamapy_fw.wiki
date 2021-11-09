## Usage
To use famapy, any user can assume different roles. In this wiki page, we organize the content by the two main roles.
### Install existing plugins

In both scenarios is required that you install the famapy analysis tool using pip. 
```
pip install famapy # To install the framework
pip install famapy-fm # To install the feature model metamodel
pip install famapy-sat # To install the sat solver
```

Also you can install everything from a single line by executing

```
pip install famapy famapy-fm famapy-sat
```

NOTE: If you have a new plugins and this plugins not appear in previous list, you can send a PR to add it.

## As an end user
As an end user you might be interested on executing your analysis either from the command line or from your python script.

### From the command line. 
The execution from the command line is relying on the hug python module. So we will need to install it. 

```
pip install hug
```

After hug is installed we have to clone famapy core source code:

```
git clone https://github.com/diverso-lab/core
``` 

Then we can run this command:

```
hug -f core/famapy/endpoint/diverso-lab.py -c use_operation_from_file Valid <path to the serialization of the feature model e.g. test.xml>
```
### From a user python script.
To execute a simple operation in our script we should import the module and simply call the operation. For example

```
from famapy.core.discover import DiscoverMetamodels # This loads the tool in the python execution environment
dm = DiscoverMetamodels() # Instantiate the class
result = dm.use_operation_from_file(operation, filename) # This launch the operation and stores the result on the result variable
```
Then you can printout the result or perform any other operation on it. 

## As a developer

As a developer you might be interested on using a rest api to consume or analyze your feature models. For that, make sure that you have installed the plugins using pip and simple start a REST API SERVER as showin in the following instructions. 

### Command line CLI and HTTP API

With the hug python library, we have created two different endpoints:

* Command line CLI
* HTTP API

For execute the command line:

```
hug -f famapy/endpoint/diverso-lab.py -c help
# Example
hug -f famapy/endpoint/diverso-lab.py -c get_plugins
hug -f famapy/endpoint/diverso-lab.py -c get_operations_name_by_plugin fm_metamodel
hug -f famapy/endpoint/diverso-lab.py -c use_operation_from_file Valid test.xml
```

For execute the HTTP API:

```
hug -f famapy/endpoint/diverso-lab.py  # mount the endpoint in port 8000
# Doc: hug generate doc in json when you access to no exist endpoint
http://localhost:8000/example/
# Example
http://localhost:8000/v1/get-plugins/
http://localhost:8000/v1/get-operations/pysat_metamodel/
http://localhost:8000/v1/use-operation-from-file/Valid/test.xml
```

Extra: If you want expose your api at the world, you can use ngrok (https://ngrok.com/):

```
ngrok http 8000
```

### Manual operations and transformations from installed plugins

FaMaPy provides a discover to facilitate the operations with the installed plugins

IMPORTANT NOTE: this repository wont not work without metamodels, you need to install some metamodels

You can take a look to the execution at:

[![asciicast](https://asciinema.org/a/366394.svg)](https://asciinema.org/a/366394)


