I appreciate development continuing on this. Would it be possible to open a bug tracker?  This is what I'm getting when I try to start homebridge with your version of isy-js now:

<pre>TypeError: this.device.getCurrentDoorWindowState is not a function
    at ISYGarageDoorAccessory.getSensorState (/usr/local/lib/node_modules/homebridge-isy-js/src/ISYGarageDoorAccessory.js:28:32)
    at new ISYGarageDoorAccessory (/usr/local/lib/node_modules/homebridge-isy-js/src/ISYGarageDoorAccessory.js:12:18)
    at isy.initialize (/usr/local/lib/node_modules/homebridge-isy-js/src/ISYPlatform.js:141:41)
    at ISY.finishInitialize (/usr/local/lib/node_modules/homebridge-isy-js/node_modules/isy-js/lib/isy.js:421:9)
    at loadVariables (/usr/local/lib/node_modules/homebridge-isy-js/node_modules/isy-js/lib/isy.js:620:30)
    at Request.restler_1.get.on (/usr/local/lib/node_modules/homebridge-isy-js/node_modules/isy-js/lib/isy.js:469:21)
    at emitTwo (events.js:126:13)
    at Request.emit (events.js:214:7)
    at Request._fireSuccess (/usr/local/lib/node_modules/homebridge-isy-js/node_modules/restler/lib/restler.js:229:10)
    at /usr/local/lib/node_modules/homebridge-isy-js/node_modules/restler/ler.js:161:20
</pre>

Reverting to the rodtoll version fixes this problem.