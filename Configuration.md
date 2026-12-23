⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Meater",
   "credentials": {
      "email": "your-meater-email",
      "password": "your-meater-password"
   },
   "platform": "Meater"
}
```

- ⚠️ The `"platform": "Meater"` line **must not** be changed
- Use your MEATER Cloud account credentials - probes must be connected via the MEATER app for the cloud to see them.

## Credentials (`credentials`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `email` | `string` | - | email |
| `password` | `string` | - | Password |
| `token` | `string` | - | Token |
| `notice` | `string` | `Keep your tokens a secret!` | Notice |

## Options (`options`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `devices` | `array` | - |  |
| `refreshRate` | `number` | - | Indicates the number of seconds between polls of the Meater service. |
| `logging` | `string` | `default` | None turns off all messages from this plugin. Standard shows normal activity, warnings and errors. Debug adds detailed messages, and is what to use when reporting a problem. Default behaves the same as Standard, and also shows debug messages when Homebridge's own debug mode is on. |
| `enableMatter` | `boolean` | `true` | Uses Matter automatically when Homebridge v2.0 Matter support is available. Disable this to force HAP-only behavior. |
| `allowInvalidCharacters` | `boolean` | `false` | Keep accessory names exactly as the provider reports them. Without this, characters HomeKit does not accept are stripped out and the change is reported in the log. |
