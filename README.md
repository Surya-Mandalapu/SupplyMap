# Supply Map

Find what you need, fast. Supply Map uses **OpenStreetMap** and **AI ranking** to show nearby stores and highlight the best option by distance, availability, and convenience.

## Features

- **Item search** – Enter a product or item (e.g. milk, AA batteries) with optional filters
- **Nearby store map** – Interactive map with store pins; tap for name, address, distance
- **AI-powered ranking** – Best store highlighted with short reasoning
- **Alternative suggestions** – AI suggests substitutes if the item is hard to find
- **Directions** – One-tap navigation to the store
- **Crowd-sourced updates** (optional) – Mark items in/out of stock to improve results

## Tech stack

- **Frontend:** Flutter (Android + Web)
- **Map:** OpenStreetMap + Nominatim
- **Backend:** Firebase (Firestore, Cloud Functions)
- **AI:** OpenAI via Cloud Functions

## Getting started

1. Clone the repo and open in your IDE.
2. Run `flutter pub get`.
3. Add Firebase (Android + Web) and run `flutterfire configure`.
4. Set up a Cloud Function for AI ranking (see `/functions` when added).
5. Run: `flutter run -d chrome` or `flutter run -d <android-device>`.

## Hackathon pitch

> We save people time, money, and frustration. Everyone shops, everyone wastes time — this app fixes that.
