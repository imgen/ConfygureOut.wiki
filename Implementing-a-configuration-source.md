There are two things to do to implement a configuration source. 

1. Define a class that inherits from `BaseConfigurationSource` and implement the corresponding methods. You can find three examples at following locations: [ConfigRSource.cs](https://github.com/imgen/ConfygureOut/blob/master/src/ConfygureOut.Sources.ConfigRSource/ConfigRSource.cs), [EnvironmentVariableSource.cs](https://github.com/imgen/ConfygureOut/blob/master/src/ConfygureOut.Sources.EnvironmentVariableSource/EnvironmentVariableSource.cs) and [AppSettingsSource.cs](https://github.com/imgen/ConfygureOut/blob/master/src/ConfygureOut.Sources.AppSettingsSource/AppSettingsSource.cs)

2. Define an extension methods on `BaseConfiguration` that adhere to the `UseXXX` idiom. This method will be used to register the previous implemented configuration source. For example

    ```
    public static class ConfigRUseExtension
    {
        public static BaseConfiguration UseConfigR(
            this BaseConfiguration configuration,
            string configFilePath = null,
            bool autoReloadOnFileChange = false,
            string sourceName = null)
        {
            var configRSource = new ConfigRSource(configFilePath, 
                                                      autoReloadOnFileChange, 
                                                      sourceName);
            configuration.RegisterConfigurationSources(configRSource);
            return configuration;
        }
    }
    ```
    A full example can be found at [ConfigRUseExtension.cs](https://github.com/imgen/ConfygureOut/blob/master/src/ConfygureOut.Sources.ConfigRSource/ConfigRUseExtension.cs)
