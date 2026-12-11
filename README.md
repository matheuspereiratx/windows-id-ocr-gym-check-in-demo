# Trying out FaceOnLive for Gym Membership Face Check-In on Windows .NET ID OCR

Let members enter gyms and clubs with a face scan instead of a card or fob.

Use this template to explore gym membership face check-in with the FaceOnLive SDK on Windows (.NET ID OCR).

## Files

```
windows-id-ocr-gym-check-in-demo/
├── README.md
├── .gitignore
├── Program.cs
├── Controllers/VerifyController.cs
├── Services/DocumentReader.cs
├── GymMembershipCheckIn.csproj
├── frontend/index.html
├── frontend/styles.css
└── frontend/app.js
```

## Prerequisites

- .NET SDK
- Windows 10 or Windows 11
- The FaceOnLive ID Card and Passport package

## Why this starter

- Contactless member check-in at turnstiles
- Membership lookup by face match
- Liveness to prevent sharing of membership photos
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows), written in C#
- Includes a browser capture page in `frontend/` and a backend in C#

## Handling data safely

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Setup

1. Download the SDK files from [ID-Card-Passport-Recognition-SDK-Windows releases](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows).
4. Start the on-premise SDK service on port 8082, activate it with your license, then start this backend and open `frontend/index.html` in a browser.

Tip: Flat surfaces and even lighting give cleaner MRZ and OCR reads.

## Use case notes

Member check-in should take about a second. A single capture with an immediate answer works best, and the membership lookup should be cached so the turnstile does not wait on the network.

## Related SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [ID-Card-Passport-Recognition-SDK-Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows docs.
