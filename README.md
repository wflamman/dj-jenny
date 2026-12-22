# 🎧 DJ Jenny

**A neon rhythm game where you run the hottest (and most chaotic) voice channel on the server.**

[**▶ Play now**](https://YOUR-USERNAME.github.io/dj-jenny/) · PC and keyboard only

![DJ Jenny gameplay](screenshot.png)

## Welcome

Jenny is on the decks, the channel is full, and everyone has a song request. Hit the notes, mix in the good tracks and keep the cursed ones far away from the speakers. If the vibe runs out, so does your audience.

## Features

- 🎵 Music generated live in the browser, with a new melody every time a song starts
- 🔀 Each track has its own tempo, sound and note pattern
- 📨 Song requests that shake harder the longer you leave them
- ☠️ Cursed requests that test your reflexes *and* your judgement
- 💬 An animated DJ who has opinions about your choices

## How to play

| Key | Action |
|---|---|
| <kbd>←</kbd> <kbd>↓</kbd> <kbd>↑</kbd> <kbd>→</kbd> | Hit the notes as they reach the line |
| <kbd>Q</kbd> | Accept the highlighted request |
| <kbd>R</kbd> | Reject the highlighted request |
| <kbd>Esc</kbd> | Pause |

1. Click **Join Voice Channel**.
2. Hit arrows on time to build your combo. The score multiplier goes up every 10 hits, to a maximum of x4.
3. Answer requests within 6 seconds. An accepted song is mixed in a few seconds later.
4. Keep the **Channel Vibe** bar above zero.

## Scoring

| Event | Points |
|---|---|
| Perfect note | 100 × multiplier |
| Good note | 50 × multiplier |
| Accept a good request | +300 |
| Reject a cursed request | +250 |
| Reject a good request | −100 |
| Ignore any request | −300 |
| Accept a cursed request | −500 |

## Run it locally

No build step and no installation. Download `index.html` and open it in a modern desktop browser. The window needs to be at least 900 px wide.

## Make it your own

Friend names, song titles, cursed requests and Jenny's lines are at the top of the script in `index.html`, under `EDIT THESE`.

## Built with

Plain HTML, CSS and JavaScript, using Canvas, SVG and the Web Audio API.
