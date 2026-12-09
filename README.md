# Thermal Master Thor 002 — Local Wi-Fi REST & WebSocket API Reference (`v1`)

This reference documents the local network protocols, HTTP REST endpoints, JSON payload schemas, binary WebSocket telemetry, and `curl` examples for the **Thermal Master Thor 002** (verified on firmware `V1.2.9(T)`), derived from decompiling the `ThermalSmart` Android application (`com.ir.tas`, version `V1.2.0_build_8`, `versionCode` `120`) and live device testing.

## 1. Network Architecture & Base Endpoints

When a client connects to the Thor 002's 5GHz Wi-Fi hotspot, the camera acts as the network gateway at **`192.168.50.1`** and exposes four primary services:

| Service | Protocol / Port | Endpoint URL | Verification Status | 
| ----- | ----- | ----- | ----- | 
| **Control & Settings API** | HTTP (`63206`) | `http://192.168.50.1:63206/v1` | Verified (`200 OK`) | 
| **Live Temperature Telemetry** | WebSocket (`63206`) | `ws://192.168.50.1:63206/v1/thermal/temp/template/data` | Defined in `Constants.kt` (Binary frames, 40s ping) | 
| **Live Video Stream** | RTSP (`554`) | `rtsp://192.168.50.1:554/chn0/stream0` | Verified | 
| **Media / microSD Browser** | HTTP (`8080`) | `http://192.168.50.1:8080/` | Verified | 

### Transport & Formatting Rules

* **Authentication:** None required. Bare HTTP requests succeed without session tokens, cookies, or custom headers.

* **Request Content-Type:** `application/json` for all `POST` and `PUT` request bodies (except multipart firmware uploads).

* **The `?default=false` Query Flag:** Active runtime configuration endpoints append `?default=false` in the app (`addParam("default", "false")`) to read or modify current settings rather than factory defaults.

* **Runtime Host Mutability:** In `Constants.kt`, `IX_BASE_IP`, `IX_BASE_URL`, and `IX_WEBSOCKET_URL` are mutable properties (`setIX_BASE_IP`), though they default to `192.168.50.1:63206`.

### Standard Response Envelopes

**`BaseResponse<T>`** (returned by `GET` endpoints and `PUT /storage/snap/manual`):

```
{
  "Code": 200,
  "Message": "msg: success",
  "Translate": "success",
  "Detail": "",
  "Data": {}
}

```

| Field | Type | Description | 
| ----- | ----- | ----- | 
| `Code` | `int` | HTTP-style status code (`200` = success). | 
| `Message` | `string` | Raw status message (e.g., `"msg: success"`). | 
| `Translate` | `string` | Localized/normalized status string (`"success"`). | 
| `Detail` | `string` | Optional error detail string (empty on success). | 
| `Data` | `T` | Endpoint-specific JSON object or array payload. | 

**`NormalResponse`** (returned by `POST` and `PUT` mutation endpoints):

```
{
  "Code": 200,
  "Message": "msg: success"
}

```

## 2. System & Device Endpoints (`/v1/system/...`)

### `GET /system/product/info`

Returns hardware identifiers, firmware versions, and stream metadata (`DeviceInfoNet`). **Verified (`200 OK`).**

* **Query Parameters:** None

* **Response `Data` Schema:**

```
{
  "ProductName": "THOR002",
  "Manufacturer": "",
  "ProductPN": "CX2200SGA10043C200XX",
  "ProductSN": "CB6125776",
  "CoreID": "0407893109",
  "SoftwareVersion": { "Major": "1", "Minor": "2", "Build": "9" },
  "MediaVersion": { "Major": "1", "Minor": "0", "Build": "8" },
  "RtspUrl": "-",
  "VideoOutWidth": "1",
  "VideoOutHeight": "1"
}

```

```
curl -s "http://192.168.50.1:63206/v1/system/product/info"

```

### `GET /system/local/battery`

Returns battery validity, charge percentage, and charging state (`BatteryStateNet`). **Verified (`200 OK`).**

* **Query Parameters:** None

* **Response `Data` Schema:**

```
{
  "Valid": true,
  "Remaining": "61",
  "Status": "Discharging",
  "Online": "0"
}

```

```
curl -s "http://192.168.50.1:63206/v1/system/local/battery"

```

### `GET /system/caps`

Queries hardware capability flags (`Cap`).

```
curl -i "http://192.168.50.1:63206/v1/system/caps"

```

### `GET` / `PUT /system/product/language`

Reads or sets the on-device UI language (`LanguageNet`).

* **Query Parameters:** None

* **Request / Response `Data` Schema:**

  * `Code` (`int`): Language index (`0` = English, `1` = Simplified Chinese, `2` = Traditional Chinese, `3` = French, `4` = German, `5` = Hungarian, `6` = Italian, `7` = Japanese, `8` = Korean, `9` = Polish, `10` = Portuguese-Brazil, `11` = Spanish, `12` = Turkish).

```
# Read language
curl -s "http://192.168.50.1:63206/v1/system/product/language"

# Set language to English (0)
curl -X PUT "http://192.168.50.1:63206/v1/system/product/language" \
  -H "Content-Type: application/json" \
  -d '{"Code":0}'

```

### `PUT /system/local/time`

Synchronizes the camera's internal real-time clock (`DTimeNet`).

* **Query Parameters:** None

* **Request Body Schema:** `Year` (`int`), `Month` (`int`), `Day` (`int`), `Hour` (`int`), `Minute` (`int`), `Second` (`int`).

```
curl -X PUT "http://192.168.50.1:63206/v1/system/local/time" \
  -H "Content-Type: application/json" \
  -d '{"Year":2026,"Month":12,"Day":8,"Hour":18,"Minute":30,"Second":0}'

```

### `GET` / `PUT /system/magic/shutdown/auto`

Reads or sets the automatic idle power-off timer (`ShutdownMode`).

* **Query Parameters:** `default=false` (optional on `GET`)

* **Request / Response `Data` Schema:**

  * `Mode` (`int`): Auto-shutdown timer enum index (`0` = Off / disabled).

```
# Read auto-shutdown mode
curl -s "http://192.168.50.1:63206/v1/system/magic/shutdown/auto?default=false"

# Set auto-shutdown mode
curl -X PUT "http://192.168.50.1:63206/v1/system/magic/shutdown/auto" \
  -H "Content-Type: application/json" \
  -d '{"Mode":0}'

```

### Power & Factory Reset Actions (Empty `PUT` Body)

```
# Reboot camera immediately
curl -X PUT "http://192.168.50.1:63206/v1/system/magic/reboot"

# Power off camera immediately
curl -X PUT "http://192.168.50.1:63206/v1/system/magic/shutdown"

# Restore factory settings
curl -X PUT "http://192.168.50.1:63206/v1/system/magic/factory"

```

### Firmware OTA Endpoints (`POST /system/upgrade/package` & `GET /system/upgrade/status`)

Uploads firmware `.zip` chunks (`multipart/form-data`, part name `zipFile`) and polls flash progress (`UpgradeStatusNet`).

* **`POST` Query Parameters:** `reset` (`boolean`), `filename` (`string`), `fileNumber` (`int`), `totalNumber` (`int`), `md5` (`string`).

* **`GET` Response `Data` Schema:** `{"Code": 200, "Percent": 100, "Status": 0}`

```
# Upload firmware package
curl -X POST "http://192.168.50.1:63206/v1/system/upgrade/package?reset=false&filename=update.zip&fileNumber=1&totalNumber=1&md5=<32_CHAR_MD5>" \
  -F "zipFile=@update.zip;type=application/form-data"

# Poll upgrade status
curl -s "http://192.168.50.1:63206/v1/system/upgrade/status"

```

## 3. Camera, Imaging & Fusion Endpoints (`/v1/camera/videoin/...`)

### `GET` / `PUT /camera/videoin/thermal/pallete`

Reads or changes the active thermal color palette (`PaletteNet`). **Verified (`200 OK`).** *(Note: The firmware route and JSON key intentionally use the single-`t` spelling `pallete`.)*

* **Query Parameters:** `default=false`

* **Request / Response `Data` Schema:**

  * `PalleteNo` (`int`): Palette index (e.g., `4` on default Ironbow/preset).

  * `Threshold` (`int[]`): 3-element threshold array (`[0, 0, 0]`).

```
# Read current palette
curl -s "http://192.168.50.1:63206/v1/camera/videoin/thermal/pallete?default=false"

# Set palette index
curl -X PUT "http://192.168.50.1:63206/v1/camera/videoin/thermal/pallete?default=false" \
  -H "Content-Type: application/json" \
  -d '{"PalleteNo":1,"Threshold":[0,0,0]}'

```

### `PUT /camera/videoin/thermal/correction`

Triggers an immediate physical NUC (Non-Uniformity Correction) shutter calibration.

```
curl -X PUT "http://192.168.50.1:63206/v1/camera/videoin/thermal/correction"

```

### `GET` / `PUT /camera/videoin/mode`

Reads or switches the dual-spectrum imaging mode (`ImageModeNet`). **Verified (`200 OK`).**

* **`GET` Query Parameters:** `default=false`

* **`GET` Response `Data` Schema:** `{"Mode": 0}` (`Mode` `int`: imaging mode index, e.g., Thermal, Visible, iMix, PIP, IR-Fuse).

* **`PUT` Query Parameters:** `mode=<int>` (empty request body).

```
# Read current imaging mode
curl -s "http://192.168.50.1:63206/v1/camera/videoin/mode?default=false"

# Switch imaging mode
curl -X PUT "http://192.168.50.1:63206/v1/camera/videoin/mode?mode=1"

```

### `GET` / `POST /camera/videoin/multiple`

Reads or sets digital zoom level (`MultipleNet`).

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:**

  * `ThermalMultiple` (`int`): Zoom enum code (`0` = `1X`, `1` = `2X`, `2` = `4X`).

  * `VisibleMultiple` (`int`): Zoom enum code (`0` = `1X`, `1` = `2X`, `2` = `4X`).

```
# Read current zoom level
curl -s "http://192.168.50.1:63206/v1/camera/videoin/multiple?default=false"

# Set zoom to 2X (code 1) on both sensors
curl -X POST "http://192.168.50.1:63206/v1/camera/videoin/multiple" \
  -H "Content-Type: application/json" \
  -d '{"ThermalMultiple":1,"VisibleMultiple":1}'

```

### `GET` / `POST /camera/videoin/superResolution`

Reads or toggles X³IR super-resolution (`SuperResolutionNet`).

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:** `Enable` (`boolean`).

```
# Read super-resolution state
curl -s "http://192.168.50.1:63206/v1/camera/videoin/superResolution?default=false"

# Enable X3IR super-resolution
curl -X POST "http://192.168.50.1:63206/v1/camera/videoin/superResolution" \
  -H "Content-Type: application/json" \
  -d '{"Enable":true}'

```

### `GET` / `PUT /camera/videoin/fusion/ratio`

Reads or sets the IR-to-visible alpha blending ratio (`FuseRatioNet`).

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:** `Ratio` (`int`, `0`–`100`).

```
# Read fusion ratio
curl -s "http://192.168.50.1:63206/v1/camera/videoin/fusion/ratio?default=false"

# Set fusion ratio to 50%
curl -X PUT "http://192.168.50.1:63206/v1/camera/videoin/fusion/ratio" \
  -H "Content-Type: application/json" \
  -d '{"Ratio":50}'

```

### `GET` / `PUT /camera/videoin/registration`

Reads or adjusts dual-spectrum X/Y parallax alignment (`FuseConfigNet`).

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:** `X` (`int`), `Y` (`int`).

```
# Read alignment offset
curl -s "http://192.168.50.1:63206/v1/camera/videoin/registration?default=false"

# Update alignment offset
curl -X PUT "http://192.168.50.1:63206/v1/camera/videoin/registration" \
  -H "Content-Type: application/json" \
  -d '{"X":0,"Y":0}'

```

### `GET` / `PUT /camera/videoin/pip/position`

Reads or positions the Picture-in-Picture overlay window (`PIPPositionNet`). **Verified (`200 OK`).**

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:**

  * `StartPoint` (`object`): Top-left corner `{"X": <int>, "Y": <int>}`.

  * `EndPoint` (`object`): Bottom-right corner `{"X": <int>, "Y": <int>}`.

```
# Read PIP coordinates
curl -s "http://192.168.50.1:63206/v1/camera/videoin/pip/position?default=false"

# Place PIP box in the upper-left corner
curl -X PUT "http://192.168.50.1:63206/v1/camera/videoin/pip/position" \
  -H "Content-Type: application/json" \
  -d '{"StartPoint":{"X":0,"Y":0},"EndPoint":{"X":200,"Y":150}}'

```

## 4. Thermal Radiometry & ROI Endpoints (`/v1/thermal/...`)

The Thor 002 defaults to `supportROITemplateCount = 3` active measurement templates.

### `GET` / `PUT /thermal/env/attribute`

Reads or sets frame rate, gain level, OSD mode, and display units (`EnvParams`). **Verified (`200 OK`).**

* **Query Parameters:** `default=false`

* **Response `Data` Schema (Live Verified):**

```
{
  "Fps": 2,
  "Level": 3,
  "OsdMode": 0,
  "TempUnit": 2,
  "DistanceUnit": 1
}

```

```
# Read attribute settings
curl -s "http://192.168.50.1:63206/v1/thermal/env/attribute?default=false"

# Update attribute settings
curl -X PUT "http://192.168.50.1:63206/v1/thermal/env/attribute?default=false" \
  -H "Content-Type: application/json" \
  -d '{"DistanceUnit":1,"Level":3,"TempUnit":2}'

```

### `GET` / `PUT /thermal/env/target`

Reads or sets radiometric calibration parameters (`EnvTempParams`). **Verified (`200 OK`).**

* **Query Parameters:** `default=false`

* **Response `Data` Schema (Live Verified):**

```
{
  "Emissivity": 9500,
  "ReflectedTemp": 2982,
  "AtmosphereTemp": 2982,
  "Distance": 50,
  "Transmittance": 10000
}

```

* **Firmware Scaling Rules:**

  * `Emissivity` (`int`): Scaled by **10,000** (`9500` = `0.95`).

  * `Transmittance` (`int`): Scaled by **10,000** (`10000` = `1.00`).

  * `ReflectedTemp` & `AtmosphereTemp` (`int`): **Deci-Kelvin** (`2982` = `298.2 K` = `25.05 °C`). Formula: `deci_kelvin = round((celsius + 273.15) * 10)`.

  * `Distance` (`int`): Target distance in scaled units (`50` = `5.0 m` or `0.50 m`).

```
# Read radiometric target parameters
curl -s "http://192.168.50.1:63206/v1/thermal/env/target?default=false"

# Set emissivity to 0.95 (9500) and ambient/reflected temps to 25°C (2982 dK)
curl -X PUT "http://192.168.50.1:63206/v1/thermal/env/target?default=false" \
  -H "Content-Type: application/json" \
  -d '{"Emissivity":9500,"ReflectedTemp":2982,"AtmosphereTemp":2982,"Distance":50,"Transmittance":10000}'

```

### `GET` / `POST /thermal/temp/point`

Lists or updates the 3 spot measurement points (`List<RoiPointNet>`). **Verified (`200 OK`).**

* **`GET` Query Parameters:** `default=false`

* **Live Verified `Data` Schema (Array of 3 Spot Meters, IDs `11`, `12`, `13`):**

```
[
  {
    "Enable": false,
    "ID": 11,
    "Name": "P1",
    "Point": { "X": 0, "Y": 0 },
    "TempRule": {
      "Enable": false,
      "AlarmRule": 1,
      "ThresholdTempHigh": 4032,
      "ThresholdTempLow": 2932,
      "Debounce": 5,
      "ToleranceTemp": 3,
      "TempRise": { "Enable": false, "TRTemp": 0, "TRTime": 10, "TRNum": 3 }
    }
  }
]

```

* **Note on `TempRule` Temperatures:** `ThresholdTempHigh` (`4032` = `403.2 K` = `130.05 °C`) and `ThresholdTempLow` (`2932` = `293.2 K` = `20.05 °C`) use **deci-Kelvin** encoding.

```
# Read spot meters
curl -s "http://192.168.50.1:63206/v1/thermal/temp/point?default=false"

# Enable spot meter P1 at (256, 192)
curl -X POST "http://192.168.50.1:63206/v1/thermal/temp/point" \
  -H "Content-Type: application/json" \
  -d '[{"Enable":true,"ID":11,"Name":"P1","Point":{"X":256,"Y":192}}]'

```

### `GET` / `POST /thermal/temp/line`

Lists or updates line profile measurements (`List<RoiLineNet>`).

* **`GET` Query Parameters:** `default=false`

* **Item Schema (`RoiLineNet`):** `Enable` (`boolean`), `ID` (`int`), `Name` (`string`), `TimeStamp` (`long`), `Line` (`{"Point0": {"X": <int>, "Y": <int>}, "Point1": {"X": <int>, "Y": <int>}}`), `TempRule` (`object`, optional).

```
# Read line profiles
curl -s "http://192.168.50.1:63206/v1/thermal/temp/line?default=false"

# Set line profile L1
curl -X POST "http://192.168.50.1:63206/v1/thermal/temp/line" \
  -H "Content-Type: application/json" \
  -d '[{"Enable":true,"ID":1,"Name":"L1","Line":{"Point0":{"X":100,"Y":100},"Point1":{"X":400,"Y":100}}}]'

```

### `GET` / `POST /thermal/temp/rectangle`

Lists or updates rectangular area boxes (`List<RoiRectNet>`).

* **`GET` Query Parameters:** `default=false`

* **Item Schema (`RoiRectNet`):** `Enable` (`boolean`), `ID` (`int`), `Name` (`string`), `TimeStamp` (`long`), `Rectangle` (4 corner points: `Point0` = top-left, `Point1` = top-right, `Point2` = bottom-left, `Point3` = bottom-right), `TempRule` (`object`, optional).

```
# Read area rectangles
curl -s "http://192.168.50.1:63206/v1/thermal/temp/rectangle?default=false"

# Set area rectangle R1
curl -X POST "http://192.168.50.1:63206/v1/thermal/temp/rectangle" \
  -H "Content-Type: application/json" \
  -d '[{"Enable":true,"ID":1,"Name":"R1","Rectangle":{"Point0":{"X":120,"Y":120},"Point1":{"X":350,"Y":120},"Point2":{"X":120,"Y":280},"Point3":{"X":350,"Y":280}}}]'

```

### `GET` / `POST /thermal/temp/frame`

Reads or configures full-frame max, min, and center tracking (`RoiFrameNet`). **Verified (`200 OK`).**

* **`GET` Query Parameters:** `default=false`

* **Live Verified `Data` Schema:**

```
{
  "FrameHigh": {
    "Enable": true,
    "TempRule": {
      "Enable": false,
      "AlarmRule": 3,
      "ThresholdTempHigh": 4032,
      "ThresholdTempLow": 2932,
      "Debounce": 5,
      "ToleranceTemp": 3,
      "TempRise": { "Enable": false, "TRTemp": 0, "TRTime": 10, "TRNum": 3 }
    }
  },
  "FrameLow": {
    "Enable": true,
    "TempRule": {
      "Enable": false,
      "AlarmRule": 6,
      "ThresholdTempHigh": 4032,
      "ThresholdTempLow": 2932,
      "Debounce": 5,
      "ToleranceTemp": 3,
      "TempRise": { "Enable": false, "TRTemp": 0, "TRTime": 10, "TRNum": 3 }
    }
  },
  "FrameCenter": {
    "Enable": true,
    "TempRule": {
      "Enable": false,
      "AlarmRule": 1,
      "ThresholdTempHigh": 4032,
      "ThresholdTempLow": 2932,
      "Debounce": 5,
      "ToleranceTemp": 3,
      "TempRise": { "Enable": false, "TRTemp": 0, "TRTime": 10, "TRNum": 3 }
    }
  }
}

```

```
# Read full-frame tracking settings
curl -s "http://192.168.50.1:63206/v1/thermal/temp/frame?default=false"

# Enable center, high, and low frame markers
curl -X POST "http://192.168.50.1:63206/v1/thermal/temp/frame" \
  -H "Content-Type: application/json" \
  -d '{"FrameHigh":{"Enable":true},"FrameLow":{"Enable":true},"FrameCenter":{"Enable":true}}'

```

### `GET` / `POST /thermal/temp/isotherm`

Reads or sets isotherm highlighting thresholds (`TempSameLineNet`).

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:** `enable` (`boolean`), `highThreshold` (`float`), `lowThreshold` (`float`).

```
# Read isotherm settings
curl -s "http://192.168.50.1:63206/v1/thermal/temp/isotherm?default=false"

# Enable isotherm
curl -X POST "http://192.168.50.1:63206/v1/thermal/temp/isotherm" \
  -H "Content-Type: application/json" \
  -d '{"enable":true,"highThreshold":100.0,"lowThreshold":20.0}'

```

### `GET` / `POST /thermal/temp/alarm/snap`

Reads or sets temperature alarm auto-snapshot behavior (`AlarmConfigNet`).

* **Query Parameters:** None

* **Request / Response `Data` Schema:** `enable` (`boolean`), `count` (`int`), `interval` (`int`).

```
# Read alarm auto-snap config
curl -s "http://192.168.50.1:63206/v1/thermal/temp/alarm/snap"

# Configure alarm auto-snap
curl -X POST "http://192.168.50.1:63206/v1/thermal/temp/alarm/snap" \
  -H "Content-Type: application/json" \
  -d '{"enable":false,"count":1,"interval":5}'

```

### `GET` / `PUT /thermal/temp/tempwidth/threshold`

Reads or sets manual temperature span/level limits (`TempWidthThresholdNet`).

* **Query Parameters:** None

* **Request / Response `Data` Schema:** `Enable` (`boolean`), `TopThreshold` (`int`), `BottomThreshold` (`int`).

```
# Read temperature span thresholds
curl -s "http://192.168.50.1:63206/v1/thermal/temp/tempwidth/threshold"

# Set manual span thresholds
curl -X PUT "http://192.168.50.1:63206/v1/thermal/temp/tempwidth/threshold" \
  -H "Content-Type: application/json" \
  -d '{"Enable":true,"TopThreshold":150,"BottomThreshold":-20}'

```

## 5. Capture, Storage & Wi-Fi Hotspot Endpoints

### `PUT /storage/snap/manual`

Triggers an on-device radiometric still capture and returns the saved file paths (`PhotoNet`).

* **Query Parameters / Body:** None

* **Response `Data` Schema:**

```
{
  "IRFile": "/mnt/sdcard/...",
  "DCFile": "/mnt/sdcard/..."
}

```

```
curl -X PUT "http://192.168.50.1:63206/v1/storage/snap/manual"

```

### `GET` / `PUT /netapp/wifi/hotspot`

Reads or updates the Thor 002's 5GHz Wi-Fi hotspot credentials (`WifiConfigNet`).

* **`GET` Query Parameters:** `default=false`

* **Request / Response `Data` Schema:** `SSID` (`string`), `Password` (`string`).

```
# Read hotspot SSID and password
curl -s "http://192.168.50.1:63206/v1/netapp/wifi/hotspot?default=false"

# Update hotspot SSID and password
curl -X PUT "http://192.168.50.1:63206/v1/netapp/wifi/hotspot" \
  -H "Content-Type: application/json" \
  -d '{"SSID":"Thor002_Custom","Password":"newpassword123"}'

```

## 6. Live Temperature Telemetry (`WebSocket 63206`)

* **Endpoint:** `ws://192.168.50.1:63206/v1/thermal/temp/template/data`

* **Payload Format:** Raw **binary frames** (`ByteString`), not JSON text.

* **Handshake & Keepalive:** No initial subscription payload is required; the camera begins pushing binary telemetry packets immediately upon connection. Keep the socket alive with a **40-second** WebSocket ping interval.

* **Byte Order:** Multi-byte numeric fields use **16-bit signed little-endian** (`int16_le` / `<h`).

### Binary Frame Byte Map

| Byte Offset | Length | Type | Field | Description | 
| ----- | ----- | ----- | ----- | ----- | 
| `0..7` | 8 bytes | — | *Header / Reserved* | Packet header / metadata (unused by app UI parsers). | 
| `8..9` | 2 bytes | `int16_le` | `highTemp` | Full-frame maximum temperature. If `highTemp == 0` and `lowTemp == 0`, the frame is uninitialized/invalid. | 
| `10..13` | 4 bytes | — | *Reserved / Coords* | Reserved / max-point coordinates. | 
| `14..15` | 2 bytes | `int16_le` | `lowTemp` | Full-frame minimum temperature. | 
| `16..21` | 6 bytes | — | *Reserved / Center* | Reserved / min-point coordinates and center telemetry. | 
| `22` | 1 byte | `int8` | `highAlarm` | High-temperature alarm flag (`1` = triggered, `0` = normal). | 
| `23` | 1 byte | `int8` | `lowAlarm` | Low-temperature alarm flag (`1` = triggered, `0` = normal). | 

### Python Binary WebSocket Reader Example

```
import asyncio
import struct
import websockets

WS_URL = "ws://192.168.50.1:63206/v1/thermal/temp/template/data"

async def read_telemetry():
    async with websockets.connect(WS_URL, ping_interval=40) as ws:
        while True:
            frame = await ws.recv()  # raw bytes
            if len(frame) >= 24:
                high_temp = struct.unpack_from("<h", frame, 8)[0]
                low_temp = struct.unpack_from("<h", frame, 14)[0]
                high_alarm = frame[22]
                low_alarm = frame[23]
                print(
                    f"len={len(frame)}B | max={high_temp} | min={low_temp} "
                    f"| highAlarm={high_alarm} | lowAlarm={low_alarm} "
                    f"| hex={frame.hex()}"
                )

asyncio.run(read_telemetry())

```

## 7. Media Server & RTSP Video Capture

### Browse & Download Saved Files (`HTTP 8080`)

```
# List directory index on the camera's microSD / internal storage
curl -s "http://192.168.50.1:8080/"

# Download a specific radiometric JPEG or MP4 file
curl -O "http://192.168.50.1:8080/<PATH_FROM_INDEX_OR_SNAP_RESPONSE>"

```

### Record Live Video Stream (`RTSP 554`)

No REST endpoint exists to start on-camera SD recording; capture the RTSP stream client-side using `ffmpeg`:

```
ffmpeg -rtsp_transport tcp -i "rtsp://192.168.50.1:554/chn0/stream0" -c copy -movflags +faststart thor_recording.mp4

```
