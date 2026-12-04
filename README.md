# AIS-140 Multi-Profile Telematics Simulator (Desktop, Web & Android)

A complete suite for simulating **AIS-140 Vehicle Location Tracking Devices (VLTD)** across Desktop (Windows `.exe`), Web Application (browser & cloud), and Android Native Application (`.apk`).

Supports direct **WhatsApp & Google Maps location link extraction** (`https://maps.google.com/maps?q=21.86664%2C73.1830466...`), auto-matching coordinates to Gujarat/UT RTOs, editable manual coordinates, CSV batch vehicle import, and transmitting telematics packets to government gateways.

---

## 📥 Quick Downloads (Latest Release Assets)

Download ready-to-use binaries directly from [**GitHub Releases**](https://github.com/devrana778410-arch/ais140-simulator/releases/latest) or use the direct links below:

| Platform / File | Direct Download | Size | Description |
| :--- | :--- | :--- | :--- |
| **Android (`.apk`)** | [**AIS140-Simulator.apk**](https://github.com/devrana778410-arch/ais140-simulator/releases/latest/download/AIS140-Simulator.apk) | ~5.8 MB | Native Android APK (also tracked in [`dist/AIS140-Simulator.apk`](dist/AIS140-Simulator.apk)) |
| **Windows Installer (`Setup.exe`)** | [**AIS140-Simulator-Setup.exe**](https://github.com/devrana778410-arch/ais140-simulator/releases/latest/download/AIS140-Simulator-Setup.exe) | ~15.7 MB | Standard Windows installer with Start Menu & `geo:` links (also in [`dist/AIS140-Simulator-Setup.exe`](dist/AIS140-Simulator-Setup.exe)) |
| **Windows Portable (`.exe`)** | [**AIS140-Simulator-Portable.exe**](https://github.com/devrana778410-arch/ais140-simulator/releases/latest/download/AIS140-Simulator-Portable.exe) | ~13.9 MB | Single portable executable, no install required (also in [`dist/AIS140-Simulator-Portable.exe`](dist/AIS140-Simulator-Portable.exe)) |
| **Sample CSV** | [**sample_vehicles.csv**](https://github.com/devrana778410-arch/ais140-simulator/releases/latest/download/sample_vehicles.csv) | 348 B | Batch vehicle import template ([`sample_vehicles.csv`](sample_vehicles.csv)) |

> [!TIP]
> GitHub Actions automatically rebuilds the Android APK whenever [`android/`](android/) changes and updates the latest Release assets automatically.

---

## 🌟 Supported Profiles & Destinations

1. **VLTD (MoRTH / Parivahan National Common Layer)**:
   - **Host**: `commonlayer.parivahan.gov.in`
   - **Primary Port (`9031`)**: Streams `$LGN` (Login), `$HEL` (Health), and `$PVT` (Position tracking).
   - **Emergency Port (`9032`)**: Dispatches `$EPB,EMR` (Emergency ON) and `$EPB,SEM` (Emergency OFF).
   - **Auto-Sequence**: Clicking **START SIMULATOR** automatically pushes all 5 packets in sequence: `1/5 LGN` → `2/5 HEL` → `3/5 PVT` → `4/5 EMR` → `5/5 SEM`.
   - **Coordinates**: Selecting an RTO populates Latitude/Longitude automatically, and coordinates remain editable for manual overrides.
2. **CGM (Mining / Gagan ROADRPA Format)**:
   - **Host**: `103.234.162.150:5001`
   - **Format**: Gagan `$NRM,ROADRPA,1.3.1` packet format with 1-byte XOR checksum injection, HMAC-SHA256 authentication, and `\n` linefeed framing.
3. **GPCB (Gujarat Pollution Control Board - Hazardous Waste)**:
   - **Host**: `103.234.162.31:9999`
   - Formatted `$NMP` stream with custom vehicle registration.
4. **GPCB (PSDN / ONTC)**:
   - **Host**: `43.205.159.137:17003`
   - ONTC packet format (`src/psdn_packet.py`) with CSV batch vehicle import support (`sample_vehicles.csv`).

---

## 🚀 1. Windows Desktop Application (`.exe`)

The Windows application is packaged without UPX compression (`--noupx`), includes `app.manifest` (`asInvoker`), and embeds PE version metadata (`version_info.txt`, `2.0.0.0`).

### Desktop Features:
- **Scrollable Main Viewport & Expanded Log Drawer**: Smooth mousewheel/trackpad scrolling across the form and enlarged technical packet log drawer (`Debug Mode` via toggle button, `F12`, or `Ctrl+D`).
- **CSV Batch Import**: Load multiple simulated devices directly from CSV files (`sample_vehicles.csv`).
- **Location Link Support ("Open with" / CLI / Paste Bar)**:
  ```bash
  "dist\AIS140-Simulator-Portable.exe" "https://maps.google.com/maps?q=21.86664%2C73.1830466&z=17&hl=en"
  ```
  Or paste a link into the top **📍 Location Link** bar and click **[＋ Add Device]** or **[⚡ Apply to Active]**.

### Build Locally from Source:
- Run directly from Python: double-click [`run_simulator.bat`](run_simulator.bat) or run `python main.py`
- Build Portable `.exe`: `python build_single_exe.py`
- Build Windows Installer (`Setup.exe`): run [`build_installer.bat`](build_installer.bat) (uses Inno Setup 6 and [`installer.iss`](installer.iss))

---

## 🌐 2. Web Application & Cloud Telematics Bridge

The Web App allows any desktop or mobile browser to simulate telematics devices and send raw TCP packets through the Python backend gateway.

### Run Locally:
Double-click [`run_web.bat`](run_web.bat) or run:
```bash
python web/server.py 8080
```
Then open: **`http://localhost:8080`**

### Direct URL Coordinate Opening:
Open links directly in browser to pre-populate coordinates and nearest RTO:
- `http://localhost:8080/?q=21.86664,73.1830466`
- `http://localhost:8080/?url=https://maps.google.com/maps?q=21.86664%2C73.1830466...`

### Cloud Deployment (Render / Vercel / Docker):
- Deploy with [`render.yaml`](render.yaml) (or [`web/render.yaml`](web/render.yaml)) or [`vercel.json`](vercel.json), or build with Docker:
```bash
docker build -t ais140-web -f web/Dockerfile .
docker run -p 8080:8080 ais140-web
```

---

## 📱 3. Android Native Application (`.apk`)

Source located in [`android/`](android/). Prebuilt APK is published on [**GitHub Releases**](https://github.com/devrana778410-arch/ais140-simulator/releases/latest/download/AIS140-Simulator.apk) and mirrored at [`dist/AIS140-Simulator.apk`](dist/AIS140-Simulator.apk).

### WhatsApp & Google Maps "Open with" Integration:
`AndroidManifest.xml` registers intent filters for:
- `ACTION_VIEW` for `geo:` and Google Maps URLs
- `ACTION_SEND` with `mimeType="text/plain"` (share locations directly from WhatsApp)
- `GeoLinkParser.kt` extracts coordinates automatically upon launch.

### Android Background Service:
- Targets SDK 34 (`minSdk 26`).
- Uses a foreground service (`SimulatorService.kt`) with notification to keep TCP telemetry alive cleanly.

---

## 🛠️ Additional Utilities

- **Interactive Device Command Console**: [`device_console.py`](device_console.py) / [`run_console.bat`](run_console.bat) — connect directly to GPS devices for `GETSTATS`, `GETCONFIG`, `GETLIVE`, `SETIP1`–`SETIP3`, and `SETVRN`.
- **HMAC Sniffer**: [`hmac_sniffer.py`](hmac_sniffer.py) / [`run_sniffer.bat`](run_sniffer.bat) — packet inspection and key testing utility.

---

## 📁 Repository Layout

```text
ais140-simulator/
├── .github/workflows/
│   ├── android.yml                      # Builds Android APK & updates latest Release
│   └── release.yml                      # Syncs dist binaries & tags to GitHub Releases
├── dist/
│   ├── AIS140-Simulator.apk             # Prebuilt Android APK
│   ├── AIS140-Simulator-Portable.exe    # Standalone Windows Desktop App
│   └── AIS140-Simulator-Setup.exe       # Windows Setup Installer
├── web/
│   ├── index.html                       # Responsive Web Dashboard
│   ├── style.css                        # Slate Dark UI styles
│   ├── app.js                           # Web Client & RTO Autocomplete
│   ├── server.py                        # HTTP + SSE + TCP Telematics Bridge
│   ├── Dockerfile                       # Cloud container definition
│   └── render.yaml                      # Render.com web deployment config
├── android/                             # Native Android Kotlin App
├── src/
│   ├── geo_link.py                      # WhatsApp / Google Maps link parser
│   ├── rto_data.py                      # RTO lookup & Haversine calculator
│   ├── client.py                        # TCP client & 5-packet VLTD sequence
│   ├── vltd_packet.py                   # Parivahan VLTD packet builders
│   ├── gpcb_packet.py                   # GPCB Hazardous packet builders
│   ├── psdn_packet.py                   # GPCB (PSDN) ONTC packet builders
│   ├── packet.py                        # CGM Gagan packet builder & HMAC/XOR signer
│   └── gui/
│       ├── app.py                       # Scrollable Sidebar + Viewport GUI
│       ├── device_tab.py                # Per-device controls & debug drawer
│       └── autocomplete.py              # Google-style RTO search widget
├── sample_vehicles.csv                  # Batch CSV import template
├── main.py                              # Desktop entry point
└── README.md
```
