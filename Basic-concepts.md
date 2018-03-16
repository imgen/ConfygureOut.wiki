# Cnfiguration Target
This is the place we want to store all the configurations into. In `ConfygureOut`, this is implemented by `BaseConfiguration` class. You should inherit from this class, and define the configuration properties in that class.

# Configuration Source
The source of the configuration values. In `ConfygureOut`, this is implemented by `BaseConfigurationSource` class. To define your own `Configuration Source`, you should inherit from `BaseConfigurationSource` and override implement virtual /abstract methods `virtual Task LoadConfigurations()` and `virtual object GetConfigurationValue(string key, Type propertyType)`. `LoadConfigurations` loads the configuration values from file or web url, etc. You only need to override it when it is relative time consuming to load the configuration values. For example, for environment variables, you don't need to preload the configuration values, you just read the configuration values on demand. Same thing is true for `App.config` or `Web.config`, since the loading of them is done by .NET framework. If you don't need to override `LoadConfigurations`, you should specify the `supportsHotLoad` parameter to true to allow the `Configuration Target` to pull configuration value on demand. 

There are 3 `Configuration Source` implemented for your reference. These are

[ConfigRSource - Use ConfigR powered *.csx file as the source](https://github.com/imgen/ConfygureOut/tree/master/src/ConfygureOut.Sources.ConfigRSource)

[EnvironmentVariableSource - Get configurations from environment variables](https://github.com/imgen/ConfygureOut/tree/master/src/ConfygureOut.Sources.EnvironmentVariableSource)

[AppSettingsSource - Get configurations from AppSettings section of app.config or web.config](https://github.com/imgen/ConfygureOut/tree/master/src/ConfygureOut.Sources.AppSettingsSource)

# Configuration Manager
`Configuration Manager` is responsible to maintain a list of registered configuration sources of a particular `Configuration Target` and provide methods to pull configuration values from those sources, and start/stop auto refresh of configuration sources. In `ConfygureOut`, for convenience, `BaseConfiguration` also implements methods to do this. The manage methods are listed below

`void RegisterConfigurationSources(params BaseConfigurationSource[] sources)`

`void RegisterConfigurationSources(params (BaseConfigurationSource source, TimeSpan? refreshInterval)[] sources)`

`Task PullConfigurationsFromSource(BaseConfigurationSource source)`

`Task PullConfigurationsFromAllSources()`

`void StartAutoRefresh()`

`void StartAutoRefresh(string sourceName)`

`void StartAutoRefresh(BaseConfigurationSource source)`

`void StopAutoRefresh()`

`void StopAutoRefresh(string sourceName)`

`void StopAutoRefresh(BaseConfigurationSource source)`

