First you need to install:
* git
* nodeJS
* wiringPi (in case you want to use the gpio plugin)

Then:
* Run `git clone https://github.com/TheMegaTB/smartHome.git && cd smartHome`
* Install packages by executing `npm install`
* Finally you need to add this `"main": "lib/AnyMesh.js"` in the second last line of `node_modules/anymesh/package.json`
  * In case you are on Linux (or use GNU sed) you can just run ./fixAnyMesh.sh
* To start smartHome `node lib/smartHome.js`

Startup options:
`--debug logLevel` - Overwrite the log level defined in settings.json
