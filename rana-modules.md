# Rana modules

Rana provides a number of modules to make interfacing with Rana easier and more convenient. Previously we have used the Event, Movement and Statistic module. 
Modules are always initialized by assigning a value to the path of the module. E.g

```Lua
Event = require "ranalib_event"
```

If the module is placed in `<rana_install_dir>/modules` or in the agent directory the module name can be provided directly. Otherwise the path must be absolute.

Modules are updated during run-time, on each instantiation, so there is no need to re-compile Rana when adding and changing modules.

## Provided Modules

Rana comes with a number of modules that are meant to provide basic support for movement, event handling, statistics etc. A full list of provided modules are listed in the [[module overview|All Module Functions ]].















 


