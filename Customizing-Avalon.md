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

# Customizing Avalon with your studio config (issue #14)

There are quite a few ways you can customize how Avalon behaves so you can adjust it to your needs. In essence Avalon **core** provides the shell of tools to work with and the **config** defines the workflow of your pipeline.

### Implementing Creators

The Creator is used to define "collections" in your work file to prepare them for publishing. This is usually persistent data that saves with your scene, so that when anyone opens your scene later the output remains consistent. It also eases workflows for batch publishing.

**TODO**

### Implementing Loaders

Loaders define what types of published you content you can load and manage in the application, without these Loader plug-ins in your config there will be no actions to perform within Avalon's [Loader](tools/#loader).

**TODO**

### Implementing Pyblish (Publishing) plug-in

Publishing in Avalon is done through [Pyblish](https://pyblish.com/) allowing a consistent and foolproof way of collecting, validating, extracting and integrating data from a Work File to Published data in Avalon.

For an overview of how to create Pyblish plug-ins you can [learn more about creating a consistent publishing pipeline using the Pyblish documentation](https://learn.pyblish.com/).

# Creating a new Avalon host integration (issue #13)

Each host integration requires some specific implementation details to be a valid Avalon integration.

The barebones for a Host integration can be found in `getavalon/avalon_stubs/host` **TODO: Create this stub template, for now see [this](https://github.com/getavalon/core/commit/2c968468215e544e6eeeedb70e689efc858d8652)**

In essence it comes down to:

1. Create a folder the host in `avalon/` exposed as a Python package by adding a `__init__.py` file. Like `avalon/maya/__init__.py` and `avalon/houdini/__init__.py`.
2. Expose an `install()` and `uninstall()` method. It's recommended import the functions from another module inside the hosts' folder like is done [here](https://github.com/getavalon/core/blob/master/avalon/houdini/__init__.py#L2) - usuall from a file called `pipeline.py` which implements the integration details.

4. Set up the [Work Files API for the Host](https://github.com/getavalon/core/blob/master/avalon/tools/workfiles/README.md#implementing-a-new-host-integration-for-work-files) otherwise the Work Files tool will not work. 
