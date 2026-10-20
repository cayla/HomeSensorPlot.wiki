# HomeSensorPlot Privacy Policy
Last updated: October 20, 2026

HomeSensorPlot is a personal Mac utility that reads HomeKit sensor data on your Mac, stores it locally, and can chart it. It is not a cloud service.

## What data the app uses
HomeKit / Home data
With your permission, the app reads sensor-related HomeKit characteristics (for example temperature, humidity, contact, motion) so it can record and chart them. That data stays in a local database on your Mac (in the app’s container). It is not uploaded to our servers — we do not operate an account or analytics backend for this app.

## Location
If you enable outdoor weather on the Temperature chart, the app may use your Mac’s location (When In Use) to request local outdoor temperature from Open-Meteo. Location is used for that purpose on your device; we do not receive or store it on a server we run.

## Optional IP geolocation
If outdoor weather is on and you explicitly enable “Allow IP geolocation fallback,” the app may call a third-party IP geolocation service (geojs.io) to estimate coordinates when system location is unavailable. This is off by default.

## Optional localhost metrics
If you enable the Prometheus exporter in Settings, the app may expose recent sensor readings on your Mac at 127.0.0.1 only (loopback). That is for tools you run on the same machine. It is off by default and is not a public internet service.

## What we do not do
* No user accounts or sign-in to us
* No advertising
* No selling personal data
* No third-party analytics / tracking SDKs in the app
* No upload of your HomeKit history to a HomeSensorPlot server (there isn’t one)

## Third-party services the app may contact
* Open-Meteo — outdoor temperature for the chart (when that feature is enabled)
* geojs.io — only if you turn on IP geolocation fallback

Those services have their own terms and privacy policies. HomeKit stays within Apple’s Home / HomeKit frameworks on your devices.

## Data retention and deletion
Sensor history is stored locally and pruned by the retention setting in the app (default 60 days). Uninstalling the app removes its container data (including the local database), subject to normal macOS behavior.

## Children
The app is not directed at children and does not knowingly collect data from children online as an online service.

## Changes
We may update this policy if the app’s behavior changes. The “Last updated” date at the top will change when we do.

## Contact
Questions about this policy -- Open an issue!