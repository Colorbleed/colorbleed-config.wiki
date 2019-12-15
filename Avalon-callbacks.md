## Avalon Callbacks

Using `avalon.api.on("save", fn)` or `open`, `new`, you can set up callbacks for specific moments a Host will be doing something, for example saving or opening a scene or creating a new scene.

You can see some being installed in our configuration for Maya [here](https://github.com/Colorbleed/colorbleed-config/blob/13842d313f5ccb4875a0a5c294e117a3b3cba1ca/colorbleed/maya/__init__.py#L46) (*note that it has `avalon.api` imported as `avalon`)

### Examples

Some examples of that in the Colorbleed config can be found here:

- [Show a pop-up on scene open when there's any outdated content](https://github.com/Colorbleed/colorbleed-config/blob/13842d313f5ccb4875a0a5c294e117a3b3cba1ca/colorbleed/maya/lib.py#L1812)
- [Set scene FPS + Resolution on new scene](https://github.com/Colorbleed/colorbleed-config/blob/13842d313f5ccb4875a0a5c294e117a3b3cba1ca/colorbleed/maya/__init__.py#L186)

