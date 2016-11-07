1) In auth.json, set `DevicePlatform` to `"ios"` and `DevicePackageName` to `"random"`, and save the file.
```
  "DeviceConfig": {
    "DevicePlatform": "ios",
    "DevicePackageName": "random",
```

2) Next start up the application and it should generate the iOS device settings. 

3) After you start the application once, you should change `DevicePackageName` to `"custom"` so that it doesn't keep generating new data each time you start the bot.