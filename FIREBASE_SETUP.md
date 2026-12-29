# Firebase setup for Ameesha Battle live multiplayer

The game currently runs fully offline/local: Vs Bot, Pass-and-Play 2P,
async challenge codes, local leaderboard, history and groups.

Live online rooms need a dedicated Firebase project. Steps:

1. Go to https://console.firebase.google.com and create a project named
   `ameesha-battle`.
2. Add a Web app (`</>`) named `Ameesha Battle`. Copy the `firebaseConfig`
   object it shows and send it to alex, or paste it into the game config.
3. Build > Authentication > Get started. Enable:
   - Google
   - Anonymous (guest mode)
4. Build > Firestore Database > Create database. Start in production mode.
5. Firestore > Rules: replace the default rules with `firestore.rules`
   from this repo and publish.
6. Authentication > Settings > Authorized domains: add the domain where
   the game is hosted (for example the Vercel domain) plus `localhost`.

Collections used:

- `ameeshaPlayers/{uid}` — profile and leaderboard stats
- `ameeshaRooms/{code}` — live rooms, max 2 players, resolver event log
- `ameeshaMatches/{matchId}` — create-only match results (idempotent points)
- `ameeshaGroups/{groupId}` — friend groups with group codes

Note: the Firebase web `apiKey` is a project identifier, not a secret.
Security comes from the Firestore rules above, not from hiding the config.
