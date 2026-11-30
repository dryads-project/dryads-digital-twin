# DRYADS Digital Twin

A 3D wildfire simulation application built with Unity. It renders a digital twin of a real area, lets you place a fire source, set the weather conditions, and watch or fast-forward the fire spread. Conditions can be set by hand or pulled live from sensor stations and a weather service.

This repository does not contain the application itself. It is the download gateway for the packaged build.

## Download

**[Download DryadsDigitalTwin.zip](https://shared.scanlab.gr/s/zyssXHWWdWBYSWs)** (about 2.1 GB)

SHA-256: `b3466ef24229c893bba065c8670d1445280b76f011ea83aae2914378d45fd24d`

The archive contains:

| File | Contents |
| --- | --- |
| `FinalDryadsBuild.zip` | The application build (Windows executable) |
| `DRYADS_Digital_Twin_User_Manual.pdf` | User manual |
| `DRYADS_Digital_Twin_User_Manual.docx` | User manual, editable copy |

## Minimum PC requirements

- **CPU:** Intel Core i7-6800K
- **GPU:** NVIDIA GeForce GTX 1050 Ti

## Getting started

1. Download `DryadsDigitalTwin.zip` and extract it.
2. Extract `FinalDryadsBuild.zip` and run the `.exe` inside it.
3. Sign in with the credentials given in section 1.1 of the user manual.
4. Pick one of the two scenes, **NKUA** or **VVV**, and press **SELECT**.
5. Pick one of the four seasonal microclimate profiles and press **LAUNCH**.

In the 3D scene, move the camera with **W A S D**, rotate it with **I J K L**, and hold **Shift** to move faster. **Escape** opens the pause menu.

## Features

- **Fire source placement:** enter latitude, longitude and radius, or place the source with the mouse in Fire Spawn mode.
- **Environmental parameters:** temperature, humidity, wind speed and wind direction.
- **Real-time and accelerated simulation:** play in real time, step forward 5 to 20 seconds at a time, or run a fast-forward simulation over a chosen duration.
- **Data export:** CSV and JSON output on a 20 × 20 m grid, with timestamp, cell ID, coordinates, land cover, elevation, Fire Radiative Power and local weather per cell. Files are written to an `Exports` folder next to the `.exe`.
- **Sensor stations:** load stations from a configurable stations API, show them in the scene, and read their latest measurements.
- **Weather service:** fetch conditions for the simulation area from a configurable weather API.
- **Live Update:** refresh the simulation conditions automatically from stations, the weather API, or both.
- **Video streaming:** stream the view over RTMP at 720p or 1080p, 15 or 30 fps.

## Documentation

The user manual included in the archive covers every function in detail. Appendix A specifies the request and response formats that the stations API and weather service API must follow to work with the application.
