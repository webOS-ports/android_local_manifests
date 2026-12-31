# android_local_manifests

`repo` local manifests for building the LuneOS Waydroid image on top of
LineageOS 24.2 (Android 17).

Drop these into `.repo/local_manifests/` of a LineageOS 24.2 tree
(`repo init -u https://github.com/LineageOS/android.git -b lineage-24.2`),
then `repo sync`:

- `00-remotes.xml` — extra remotes (`ghub`, `gitlab`).
- `01-removes.xml` — `remove-project` overrides for projects we replace,
  including `LineageOS/android_system_sepolicy`.
- `02-waydroid.xml` — the Waydroid projects, audio/display/media stack, GApps,
  and `system/sepolicy` pinned to `webOS-ports/android_system_sepolicy`
  (branch `luneos-waydroid-24`: the LuneOS Waydroid SELinux-enforcing chain).
