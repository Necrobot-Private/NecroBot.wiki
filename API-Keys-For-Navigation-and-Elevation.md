# API Keys for Navigation and Elevation

## Navigation

Navigation system:
The navigation system has a priority queue that it goes through to find the next best navigation strategy. If a strategy fails, it will be blacklisted for the next hour.

Google -> Mapzen -> Yours -> Default Walking

The human navigation strategies we support now are:

1. Google (requires a key, limit of 2500 requests per day per IP address)
1. Mapzen (requires a key, no API limits)
1. YOURS (no key required)

## Getting API Keys

### Google APIs
https://console.developers.google.com/apis

Enable key for both Google Maps Directions API and Google Maps Elevation API.  You can use the same key for both services, but you need to enable for both first.
![google-apis](https://cloud.githubusercontent.com/assets/48643/18518862/83e07f54-7a56-11e6-87b2-c090a15ac562.jpg)

### Mapzen
https://mapzen.com/developers/

Get separate keys for Turn by Turn and Elevation
![mapzen-apis](https://cloud.githubusercontent.com/assets/48643/18518961/edf2b4c0-7a56-11e6-85ce-41a1b8bf2655.jpg)

