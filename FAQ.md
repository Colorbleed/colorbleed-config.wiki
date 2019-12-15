# FAQ

### What is your publish workflow? 

How do we *Ingest* new files?

This is done through Pyblish plug-ins that "extract" from the DCC. These plug-ins for Colorbleed-config are [here](https://github.com/Colorbleed/colorbleed-config/tree/acre/colorbleed/plugins) - where the [Maya publish plugins are here](https://github.com/Colorbleed/colorbleed-config/tree/acre/colorbleed/plugins/maya/publish). The plugins use a Pyblish order called [CVEI (Collect, Validate, Extract and Integrate)](https://github.com/pyblish/pyblish/wiki/CVEI) or [read the Pyblish Quickstart](https://learn.pyblish.com/chapters/02-quickstart.html).

Actual ingestion into the database is done through one common plugin, see the [Integrator](https://github.com/Colorbleed/colorbleed-config/blob/acre/colorbleed/plugins/global/publish/integrate.py). This creates the new version in the database and transfers the files to its version folder.

If you're looking for ingesting e.g. many footage/files given by someone and automatically batch ingesting them. Currently there's no ready tool to do so. Potentially it could be done with a Python script, but there's no toolset available to quickly let you do this. Feel free to create an [Issue](https://github.com/Colorbleed/colorbleed-config/issues) if you need it.