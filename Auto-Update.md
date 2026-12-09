# Auto-Update Support

In-app auto-update is available only when the updater can replace the running
installation **in place, as the current user, without elevation**. The helper
also requires a matching policy file and a valid signature for the application.

| Platform | Artifact / install type | In-app auto-update | Reason |
| :--- | :--- | :---: | :--- |
| Linux | `.tar.gz` (direct extraction) | Yes | The install directory is user-writable and the helper is executable. |
| Linux | `.zip` (direct extraction) | Yes | Same as the tarball. Current builds preserve `0755` for the application and the helper. |
| Linux | `.AppImage` | No | Currently blocked by the app: every AppImage is classified as `systemPackage`. The updater supports replacing a user-owned AppImage; a root-owned AppImage needs an installed broker, which is not configured. |
| Linux | `.deb` | No | Files are root-owned and managed by APT/dpkg; update through the package manager. |
| Linux | `.rpm` | No | Files are root-owned and managed by DNF/RPM; update through the package manager. |
| Linux | `.snap` | No | The snap is read-only and updated by snapd. |
| Linux | `.flatpak` | No | The sandbox is read-only and updated by Flatpak. |
| Windows | Portable `.zip` | Yes | The directory is user-writable; app and helper must be Authenticode-signed. |
| Windows | `setup.exe` (Inno) | Yes (conditional) | Works only for a per-user, writable install; a per-machine install under `Program Files` is detected as protected and uses the manual download. |
| Windows | `portable.exe` (7z SFX) | No | It extracts to a temporary directory; use the portable `.zip` for an updatable install. |
| Windows | `.msi` | No | Per-machine install under `Program Files`, managed by Windows Installer. |
| macOS | `.dmg` / `.zip` | No | Builds are uncertified and ship no privileged update helper. |
| Android | `.apk` / `.aab` | No | Updates go through Google Play or a manual APK install. |
| Web | — | No | The browser reloads the hosted application. |
