## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Meater` and install the `@homebridge-plugins/homebridge-meater` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-meater
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your MEATER Cloud credentials.

1. Download the MEATER app on the App Store or Google Play Store and register a MEATER account.
2. Enter your MEATER account e-mail and password in the plugin settings.
3. Click **Save** and restart Homebridge.
   - Your probe must have done at least one cook while connected to MEATER Cloud, and must be connected through the MEATER app or a MEATER Block.
   - Connect the probe before Homebridge starts, or restart Homebridge after connecting it.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your MEATER probes *should* be added to your Homebridge instance when connected via the MEATER app.

Turn on the **Cook Refresh** switch when you start cooking. Temperatures only update while it is on.
