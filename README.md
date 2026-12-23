# Parkin

![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

An Android parking app where drivers see and reserve parking spaces, and parking operators update them in real time.

## Features

**Drivers**
- Email sign up, login and password reset
- List of parking locations with distance and hourly price
- Live space status, synced through Firebase Realtime Database
- Reserve a space and open directions in Google Maps
- Current location on a map
- English and Nepali interface

**Operators**
- Separate screens for their own parking location
- Mark spaces as occupied or available

| Colour | Meaning |
|---|---|
| Green | Available |
| Yellow | Reserved |
| Red | Occupied |

## Tech stack

Java, Android Views with XML layouts, Firebase Authentication, Firebase Realtime Database, Google Maps SDK, Play Services Location. Minimum Android 7.0 (API 24).

## Getting started

1. Clone and open in Android Studio:
   ```bash
   git clone https://github.com/Sujan612/Parkin.git
   ```
2. Create a Firebase project, enable Email/Password authentication and Realtime Database, and replace `app/google-services.json` with yours.
3. In `app/src/main/AndroidManifest.xml`, replace `YOUR_API_KEY` with your Google Maps API key.
4. Run on a device or emulator.

New accounts are drivers. To make an operator, set the user's `role` to `operator` and `work` to `cosmos` or `bhatbheteni` in the database.

## Status

A prototype. Parking locations are fixed in the code, two of them have space layouts, and promo codes are placeholders. It is not ready for production use.

## Contributors

Built as a team project by [Sujan Khatri](https://github.com/Sujan612) with contributors `sulakshya`,'bipul' and `saurya30`.
