`ConfygureOut` supports two modes of getting configurations into properties on the configuration target. 

The first mode is pull mode. In this mode, the `Configuration Target` explicitly pull configuration values from its sources. 

The other mode is push mode. Meaning that a `Configuration Source` push its values onto a `Configuration Target`. The latter is particularly useful to allow auto reload of configurations when the `Configuration Source` changes, such as the configuration file is changed by user.  Checkout the [ConfygureOut.Sources.ConfigRSource project](https://github.com/imgen/ConfygureOut/tree/master/src/ConfygureOut.Sources.ConfigRSource) for example implementation of push mode. 