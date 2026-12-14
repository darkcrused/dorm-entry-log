# dorm-entry-log — audit trail for residents

Logs every decision for the residents to an append-only file, with no images, and can purge by age.

Early and small. The flow works end to end in the sample, but expect rough edges.

## Run it

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
4. Plug in an arm64 phone and run the `app` configuration.
5. Identify a few photos, then watch the history fill. *Purge* removes old entries.

## Before you use this for real

- [ ] Get consent and write down how long you keep each resident's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Late at night the lobby is dark. Check the minimum light your tablet needs and add a lamp rather than lowering the threshold.

## Credits

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.
