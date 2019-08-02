## Acre

Currently we have been dropping the `.toml` environments for our applications and have adopted [Acre](https://github.com/BigRoy/acre) for some slightly more involved environment management.

_As such the [**Acre Branch**](https://github.com/Colorbleed/colorbleed-config/tree/acre) is actually our most active branch._

The nice thing with acre is that we could define one `global.json` and `maya2018.json` instead of relying one one `.toml` file for the application that embeds all data. This allows to make it more easy to manage the environment that our full studio shares.

Additionally, it simplified how we submit our render jobs. We didn't have to pass along the explicit environment variables but we could [just pass along `global;maya2018`](https://github.com/Colorbleed/colorbleed-config/blob/abc555270937019d9e4566d2a313b8274f625318/colorbleed/plugins/maya/publish/submit_maya_render_deadline.py#L168) so that the renderfarm machines could recreate the same environment in their own way. 

That allowed [compatibility across multiple OS-es](https://github.com/BigRoy/acre#platform-specific-paths-acreparse). As `maya2018` could define a different environment for Maya on Linux blades than it would build up for Windows machines.

### Example

For example, `global.json` could contain:
```json
{
    "SERVER_P": {
        "windows": "P:",
        "linux": "/mnt/P"
    },

    "CB_PIPELINE": "{SERVER_P}/pipeline",
    
    "COLORBLEED_CONFIG": "{CB_PIPELINE}/2.1_dev/git/colorbleed-config",
    "AVALON_CORE": "{CB_PIPELINE}/2.1_dev/git/avalon-core",
    "AVALON_SETUP": "{CB_PIPELINE}/2.1_dev/git/avalon-setup",
    
    "AVALON_CONFIG": "colorbleed",
    "AVALON_LABEL": "Avalon",
    "AVALON_PROJECTS": "{SERVER_P}/Projects",
    "AVALON_DEADLINE": "http://cbserver:8082",
    "AVALON_MONGO": "mongodb://STORAGE1:27017",
    
    "AVALON_EARLY_ADOPTER": "1",

    "CGWIRE_HOST": "https://colorbleed.cg-wire.com/api",
}
```

And `maya2018.json` could contain:
```json
{
    "MAYA_VERSION": "2018",
    "MAYA_LOCATION": {
        "darwin": "/Applications/Autodesk/maya{MAYA_VERSION}/Maya.app/Contents",
        "linux": "/usr/autodesk/maya{MAYA_VERSION}",
        "windows": "C:/Program Files/Autodesk/Maya{MAYA_VERSION}"
    },

    "PATH": {
        "darwin": "{MAYA_LOCATION}/bin;{PATH}",
        "linux": "{MAYA_LOCATION}/bin;{PATH}",
        "windows": [
            "{MAYA_LOCATION}/bin",
            "C:/Program Files/Common Files/Autodesk Shared/",
            "C:/Program Files (x86)/Autodesk/Backburner/",
            "{PATH}"
        ]
    },

    "DYLD_LIBRARY_PATH": {
        "darwin": "{MAYA_LOCATION}/MacOS"
    },

    "MAYA_DISABLE_CLIC_IPM": "Yes",
    "MAYA_DISABLE_CIP": "Yes",
    "MAYA_DISABLE_CER": "Yes",
    "PYMEL_SKIP_MEL_INIT": "Yes",
    "LC_ALL": "C",

    "CB_MAYA_SHARED": "{CB_PIPELINE}/dev/apps/maya_shared/{MAYA_VERSION}",

    "XBMLANGPATH": [
        "{CB_MAYA_SHARED}/prefs/icons",
        "{XBMLANGPATH}"
    ],

    "PYTHONPATH": [
        "{CB_PIPELINE}/dev/git/maya-capture",
        "{CB_PIPELINE}/dev/git/maya-capture-gui",
        "{CB_PIPELINE}/dev/git/maya-capture-gui-cb",
        "{AVALON_CORE}/setup/maya",
        "{PYTHONPATH}"
    ],

    "COLORBLEED_SCRIPTS": "{CB_PIPELINE}/dev/git/cbMayaScripts/cbMayaScripts",

    "VRAY_USE_THREAD_AFFINITY": "0",
    "MAYA_ENABLE_LEGACY_VIEWPORT": "1",

}
```

