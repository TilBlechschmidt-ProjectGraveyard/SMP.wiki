### Events:

**Load**
```
var cfg = null
var programCfg = null;

module.exports = {

  load: function (pluginConfig, programConfig, callback) {
    cfg = pluginConfig;
    programCfg = programConfig;
    //Do things like setting up GPIOs, starting services etc.
    callback();
  }

}
```
In case an error occurs in your load function you can call the callback with either `true` or a `String`. You don't need to print out the error yourself its handled by the main script.


**Unload**
```
module.exports = {
  unload: function (callback) {
    //Do things like resetting GPIOs, stopping services etc.
    callback();
  }
}
```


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
You can define each network channel that your plugin needs in the `channel` object and set the value to a `function` that gets called whenever a message is received.