# REVENANT

A web page with something living in it. A small language model runs in your browser on WebGPU, with no server and no API calls. It watches how you move, hover and wait, speaks to you in short lines, rewrites the page's own words and remembers you when you come back.

**Live: [revenant-lyart.vercel.app](https://revenant-lyart.vercel.app)** (desktop Chrome or Edge, or Safari 26+)

![The REVENANT page: green fog behind the title, the line "you arrived. i'm with you now." in the centre, the words DOOR, MIRROR, NAME and LEAVE in the corners, and a "LOCAL · NO SERVER" mark at the bottom](docs/hero.jpg)

## Try it

The first visit downloads the model weights (`Qwen2.5-0.5B-Instruct`, a few hundred MB) once. The browser caches them, so later visits start fast. Once it has loaded, you can unplug the network and it keeps talking.

Then wait, hover the corner words, move fast, switch tabs or leave and come back. It notices. Turn on VOICE to hear it whisper. Open the dev console; it leaves notes there too.

## Run it locally

```sh
git clone https://github.com/Takramer/revenant.git
cd revenant
npm install
npm run dev
```

It needs WebGPU. Without it, the page says so instead of loading the model.

## How it works

There is no framework and no backend. Everything below runs in the tab.

```mermaid
flowchart LR
  U["You<br/>hover, idle, fast moves,<br/>tab switches, return visits"] --> O["Observations<br/>(last 12)"]
  O --> M["Model in the browser<br/>web-llm + WebGPU"]
  M -->|"JSON: say, mood, rewrite"| S["Typed line<br/>and optional voice"]
  M --> F["Mood drives<br/>the fog shader"]
  M --> W["Rewrites a<br/>word on the page"]
  O --> L[("localStorage<br/>memory")]
```

1. **Watch.** `src/main.js` turns what you do into short plain-text notes, such as "they hovered the word LEAVE for 4 seconds", and keeps the last 12. Each note also nudges the mood.
2. **Think.** About every 14 seconds when something new has happened, and every 40 seconds otherwise, `src/entity.js` sends a short report to the model through [`@mlc-ai/web-llm`](https://github.com/mlc-ai/web-llm). A JSON schema constrains the reply to three fields: a line to say, a mood, and an optional rewrite of one word.
3. **Stay in character.** If a reply breaks character, it tries once more, then falls back to a hand-written line from `src/persona.js`, which also holds the voice, the prompt and the examples.
4. **Act.** The line types out at a speed set by the mood. A rewrite can replace DOOR, MIRROR, NAME, LEAVE or the subtitle, up to six times a visit.
5. **Feel.** `src/backdrop.js` is one WebGL fog shader. Warmth moves its hue from cold blue to ember; agitation sets how fast it churns and how bright it glows.
6. **Remember.** Visits, mood, the last line and the last thing you did save to `localStorage`, so the next visit picks up where you left off.

To change who haunts the page, rewrite `src/persona.js`.

## License

MIT. See [LICENSE](LICENSE).
