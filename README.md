# Resident parking: guided enrolment

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- SDK-driven oval capture with coaching
- Your own review panel
- Quality and duplicate checks
- Retake before saving

**Unreleased** — planned

- Capture two angles per person
- Show the quality report on the review panel
- Re-enrol flow for people who keep failing
- Large-text mode for assisted enrolment

## About

A guided capture screen that coaches the resident into a good enrolment photo before saving them. Residents confirm themselves at a barrier kiosk when plate reading alone is not enough.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

## Getting started

1. `app/libs/` needs the FaceOnLive aar (plus the capture module for the guided screen); it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Sync Gradle in Android Studio (JDK 17).
4. Deploy to a phone, not an emulator.
5. Tap *Start enrolment*, follow the oval, then fill in the name and the flat no. on the review panel.

## Links

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
