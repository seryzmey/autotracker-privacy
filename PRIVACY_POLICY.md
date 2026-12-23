# Privacy Policy — AutoTracker

**Effective date:** 18 December 2026
**App:** AutoTracker (package `com.seryzmey.autotracker`)
**Developer:** SeryZmey
**Contact:** sergey.kropachev@gmail.com

---

## Summary (plain language)

AutoTracker is an **offline-first** trip tracker. It records your car trips on your device and shows them on a map. **Your trips and location data are stored on your device.** We (the developer) do not run any server, do not have an account system, and never sell your location or trip data. We receive data from you only in a message that you choose to send us from the app (§5.3). The app contains no ads and no third-party analytics or advertising SDKs.

Location-derived data leaves your device in only three cases: (1) to load **map tiles** from the map provider you select (or from OpenFreeMap when MapTiler cannot serve them, see §5.1), and only to draw the map you are looking at or put into a PDF report; (2) **only if you turn on the optional “Add location to trip name” setting (off by default)**, the coordinates of a trip’s start and finish points are sent to a reverse-geocoding service to look up a street or city name (see §5.2); and (3) **only if you attach a diagnostic log to a message to the developer**, the log, which may contain coordinates, goes with that message (see §5.3).

---

## 1. Who this policy covers

This policy applies to the AutoTracker Android application published on Google Play. It explains what data the app accesses, why, where it is stored, and your choices.

## 2. Data the app collects and how it is used

All data below is stored and processed **on your device**. The only items that can leave your device are the limited requests to third-party services described in §5.1 and §5.2, a message with an optional diagnostic log that you choose to send to the developer (§5.3), and the app settings in Android’s own backup, if it is turned on (§7).

| Data | Why it is used | Where it is stored | Shared? |
|---|---|---|---|
| **Precise location (GPS/network)**, including latitude, longitude, altitude, accuracy, and device speed | To record a trip’s route, distance, speed, and altitude, and to show your position on the map | On-device database (Room/SQLite) | No |
| **Location in the background** | So a trip keeps recording while the app is in the background or the screen is off (see §3) | Same on-device database | No |
| **Derived trip statistics** (duration, average/max speed, distance, timestamps) | To display and store your trip history | On-device database | No |
| **Vehicle data via OBD-II (optional)** — vehicle speed and engine fuel flow (MAF / fuel rate) read from an ELM327 Bluetooth adapter, plus up to 16 optional live parameters that you can choose to display and record: engine speed, coolant / oil / intake-air / ambient temperatures, engine load, throttle position, fuel level, odometer, engine torque, battery and control-module voltage, intake-manifold and fuel-rail pressure, and short- and long-term fuel trims | To estimate live and average fuel consumption and to show and store engine telemetry with the trip | On-device database | No |
| **Place names (optional, off by default)** — a street / district / city text for a trip’s start and finish, looked up from their coordinates | To add the start and finish places to the automatic trip name | Result is saved in the on-device database; the coordinates sent for the lookup are described in §5.2 | **Yes — only when you enable it (§5.2)** |
| **Diagnostic logs (optional, on by default)** — app event logs that may include coordinates and place names of your trips, and the names and Bluetooth (MAC) addresses of Bluetooth devices; crash logs | Troubleshooting on your device and, if you send a log to the developer, by the developer | Local files in the app’s storage, deleted after a week by default (§7); a log you send is kept in the developer’s mailbox (§5.3) | **Only with the developer, if you attach it to a message (§5.3)** |
| **Message to the developer (only when you send one)** — the text you write, and device and app details that the app fills in (§5.3) | To answer your question and fix problems in the app | The developer’s mailbox | Only with the developer (§5.3) |

The app does **not** collect contacts, messages, photos, microphone, advertising identifiers, or personal identifiers. There is no sign-in and no user account.

## 3. Background location — prominent disclosure

AutoTracker requests **“Allow all the time” (background) location** so that a trip continues to be recorded when the app is not in the foreground — for example when the screen is off or you switch to another app. Before the system permission dialog appears, the app shows an in-app disclosure describing this use. Background location is used **only** for the trip-recording feature described in §2 and is never used for advertising, and is not shared with third parties (the only exception is the optional place-name lookup of a trip’s start and finish points, §5.2). You can decline background access and still use the app in the foreground, or change the permission later in Android Settings. Coordinates recorded in the background reach the developer only inside a diagnostic log that you choose to attach to a message (§5.3).

## 4. Bluetooth (optional features)

Bluetooth (`BLUETOOTH_CONNECT`) is used for two optional features, both **off by default**:

- **OBD-II** — the app connects to an ELM327 adapter you pair, in order to read vehicle speed, fuel flow and the other live engine values listed in §2. It becomes active only when you select an engine type and a paired adapter in Settings.
- **Automatic start by Bluetooth** — a trip starts when your device connects to a Bluetooth device you choose, for example the car’s head unit, and can stop when it disconnects.

To offer these choices, the app reads the list of devices already paired with your device; it does not search for other devices. It saves the name and Bluetooth (MAC) address of the adapter and of the devices you choose in its settings on your device (see §7 for Android’s backup of the settings). Bluetooth is used for nothing else.

## 5. Data that leaves your device

AutoTracker does not upload your trips, routes, or trip history to any server. Two features contact third-party services (§5.1, §5.2), and you can send a message to the developer (§5.3); each sends only the data described below.

### 5.1 Map tiles

To draw the map you are viewing, or the map you put into a PDF report, the app requests **map tiles** from the map you choose in Settings:

- **MapTiler** vector tiles — the default.
- **OpenFreeMap** vector tiles — used if you choose this map, and also automatically, until the app is restarted, when MapTiler refuses to serve the app (for example, when the app’s monthly request limit is used up). The app tells you when this happens.
- **OpenStreetMap** tiles (via osmdroid) — used only if you choose this map.

When a map is displayed, these tile providers necessarily receive network requests for the geographic area shown on screen (which reveals the approximate area you are viewing) and standard technical information such as your IP address, as with any online map. These providers process that data under their own privacy policies:

- OpenStreetMap Foundation: https://wiki.osmfoundation.org/wiki/Privacy_Policy
- MapTiler: https://www.maptiler.com/privacy-policy/
- OpenFreeMap: https://openfreemap.org/privacy/

Areas you have already viewed are kept in a cache on your device, which reduces these requests. Offline maps that you import into the app are drawn from files on your device; while the selected map is drawn from such files, no online tiles are requested. If you turn on “Switch maps automatically” on the Offline maps screen (off by default), the app may draw your offline maps, switched on or not, when there is no internet, and it draws the online map, requesting its tiles, when the car or the track is outside their coverage. Your trips, routes, and history are not part of any tile request.

### 5.2 Place names in trip names (optional, off by default)

If — and only if — you turn on the **Add location to trip name** setting, the app looks up a street, district, or city name for the **start point and the finish point** of each trip and adds it to the automatic trip name (for example “Kyiv, Khreshchatyk St → Brovary”). To do this, over encrypted HTTPS connections:

- the **coordinates of the start point and of the finish point** (rounded to four decimal places, about 11 metres) and your app language are sent to a reverse-geocoding service. The app first asks the **Android system geocoder**, which is provided by your device manufacturer or by Google Play services and may contact their servers. If the system geocoder is not available (this is common on car head units) or finds no address, the app asks **Nominatim**, the public geocoding service run by the OpenStreetMap Foundation (nominatim.openstreetmap.org). As with any web request, the service also receives your IP address, and the app identifies itself by its name and version;
- only these two points are sent — never the rest of the route, timestamps, speeds, OBD data, or any other trip data;
- the answer is saved with the trip on your device. If there is no connection, the lookup is retried later;
- you can turn the setting off at any time, after which nothing is sent. Trips that were already named keep their names, and you can rename or delete them.

These services process the request under their own privacy policies: the OpenStreetMap Foundation (https://wiki.osmfoundation.org/wiki/Privacy_Policy) and, where the system geocoder uses Google’s service, Google (https://policies.google.com/privacy).

### 5.3 Messages to the developer (only when you send one)

In Settings → **About**, the **Write to the developer** button opens your own email app with a new message to **SeryZmey@gmail.com**. Nothing is sent until you send that message yourself, and you can read and change it first. The app fills in:

- **device and app details**, to help find the cause of a problem: the app version and build, the device manufacturer and model, the Android version, the screen size, the app language, the selected map and the number of offline maps in use, the trip start mode, whether OBD-II and logging are on (with the engine type and the log level), and whether background location and the battery-optimisation exemption are allowed. This text contains no places, no trips, and no names or addresses of Bluetooth devices;
- **only if you choose “With log”**: the two most recent diagnostic log files, packed into one ZIP archive. The app offers this only when there are logs, and logs exist only while logging is on, which it is by default (§7). Before you choose, the app warns that a log may contain coordinates and place names of your trips and names of Bluetooth devices; it may also contain their Bluetooth (MAC) addresses.

The developer also receives your email address and anything your email app adds to the message, which your email provider delivers under its own policy. The developer uses the message only to answer you and to fix problems in the app, keeps it until your question is resolved, and deletes it together with any log at any time on request: write to the address you sent it to, or to the contact in §13.

If there is no email app on the device, the app copies the address instead; with a log, on Android 10 and later, it saves the archive to the Downloads/AutoTracker folder on your device, and nothing is sent. The same message without a log can also be shown as a QR code, to send it from another device.

## 6. Data sharing and sale

We do **not** sell or rent your personal or location data, and we do not share it with anyone except for the limited requests described in §5 (map tiles, and the optional place-name lookup). There is no advertising and no third-party analytics in the app. A message you send to the developer (§5.3) is not shared with anyone.

## 7. Data storage, retention, and deletion

Your trips and related data are stored on your device for as long as you keep them. You are in control:

- **Delete a single trip** — remove it (and its route points) from the trip history in the app.
- **Delete everything** — clear all data from within the app.
- **Backups** — an `.atbk` backup file (a ZIP archive containing your trips and their route points) is created when you choose to back up or export, and, **if you turn on the optional automatic backup (off by default)**, it is also refreshed automatically when the app starts and the interval you chose (daily, every 3 days, weekly, or monthly) has passed. It is saved to the folder you select or, on devices without a folder picker, to the app’s own storage folder. The app does not upload the file anywhere; if the folder you pick is synchronised by a cloud service (for example Google Drive), that service handles the copy under its own policy. Delete the file to remove those copies.
- **Android system backup** — if Auto Backup to your Google account is turned on in your device settings, it includes only the app settings. They include the name and Bluetooth (MAC) address of the OBD-II adapter and of the devices chosen for automatic start (§4), and the folder chosen for backups; they contain no trips, routes or places. The trip database, backup archives, diagnostic logs and map caches are not included. A phone-to-phone transfer that you start on your device carries the app’s data: your trips, the settings and the backup archives, but not map files or logs.
- **Diagnostic logs** — written on your device while **Logging to file** is on in Settings → Diagnostics. It is on by default and records warnings and errors; log files older than a week are deleted automatically. There you can turn logging off, change the level or how long logs are kept, or delete all logs.
- **Uninstall** — removing the app deletes its on-device database and files (except backups you saved elsewhere).

We run no server, so there is no server-side copy of your trips. The only data we may hold is a message you sent us (§5.3), which we delete on request. Requests sent to the third-party services in §5.1 and §5.2 are handled by those services under their own policies.

## 8. Security

Data is stored in the app’s private, sandboxed storage on your device. Map tile requests and place-name lookups use encrypted HTTPS connections (cleartext network traffic is disabled in the app). As with any app, data on the device is also protected by your device’s own lock screen and encryption. A message to the developer (§5.3) is sent by your email app over its own connection.

## 9. Permissions and why they are requested

- **Location (fine/coarse, and background)** — record trip routes; continue recording in the background (see §3).
- **Foreground service (location, connected device, data sync)** — keep recording reliably while a trip is active; keep a long offline-map import running in the background.
- **Notifications** — show the ongoing trip-recording notification (Android 13+).
- **Bluetooth** — optional OBD-II adapter connection and automatic start by Bluetooth (§4).
- **Wake lock** — keep the CPU awake during a long trip so recording is not interrupted.
- **Boot completed / battery optimization (optional)** — support unattended operation on Android car head units; not required for normal phone use.
- **Internet / network state** — load map tiles, switch to an offline map when there is no internet (if you turn that on) and, if you enable it, look up place names (§5) and retry the lookup when a connection returns.
- **Storage (Android 8–9 only)** — write exported files to the Downloads folder when you export; asked for only when you export.

## 10. Children

AutoTracker is intended for a general audience of drivers and is **not directed to children**. We do not knowingly collect data from children.

## 11. Your rights

Your trips and other app data are stored on your device and under your control: you can access, correct, export, or delete them at any time using the in-app features described in §7. To have a message you sent us deleted (§5.3), or for any questions about this policy, contact us at the email above.

## 12. Changes to this policy

We may update this policy as the app evolves (for example, if a new feature changes what data is used). Material changes will be reflected here with a new effective date, and the updated policy will be linked from the app’s Google Play listing.

## 13. Contact

Questions or requests regarding privacy: **sergey.kropachev@gmail.com**
