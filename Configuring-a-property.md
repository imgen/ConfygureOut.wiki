There are 5 ways to configure a property to be associated with a certain configuration source

1. No configuration with auto property, like below. 

>`public string BaseUrl { get; set; }`

This will use the default configuration source. Default configuration source by default is the first registered configuration source. You can explicitly configure it by passing a `defaultSourceName` parameter to `BaseConfiguration` constructor ` or set `DefaultSourceName` property.

2. No configuration with pull mode and `HotLoad`. `HotLoad` feature enables the ability to read configuration on demand without pre-load step. Like below

>`public string BaseUrl => PullConfigurationValueFromSource<string>( defaultValue: "http://localhost" )`

For this to work, the default configuration source must support `HotLoad` which basically means no need to do a lengthy loading process before getting the configuration values, such as environment variables, etc.

3. Use `ConfigurationSourceAttribute` and auto property. Just like below

>`[ConfigurationSource("ConfigR", Key = "ApiUrl", IsSensitive = false)]`

>`public string ApiUrl { get; set; }`

>`Key` and `IsSensitive` are optional. By default, `Key` is the same as the property name. `IsSensitive` defaults to `false`. If `IsSensitive` is true, meaning this configuration should not be exposed. This also requires the property to be writable, meaning having a property setter. 

4. Use `ConfigurationSourceAttribute`, pull mode and hot load. Just like below

>`[ConfigurationSource("EnvironmentVariable", Key = "DB_CONNECTION_STRING", IsSensitive = true)]`

>`public string DbConnectionString => PullConfigurationValueFromSource<string>()`

> For this to work, the specified `Configuration Source` must support `HotLoad` which basically means no need to do a lengthy loading process before getting the configuration values, such as environment variables, etc.

5. Use `NonConfigurableAttribute` to ignore a property

>`[NonConfigurable]`

>`public string NotConfig { get; set; }`