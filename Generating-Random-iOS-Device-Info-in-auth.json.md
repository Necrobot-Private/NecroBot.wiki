In auth.json, set `DevicePlatform` to `"ios"` and `DevicePackageName` to `"random"`, and save the file.
```
  "DeviceConfig": {
    "DevicePlatform": "ios",
    "DevicePackageName": "random",
```

Next start up the application and it should generate the iOS device settings. Note that after than you should change `DevicePackageName` to `"custom"` so that it doesn't keep generating new data each time you start the bot.