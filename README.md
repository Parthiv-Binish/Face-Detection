# Face Detection Dashboard

A React-based frontend prototype for a camera monitoring and face-detection workflow. The interface displays a camera stream and requests a face count from a separate detection API.

## Current scope

- React interface built with Vite.
- Camera feed component configured to display a video stream.
- Face detection action that requests a count from an API.
- Displays the face count returned by the API.

## Architecture

This repository contains the frontend only. It expects two separately running services:

| Service | Default endpoint | Purpose |
| --- | --- | --- |
| Camera stream | `http://localhost:5001/video_feed` | Supplies the video stream |
| Detection API | `http://localhost:8000/detect-faces/` | Returns a `faces_detected` value |

The camera and detection services are not included in this repository. The frontend therefore requires compatible services to be running locally before the complete workflow can be tested.

## Tech stack

- React 19
- Vite 6
- JavaScript
- Axios
- react-speech-recognition (dependency currently present in the project)

## Run the frontend

### Requirements

- Node.js and npm
- A compatible camera-stream service
- A compatible face-detection API

### Install and start

```bash
git clone https://github.com/Parthiv-Binish/Face-Detection.git
cd Face-Detection
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build

```bash
npm run build
npm run preview
```

## Current status and limitations

This is a frontend prototype, not a self-contained or production-ready face-recognition system. The backend services, detection model, deployment configuration, authentication, and production API configuration are not included here. The default service URLs are local development endpoints.

## Repository

[Parthiv-Binish/Face-Detection](https://github.com/Parthiv-Binish/Face-Detection)
