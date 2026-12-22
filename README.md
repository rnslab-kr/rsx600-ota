# rsx600-ota

Firmware update files for RSX611 (wearable shoes) and RSX621 (AI power panel). Boards read `version.json` and download the `.bin` it points to when the version is higher than their own.

- `rsx611/` : `version.json` and the RSX611 `.bin` (named RSX611v<version>.bin)
- `rsx621/` : `version.json` and the RSX621 `.bin` (named RSX621v<version>.bin)

Rules
- This repository is public. No Wi-Fi names, passwords, keys or tokens may be inside a `.bin` or any file here.
- Raise `version` in the matching `version.json` only after the `.bin` is uploaded.
- Only the maintainers push to this repository.

The `.bin` files are not uploaded yet. The `version.json` values are placeholders until the first clean build.
