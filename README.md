# Age check with liveness (React Native)

Confirms a live person is present before an age-gated sale. This is the React Native version, written in TypeScript.

Liveness only, one capture. Only a pass or fail goes back to the app.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

I tested this on a couple of devices only. Your results may differ.
