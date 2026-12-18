# a1cva1 Proton VPN patches

A Morphe patch bundle with exactly three patches for Proton VPN on the free plan:

1. **Unlock free server switching** — lists free server locations in Countries and Search,
   connects to the one you pick, and removes the wait between server changes.
2. **Unlock split tunneling** — unlocks split tunneling on free plans.
3. **Unlock NetShield** — unlocks NetShield ad and tracker blocking on free plans.

Free servers only. Plus/premium servers are **not** unlocked: Proton decides
free vs Plus access server-side, so no client-side patch can open them.

## Target version

- Proton VPN **5.21.57.0** (`ch.protonvpn.android`, and the F-Droid reproducible
  build `ch.protonvpn.android.reproducible`), stock APK from
  https://github.com/ProtonVPN/android-app/releases

Newer Proton VPN versions are not declared compatible until the patches are
re-verified against them.

## Install

1. Download the `.mpp` file from this repo's latest Release (direct asset, not a zip).
2. In Morphe Manager, add this repo as a source, or import the `.mpp` file
   (Manager > Sources).
3. Select Proton VPN (the entry without "(F-Droid)" for the regular APK),
   choose the three patches, patch, and install.
4. Use a spare Proton account in the patched app, never your main account.

## Build

GitHub Actions builds the bundle: run the **Build Proton VPN patch bundle**
workflow manually; it publishes the `.mpp` as a Release asset.
Locally: Java 21 + Android SDK, then `gradle :patches:buildAndroid`
(output in `patches/build/libs/`).

## Credits and license

Derived from hxreborn/morphe-patches (itself porting work by Hoo-dles,
Rushi Ranpise and Paresh Maheshwari for the free-server parts), trimmed to the
three Proton VPN patches above. GPL-3.0-only; see LICENSE and NOTICE.
