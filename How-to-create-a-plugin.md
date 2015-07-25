### Events:

**Load**
```
var cfg = null
var programCfg = null;

module.exports = {

  load: function (pluginConfig, programConfig, callback) {
    cfg = pluginConfig;
    programCfg = programConfig;
    callback();
  }

}
```


**Unload**
```
module.exports = {

  unload: function (callback) {
    callback();
  }

}
```
In case an error occurs in your load/unload function you can call the callback with either `true` or a `String`. You don't need to print out the error yourself its handled by the main script.


***

**Channel**
```
var log = require('lib/log');

module.exports = {
  channel: {

    cOne: function (msg) {
      log.plugin.debug("Channel One: " + msg);
    },

    cTwo: function (msg) {
      log.plugin.debug("Channel Two: " + msg);
    }

  }
}
```
You can define each network channel that your plugin needs in the `channel` object and set the value to a `function` that gets called whenever a message is received. A channel can only be used by one plugin and only one callback can be defined.