# Exchange selfie step (threshold tuner)

Helps you pick a match threshold for the traders from your own photos instead of guessing.

## When to use this

- Adds a liveness-gated selfie to withdrawals above a limit.
- You want everything on the phone, with no server round trip
- You are happy to read and change about a dozen small Kotlin files

## When not to

- You need to check ID documents as well. Use https://github.com/faceonlive/idv-agent instead.
- You need central matching across many sites. This keeps its data on one device.
- You need a security-certified product. This is example code.

## Setup

1. Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
2. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
3. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
4. Use a physical device; liveness needs a real camera.
5. Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

## Under the hood

Select a batch of photos named `person_1.jpg`, `person_2.jpg` and so on. The app compares every pair, treats pairs with the same prefix as the same person, and sweeps thresholds to show false accept and false reject rates plus the equal-error point.

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.
