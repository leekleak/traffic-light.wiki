# Permissions

Updated: v4.0-beta1

## Core permissions

| Permission | Used for |
|---|---|
| `ACCESS_NETWORK_STATE` | --- |
| `FOREGROUND_SERVICE` | --- |
| `FOREGROUND_SERVICE_SPECIAL_USE` | --- |
| `POST_NOTIFICATIONS` | --- |
| `POST_PROMOTED_NOTIFICATIONS` | Permission for live notifications |
| `SYSTEM_ALERT_WINDOW` | Required for overlay. |
| `RECEIVE_BOOT_COMPLETED` | Restarts notification and widget updater services |
| `VIBRATE` | --- |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | --- |
| `PACKAGE_USAGE_STATS` | Reads all the app usage data. |

## Full and Google Play versions only

| Permission | Used for |
|---|---|
| `INTERNET` | Required for iPerf3 to work |
| `ACCESS_LOCAL_NETWORK` (Android 16+) | Required to reach other hosts on network. |
| `ACCESS_FINE_LOCATION` (Android 11- only) | Required to read the device's local IP address on Android 11 and below. Permission not requested on newer versions. |
| `ACCESS_WIFI_STATE` (Android 11- only) | Same as previous. |

## Full version only

| Permission | Used for |
|---|---|
| `SHIZUKU` | Multi-sim detection |
