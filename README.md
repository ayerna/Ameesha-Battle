# Ameesha Battle

> How well do you know Ameesha? Prove it by beating your friends in a 2D fighting game.

A browser-based trivia fighting game. Both fighters get the same question with 5 seconds to answer. Correct answers power attacks: fast answers, streaks, combos and special attacks deal more damage. First fighter to 0 HP loses.

## Play

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Modes

- **Vs Bot** — 4 difficulty levels with different accuracy and answer speed.
- **Pass-and-Play 2P** — two players on one device with hidden locked answers.
- **Async Challenge** — generate a shareable challenge code (seeded questions + target score) for a friend to beat.
- **Online Battle** — live 2-player rooms with 6-character join codes, Google or guest sign-in, synced questions and combat, reconnect, rematch, and a persistent online leaderboard (Firebase Auth + Firestore).

## Combat

| Trigger | Damage |
|---|---|
| Correct answer | 10 |
| Fast answer (under 2s) | 15 |
| Critical (fast on a 2+ streak) | 20 |
| Combo (3rd consecutive correct) | 25 |
| Special (5th consecutive correct) | 40 |

Both correct means both attack. Both wrong means nobody attacks. Wrong answers reset the streak.

## Features

- Animated neon arena fighters with punch, kick, heavy, special, hit, block, victory and defeat states
- Particles, screen shake, floating damage numbers, countdown and KO splash
- Synthesised WebAudio sound with mute
- Question Editor: add, edit, delete, import and export questions as JSON
- 24 clearly labelled demo placeholder questions; add real Ameesha questions in the editor
- Local leaderboard with points and computed titles
- Match history and local friend groups
- Profiles, questions and history persist in `localStorage`

## Tech

Single self-contained HTML file: HTML, CSS, vanilla JavaScript, Canvas, Web Audio API, `localStorage`. No build step.

## Firebase

Live multiplayer uses the dedicated `amibattle-5dbfa` Firebase project.
See [FIREBASE_SETUP.md](FIREBASE_SETUP.md) and publish
[firestore.rules](firestore.rules) in the Firebase Console.

## Roadmap

- Real Ameesha question set
- More arenas, fighters and special attacks

## License

MIT
