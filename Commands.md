# DSMRealTime Commands
The following commands are used to toggle both features of DSMRealTime:

`/synctime` - Display if sync time is currently enabled or disabled
* Optional parameters: `[enable/disable]` - Enable or disable sync time

`/syncweather` - Display if sync weather is currently enabled or disabled
* Optional parameters: `[enable/disable]` - Enable or disable sync weather

Note: Each interval that time and weather are updated, the plugin automatically saves the current state of both features to `config.yml` in the SyncTime and SyncWeather fields respectively, so when the server is reloaded or restarted, the plugin will remember which you turned off on or prior to reloading/restarting.