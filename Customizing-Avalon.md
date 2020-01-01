This page is *WORK IN PROGRESS* and should not be used as a decent reference.

---

# Setting up Avalon

### Installing and uninstalling Avalon in a host application.

To initialize Avalon one must always run `avalon.api.install` with the host of choice, for example `maya`:
```python
from avalon import api, maya

api.install(maya)
```

Upon calling `api.install()` Avalon will initialize the connection with the database and trigger the installation of the Application's integration, in this case: `avalon.maya.install`.

Usually the Application integrations come with a setup that initialize Avalon for you, e.g. [`userSetup.py` for Maya](https://github.com/getavalon/core/blob/master/setup/maya/userSetup.py), [`123.py` for Houdini](https://github.com/getavalon/core/blob/master/res/houdini/123.py) and [`menu.py` for Nuke](https://github.com/getavalon/core/blob/master/setup/nuke/nuke_path/menu.py). They differ as each has to match what the host application offers as an API to trigger Python code on startup. Usually the startup scripts end up being as simple as the `api.install(maya)` example seen above.

The API allows to uninstall the integration through `api.uninstall()` however there is usually no reason to call this unless you want to explicitly remove the integration in the current session. The host applications should close down fine *without* an explicit call to `api.uninstall()`.


---

# Customizing Avalon with your studio config (issue #14)

There are quite a few ways you can customize how Avalon behaves so you can adjust it to your needs. In essence Avalon **core** provides the shell of tools to work with and the **config** defines the workflow of your pipeline.

## Avalon Plug-ins

Avalon allows to define *plugins* to define the behavior for your pipeline. Usuaully these boil down to three different 

### Creators

The Creator is used to define "collections" in your work file to prepare them for publishing. This is usually persistent data that saves with your scene, so that when anyone opens your scene later the output remains consistent. It also eases workflows for batch publishing.

**TODO Example Usage**

### Loaders

Loaders define what types of published you content you can load and manage in the application, without these Loader plug-ins in your config there will be no actions to perform within Avalon's [Loader](tools/#loader).

_Loaders are used by the loader tool and `api.load`, `api.remove`, `api.switch`, `api.update`_

**TODO Example Usage**

### Pyblish (Publishing)

_These plug-ins are used by Pyblish on Publishing and can also be triggered using the `pyblish` api, e.g. `pyblish.util.publish()`_

Publishing in Avalon is done through [Pyblish](https://pyblish.com/) allowing a consistent and foolproof way of collecting, validating, extracting and integrating data from a Work File to Published data in Avalon.

For an overview of how to create Pyblish plug-ins you can [learn more about creating a consistent publishing pipeline using the Pyblish documentation](https://learn.pyblish.com/).

**TODO Example Usage**

### Actions or Applications

_These are used by the separate [Avalon Launcher](https://github.com/getavalon/launcher) tool._

Avalon allows you to customize what Applications or more generic Actions you can run from the Launcher. The launcher is basically a user interface for these Actions.

[Applications](https://github.com/getavalon/core/blob/d380d88861764a1a53e49de5a7066f1f6de313e5/avalon/pipeline.py#L313) are a subclass of [Actions](https://github.com/getavalon/core/blob/d380d88861764a1a53e49de5a7066f1f6de313e5/avalon/pipeline.py#L232) and thus inherit the same functionality. However they additionally provide the basis for how the Launcher loads its `.toml` files. [Each `.toml` file is basically parsed and a Application type is created for it.](https://github.com/getavalon/launcher/blob/1cec0a92e6af6e627072486d3f38bd53786981b3/launcher/lib.py#L56L98)

**TODO Example Usage**

---

# Creating a new Avalon host integration (issue #13)

Each host integration requires some specific implementation details to be a valid Avalon integration.

**TODO: Create this stub template, for now see [this](https://github.com/getavalon/core/commit/2c968468215e544e6eeeedb70e689efc858d8652)** ~The barebones for a Host integration can be found in `getavalon/avalon_stubs/host`~

In essence it comes down to:

1. Create a folder the host in `avalon/` exposed as a Python package by adding a `__init__.py` file. Like `avalon/maya/__init__.py` and `avalon/houdini/__init__.py`.

2. Expose an `install()` and `uninstall()` method. It's recommended import the functions from another module inside the hosts' package like is done [here](https://github.com/getavalon/core/blob/master/avalon/houdini/__init__.py#L2). Usually Avalon host integration import from a file called `pipeline.py` which then implements the integration details.

4. Set up the [Work Files API for the Host](https://github.com/getavalon/core/blob/master/avalon/tools/workfiles/README.md#implementing-a-new-host-integration-for-work-files) otherwise the Work Files tool will not work. 
