# moschmalwieder CV-PTZ firmware

Released firmware binaries for the moschmalwieder CV-PTZ controller (ESP32-C3). This repository holds binaries only, no source code.

| Path | Content |
| --- | --- |
| `latest.json` | Manifest of the newest release |
| `firmware/CV_PTZ_esp32c3_<tag>_ota.bin` | Application-only OTA image |
| `firmware/CV_PTZ_esp32c3_<tag>_ota.sha256` | SHA-256 checksum of the image |
| `firmware/CV_PTZ_esp32c3_<tag>_ota.json` | Manifest of that release |

The files are written by the release workflow of the controller project. The controller's Web Control Center reads `latest.json` when you press "Check online for update" and installs the image through its own verified upload.

The `.bin` files are OTA application images. They are not merged flash images and must not be written to address 0 over USB.
