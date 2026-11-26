# Sanity Reader — releases

Installers of the Corsano 287-2B Sanity Reader and the sanity test firmware it flashes.

| Tag | Asset |
|---|---|
| `gui-v<version>` | `SanityReader-Setup-<version>.exe` — Windows installer of the app |
| `fw-v<version>` | `FW287_2B_Multicolor_big_<x>_<y>.zip` — full DFU package (softdevice + bootloader + application) |

The app checks this page at start-up: it offers its own update, and its **Update firmware**
button downloads and flashes the newest test firmware.
