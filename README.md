# Le Dé — FR/EN Dice Translation Game

## Deployment
Drop `dé-game.html` in your root. Static file, no build step, no backend.

## Architecture
Single HTML file. All state in-memory or `localStorage`.

| Key             | Contents                        |
|-----------------|---------------------------------|
| `dé-words`      | Custom word pairs (JSON array)  |

No settings or scores persist — game state is session-only by design.

## Screens
1. **Setup** — configure players, mode, difficulty, penalty, win condition → Start
2. **Pass screen** — full-screen handoff banner between turns (hot-seat)
3. **Game screen** — active play
4. **Win banner** — final results with replay or new game options

## Multiplayer
- 1–6 players, names entered at setup (blank → "Joueur N")
- Turn order shuffled once at game start, loops for the full game
- Pass screen shown between every turn (players.length > 1)
- `↩` header button returns to setup without saving

## Score Modes
| Mode        | Behaviour                                                  |
|-------------|------------------------------------------------------------|
| Individuel  | Each player has their own score. Ranked scoreboard shown.  |
| Groupe      | One shared score. All players contribute to the same pool. |

## Win Conditions
| Condition    | Individual                              | Groupe                        |
|--------------|-----------------------------------------|-------------------------------|
| Libre        | No end. Freeplay.                       | Same.                         |
| Score cible  | First player to reach N wins.           | Group reaches N together.     |
| Manches      | N rounds × players (e.g. 10×4 = 40)    | Same total.                   |
| Temps        | Timer counts down; best score wins.     | Timer counts down; group wins if target met. |

## Game Loop
1. Current player clicks die → d6 roll → random word, random direction (FR→EN or EN→FR)
2. Type answer → exact match (case-insensitive)
3. Correct: score += die roll value. Wrong: penalty applied.
4. Click "Tour suivant" → pass screen → next player

## Penalty Options
- **Aucune** — no penalty
- **Valeur du dé** — lose the roll value
- **Montant fixe** — lose a configurable flat amount

Score floors at 0 in all cases.

## Word Pool
- 55 built-in pairs (20 easy, 20 medium, 15 hard)
- Custom words via 📚 panel: add manually or import CSV
- CSV format: `français,english,tier` (tier optional, defaults to medium)
- Built-in words are protected (cannot be deleted)

## Key Behaviours
- Enter key submits answer, or advances turn if answer already given
- Difficulty is multi-select: combine tiers to widen the pool
- Timer turns red and pulses at ≤10s
- Scoreboard sorts by score descending; current player highlighted with dot
- Replay reuses same player list with a new shuffled turn order