# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A simple Python weather application that determines the user's location and displays current weather information. The app attempts to use macOS CoreLocation for GPS coordinates, falling back to IP-based geolocation. Weather data comes from the Open-Meteo API.

## Running the Application

```bash
# Run the weather app
python3 weather_app.py

# Or make it executable and run directly
./weather_app.py
```

## Project Structure

- **weather_app.py** — Single entry point containing all application logic

The app is organized into functional sections:
- Location detection (GPS via CoreLocation, then IP-based fallback)
- Weather API integration (Open-Meteo)
- Weather code decoding (WMO weather codes to descriptions)
- Main orchestration loop

## Dependencies

The application requires:
- **requests** — HTTP library for API calls
- **pyobjc-framework-CoreLocation** — macOS CoreLocation bindings (optional, for GPS support)

macOS CoreLocation is optional: the app gracefully falls back to IP-based geolocation if the CoreLocation bindings are not available.

## Key Implementation Details

**Location Detection Flow:**
1. Attempt GPS via `CLLocationManager` (macOS only)
   - Requires user permission (System Preferences → Geolocation for terminal)
   - Auth status codes: 0 = not determined, 3 = denied
2. If GPS unavailable or missing permission, use IP-based geolocation via `ipapi.co`
3. Returns location object with latitude, longitude, and metadata

**Weather API:**
- Uses Open-Meteo free API (no authentication required)
- Requests: temperature, humidity, weather code, wind speed
- Auto timezone detection based on coordinates

**Weather Code Decoding:**
- Uses WMO weather code standard (codes 0-99)
- Codes map to descriptions like "Ясно", "Дождь", "Гроза"
- Unknown codes default to "Неизвестно"

## Development Notes

- The application is written entirely in Russian (comments, user-facing output, variable names)
- Error handling uses try/except with user-friendly messages and emoji indicators
- No external configuration files; hardcoded API endpoints are stable free services
- The script is executable (shebang: `#!/usr/bin/env python3`)

## macOS-Specific Behavior

The app is optimized for macOS but works on any platform:
- On macOS: attempts to access user's precise location via CoreLocation
- On other platforms: silently falls back to IP-based detection (CORELOCATION_AVAILABLE = False)
- IP geolocation provides city, country, and timezone information in addition to coordinates

## Testing the Application

When testing:
1. If running on macOS, ensure location permission is granted to terminal/Python
2. Expect network latency (requests to `ipapi.co` and `open-meteo.com`)
3. IP-based location may be less accurate than GPS; use known coordinates to verify API handling
4. Weather codes can be tested with known conditions against the WMO weather code standard
