# Guitary

Learn guitar theory step by step: note names, reading music, songs, scales and chords, plus practice tools (note quiz, ear training, tuner, metronome). The app can listen to your guitar through the microphone.

Live site: https://abuzerad.github.io/guitary/

## Google sign-in and saved progress

Sign-in and progress use Firebase (Authentication with Google, and Cloud Firestore).

1. Paste your Firebase web app config into `firebase-config.js`.
2. In Firebase Authentication, enable the Google provider and add `abuzerad.github.io` to Authorized domains.
3. Create a Firestore database and publish the rules in `firestore.rules`.

While `firebase-config.js` is `null`, the app runs in test mode and saves progress only in the browser.
