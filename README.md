 Privacy Policy for Shuttle Notify

**Last updated:** December 3, 2026

## Summary
Shuttle Notify is a native mobile app that notifies you when a Yale shuttle is at or near your chosen station. The app runs entirely on your device with no server, no account, and no data collection beyond what is necessary for shuttle arrival notifications.

## Data Collection
Shuttle Notify does **not** collect any personal data, nor does it request or store:
- Names, email addresses, or phone numbers
- Location history beyond the user-selected shuttle stop
- Device identifiers linked to personal identities
- Usage patterns or tracking data

The app **does** collect the following **device-local data** solely for app functionality:
- **Alert settings** (route, stop, bus, notification thresholds, days/hours, sound/vibration preferences) stored in Android's encrypted SharedPreferences
- **Alert data** (custom labels, persistent flag, vibration patterns) stored in `localStorage` within the app's sandbox
- **Notification channel preferences** (sound, vibration, persistence) managed by the Android notification system

## Data Usage
All collected data remains **on the device only**. It is never transmitted to any server, uploaded, or shared with third parties. The app's primary function—polling the Yale Downtowner API for shuttle arrival data—uses data that is publicly available on the web and is not linked to any individual user.

## Third-Party Services
- **Yale Downtowner API** (`https://yale.downtownerapp.com`): The app fetches route, stop, and bus data from this public website to determine shuttle positions. This data is ephemeral shuttle information, not user data.
- **Google Play Services**: Handles in-app update checks and billing (if applicable). No user data is shared with Google beyond what is required by the Play Store.
- **Capacitor/Plugins**: Local native plugins (Foreground Service, Local Notifications, Haptics) operate within the app's sandbox.

## User Controls
- Users may disable notifications via Android system settings
- Users may revoke notification permissions via Android system settings
- Users may uninstall the app at any time, which removes all local data
- The app has no "Delete data" UI because all data is tied to app installation

## Children's Privacy
Shuttle Notify is not directed to children under 13 and does not knowingly collect personal data from children.

## Changes to This Policy
The privacy policy may be updated from time to time. Users will be notified of any changes within the app.

## Contact
If you have questions about this privacy policy, contact [your-email@your-domain.com] or visit [your-website-url].
