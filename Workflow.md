Some minor notes on Workflow with colorbleed-config. _Will move to extended documentation at some point._



## Rendering

The Colorbleed-config supports rendering in Maya and is relatively renderer-agnostic so should work with most renderers. It has been tested and used with V-Ray (vrayformaya), Redshift and Arnold (mtoa).

#### Submitting renders to Deadline

To submit your renders the first thing you'll need to do is create a "renderglobalsDefault" instance. This is what the pipeline uses to recognize it needs to process the renderlayers for submission at publish time.

You can create it through:

- `Colorbleed > Rendering > DL Submission Settings UI` (**recommended**, as this allows to customize how your scene gets submitted)
- OR `Avalon > Create.. > Render Globals`

With the render globals created you can do `Avalon > Publish..` to start submitting your scene.

#### Rendering multiple cameras per layer

With [the support for multiple cameras per renderlayer](https://github.com/Colorbleed/colorbleed-config/pull/237) it is now possible to submit a single layer with multiple cameras. To do this:

1. Ensure multiple cameras are set as renderable in the layer.
2. Update the "filename" prefix to support multiple cameras. _The easiest trick is to run "Publish" and validate, likely it will fail on "Filename Prefix", right click it and press repair._
3. Submit your render.

It's important to understand that the resulting published subset will be prefixed with the camera name. As such, it's good to ensure your camera name/hierarchy is as you expect them on the first submission and keep them the same over time.