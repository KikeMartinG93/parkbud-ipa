# ParkBud for SideStore / FlareStore

Compiled ParkBud IPA for sideload signing and install. This repo is the IPA and source listing only — not the app source.

Current IPA: **ParkBud 2.0.3 (build 13)**.

## Add the source

1. Open SideStore or FlareStore → Sources → +
2. Paste this URL:

```
https://raw.githubusercontent.com/KikeMartinG93/parkbud-ipa/main/apps.json
```

Or tap this link on a device with SideStore installed:

[Add ParkBud to SideStore](sidestore://source?url=https://raw.githubusercontent.com/KikeMartinG93/parkbud-ipa/main/apps.json)

Then install **ParkBud** and let the store re-sign it.

In FlareStore, turn on **Fix shared app data** when signing so the Lock Screen widget and Watch complication can read the address saved in the app.

If you already have an earlier version installed, refresh the source and install 2.0.3 as an update. Then open ParkBud on the iPhone (so it saves the address again) and open ParkBud on the Watch.

## IPA

- App: ParkBud 2.0.3 (build 13)
- Bundle ID: `us.marting.parkbud`
- Minimum iOS: 17.0
- Direct download: [ParkBud.ipa](https://github.com/KikeMartinG93/parkbud-ipa/releases/download/v2.0.3/ParkBud.ipa)

## Notes

- The IPA is ad-hoc signed so the App Group entitlements are present for the store to preserve when it re-signs.
- A free SideStore certificate still cannot keep App Groups. Widget sharing needs a certificate that includes App Groups, such as a FlareStore plan.
- The iPhone widget is Lock Screen only (rectangular and inline).
