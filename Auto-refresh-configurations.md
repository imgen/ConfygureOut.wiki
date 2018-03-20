At registration of `Configuration Sources`, one can specify a `refreshInterval` parameter for a given `Configuration Source` which tells the `Configuration Manager` how often the manager should refresh the configuration properties of that `Configuration Source`. 

Usually you only need to do this to those configuration sources that doesn't support [HotLoad](https://github.com/imgen/ConfygureOut/wiki/HotLoad-feature) or [AutoPushOnChange](https://github.com/imgen/ConfygureOut/wiki/AutoPushOnChange-feature). 

After the configurations of `refreshInterval`, you need to call `StartAutoRefresh` method to actually start the auto refresh. `StopAutoRefresh` will stop the auto refresh.