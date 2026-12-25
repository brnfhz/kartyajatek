# Proli pakli

A Hungarian multiplayer party card game for adults, played in the browser.

It works like **Match My Beat** (by Jumbo, the company behind Hitster; "Match my Mood" is one of its playlists): a song plays, and players throw in the card that fits it best. It is NOT like Hitster itself: no timelines, no guessing years, artists or titles.

## Rules of the game

1. At least 3 players: one judge, everyone else plays.
2. Everyone holds a hand of 7 cards. Each card describes a situation, e.g. "Ez szól, amikor...".
3. A random song from a playlist plays. The game does not play music, the group does that themselves.
4. Everyone except the judge secretly throws in the one card that is funniest with that song.
5. When all cards are in, they are shuffled and shown without names.
6. The judge picks the funniest. Its owner gets 1 point, and the round is over.
7. Everyone who threw a card draws a new random one, back up to a full hand.
8. The next player becomes the judge. The first judge is random.

There is no winning score. The group plays until they get bored.

### Deck rules

- Every card exists once: never in two hands, or in a hand and the deck, at the same time.
- Thrown cards go to the discard pile. When the deck is empty, the discard pile is shuffled into a new deck.
- If there are not enough cards for 7 each, everyone gets an equal smaller hand: `floor(cards / players)`, max 7. This is intended, not a bug.
- "Újrakeverés" takes back every card, reshuffles and deals new hands. Scores stay.
- "Új bíró" gives thrown cards back and passes the judge role on.
- Someone who joins mid-game gets cards and can play right away.

## Writing cards

- In Hungarian. Vulgar, proli, prosztó humour, for players aged 18+.
- One or two short sentences that make sense as a reaction to a song. Usual openings: "Ez szól, amikor...", "Erre...", "Ez megy...", "Ezt üvölti...".
- A good card is a specific, absurd scene and fits many different songs. Don't tie it to one song or artist.
- No sexual content about minors, no real private people, no slurs against groups.
- Write original cards. Don't copy text or card design from Match My Beat.

## Code

- The code is all in `index.html`, the cards are in `cards.json`. No build step, no backend.
- `cards.json` is a plain list of texts, fetched when the page loads. Only append to the end. Never reorder or delete: the index is the card's ID, and saved games use it. Fixing a typo is fine.
- The host's page runs the game engine and deals. Guests connect to it directly through PeerJS.
- The host opens the page with `#gazda` at the end of the URL, everyone else without it. There is no room code, on purpose.
- Don't change `HOST_ID` or the `#gazda` logic unless asked.
- UI text is Hungarian.
- Allman braces everywhere.

## Testing

Run `python -m http.server 8000`, then open `localhost:8000/#gazda` in one tab and `localhost:8000` in two more. Local tests use the same `HOST_ID` as the live site, so don't test during a real game.

## Git

After each finished change: check that it works, commit with a short message, and push to `main`. GitHub Pages redeploys by itself.
