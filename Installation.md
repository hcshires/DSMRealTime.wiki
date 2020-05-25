## Install DSMRealTime

Install DSMRealTime into your Spigot Minecraft Server via the following:
1. Download the .jar file from either [GitHub Releases](https://github.com/hcshires/DSMRealTime/releases) or [SpigotMC](https://www.spigotmc.org/resources/dsmrealtime.79286/)
2. Place the .jar into the /plugins folder in the server's files
3. Reload or restart your server

## Set Up DSMRealTime after reload:
Please note the setup required before DSMRealTime is ready to use:
1. Find the DSMRealTime folder that was recently generated in the /plugins folder
2. Open the config.yml inside
3. The following config options are available. All MUST be completed in order for DSMRealTime to work:
***
Global Settings

`SyncTime` - set to true or false to enable or disable the sync time feature

`SyncWeather` - set to true or false to enable or disable the sync weather feature

`World` - set to the name of your world file in your server files that will be synced with real world time and weather
***
Sync Time Settings

`Timezone` - set to the timezone that you want to sync `World` with
* Acceptable timezone formats: EST, America/Los_Angeles, and GMT-8:00, replaced with the information for your respected timezone
***
Sync Weather Settings

`APIKey` - set to the API key to use for grabbing weather data. Please view [how to generate an API key here](https://github.com/hcshires/DSMRealTime/wiki/Installation/#generate-an-openweathermap-api-key-to-use-in-dsmrealtime)

`Location` - set to the location to pull weather data from and sync to `World`
***
4. Save the config and verify the new version has been transfered to your server files
5. Reload or restart your server and enjoy DSMRealTime!

## Generate an OpenWeatherMap API Key to use in DSMRealTime
DSMRealTime uses the OpenWeatherMap API to find real-world weather information and sync your server's Minecraft weather to the API data. Note only rain and clear skies are supported in terms of weather variations. In order to provide DSMRealTime free of charge and safely, each user must generate their own API key to use:
1. Navigate to https://home.openweathermap.org/users/sign_up and create a free account
2. Click the API keys tab at the top. Here is where you can manage your active keys
3. On the right side, include a name for your new key, and click generate
4. Your newly generated key should appear in the list of keys. Copy it
5. Paste it into the corresponding config file field, remembering to include quotation marks surrounding the key
6. Save your config!

Note: OpenWeatherMap's free accounts are limited to 60 calls/minute and 1 million/month, however, if it is only used for your DSMRealTime plugin, no issues or account limits should arise. If you need additional keys, the same process can be repeated as many times as needed.

### Additional Notes:
* DSMRealTime 1.0.0-beta.1 does NOT come with ready-to-use permission nodes. If your server is public or server security is an issue, please consider waiting to implement DSMRealTime until permission support is released in beta.2
* DSMRealTime has only been tested for 1.15 and legacy versions (prior to 1.13) are NOT supported. Use caution and proceed at your own risk when using this plugin with versions other than 1.15 (although official 1.13 and 1.14 support will arrive eventually)