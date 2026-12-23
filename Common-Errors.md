Here are some of the common problems you may experience with the plugin and how to resolve them.

## Login/Startup Errors

If the plugin cannot start or log in:

- Check your MEATER Cloud credentials - *"Failed to authenticate with Meater API"* in the log means the email or password is wrong. v2.2.4 and earlier may show *"Cannot read properties of undefined (reading 'token')"* instead
- The log usually contains the exact reason. For more detail, set this plugin's **Plugin Logging Level** to **Debug**, or turn on **Homebridge Debug Mode** (Homebridge UI → Settings → Startup & Environment; a child bridge has its own Debug Mode in its child bridge settings), then restart

## Devices Not Appearing or Not Responding

- Restart Homebridge after any configuration change
- A probe only appears when the MEATER app or a MEATER Block is connected to it over Bluetooth **and** to MEATER Cloud, and the probe has done at least one cook while connected to MEATER Cloud
- The plugin only looks for probes when Homebridge starts, so restart Homebridge after connecting a new probe

## Temperatures Not Updating

- Turn on the **Cook Refresh** switch when you start cooking. Temperatures only update while it is on
- If the switch turns itself off, MEATER could not find the probe. Connect the probe, then turn the switch on again

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-meater/issues?q=is%3Aissue) - someone may have had the same problem
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-meater/issues/new/choose) and include your Homebridge log
