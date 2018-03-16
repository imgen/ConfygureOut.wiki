At registration of `Configuration Sources`, one can specify a `refreshInterval` parameter for a given `Configuration Source` which tells the `Configuration Manager` how often the manager should refresh the configuration properties of that `Configuration Source`. Usually you only need to do this to those configuration sources that doesn't support `HotLoad` or `AutoPushOnChange`. 

You might ask, what's `HotLoad`? It is a feature of `Configuration Source` that allows the `Configuration Target` to load configuration values on demand without lengthy loading process. 

What is `AutoPushOnChange` then? It means that the said `Configuration Source` can automatically detect new changes and push new configuration values onto `Configuration Target`. 