There are 5 ways to configure a property to be associated with a certain configuration source

1. No configuration with auto property, like below. 

>`public string BaseUrl { get; set; }`

* This will use the default configuration source. Default configuration source by default is the first registered configuration source. You can explicitly configure it by passing a `defaultSourceName` parameter to `BaseConfiguration` constructor ` or set `DefaultSourceName` property.

2. Attribute-less configuration with pull mode and [HotLoad](https://github.com/imgen/ConfygureOut/wiki/HotLoad-feature). Like below

>`public string BaseUrl => PullConfigurationValueFromSourceWithDefault<string>("http://localhost")`

* For this to work, the default configuration source must support [HotLoad](https://github.com/imgen/ConfygureOut/wiki/HotLoad-feature).
* When the type of the default value is different from the property type, the type of the default value instead of property type will be used to pull the value, like below
>`public string MaxParameterCount => int.Parse(PullConfigurationValueFromSourceWithDefault<string>("1"))`

3. Use `ConfigurationSourceAttribute` and auto property. Just like below

>`[ConfigurationSource("ConfigR", Key = "ApiUrl")]`

>`public string ApiUrl { get; set; }`

* `Key` parameter is optional. By default, `Key` is the same as the property name. Alternatively, you can use `[ConfigurationKey("SomeKey")]` to specify the `Key`. This way of configuration also requires the property to be writable. 

4. Use `ConfigurationSourceAttribute`, pull mode and [HotLoad]([HotLoad](https://github.com/imgen/ConfygureOut/wiki/HotLoad-feature)). Just like below

>`[ConfigurationSource("EnvironmentVariable", Key = "DB_CONNECTION_STRING")]`

>`public string DbConnectionString => PullConfigurationValueFromSource<string>()`

* For this to work, the specified `Configuration Source` must support [HotLoad](https://github.com/imgen/ConfygureOut/wiki/HotLoad-feature).

5. Use `NonConfigurableAttribute` to ignore a property

>`[NonConfigurable]`

>`public string NotConfig { get; set; }`

At last, you can use `[Sensitive]` attribute to indicate a certain configuration entry has sensitive data and should not be exposed.