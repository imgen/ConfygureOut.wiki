There are 4 ways to configure a property to be associated with a certain configuration source

1. No configuration at all. This will use the default configuration source. Default configuration source by default is the first registered configuration source. You can explicitly configure it by passing a `defaultSourceName` parameter to `BaseConfiguration` constructor ` or set `DefaultSourceName` property.

2. Use `ConfigurationSourceAttribute` and auto property. Just like below

>`[ConfigurationSource("ConfigR", Key = "ApiUrl", IsSensitive = false)]`

>`public string ApiUrl { get; set; }`

>`Key` and `IsSensitive` are optional. By default, `Key` is the same as the property name. `IsSensitive` defaults to `false`. If `IsSensitive` is true, meaning this configuration should not be exposed. This also requires the property to be writable, meaning having a property setter. 

3. Use `ConfigurationSourceAttribute`, pull mode and hot load. Just like below

>`[ConfigurationSource("EnvironmentVariable",
            "DB_CONNECTION_STRING", IsSensitive = true)]`

>`public string DbConnectionString => PullConfigurationValueFromSource<string>()`

> For this to work, the specified `Configuration Source` must support `HotLoad` which basically means no need to do a lengthy loading process before getting the configuration values. 

4. Use `NonConfigurableAttribute` to ignore a property

>`[NonConfigurable]`

>`public string NotConfig { get; set; }`