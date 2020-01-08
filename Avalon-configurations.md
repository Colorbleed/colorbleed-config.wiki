## Avalon Studio Configurations

The [`colorbleed-config`](https://github.com/Colorbleed/colorbleed-config) isn't the only studio configuration for Avalon out there. In fact, quite a decent amount of others are being developed of which some are also public. Here are some links to help you find them:

- [Moonshine VFX - Reveries config](https://github.com/MoonShineVFX/reveries-config)
- [Submarine - Sonar config](https://gitlab.com/jasperges/sonar)
- [Getavalon - Ava config (vanilla example, not maintained)](https://github.com/getavalon/config)
- [Pypeclub - Pype config](https://github.com/pypeclub/pype) (this might need a special avalon core, see [pype.club](https://pype.club/))
- [Mindbender - Polly config (old, not maintained)](https://github.com/mottosso/mindbender-config)

For a more thorough list of studios, have a look at [*Who is using Avalon?*](https://getavalon.github.io/2.0/overview/#who-is-using-avalon) in the Avalon overview.

### Installing a custom studio config

Installing any custom studio config with Avalon trivial.

1. All that's needed is to have the Config Python package on your `PYTHONPATH` so it's accessible to Python. 
2. Let Avalon know you want that particular on by setting an environment variable to its name: `AVALON_CONFIG`, for example `colorbleed`