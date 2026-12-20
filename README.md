# Echo — English speaking lab

A small web app for practising **American English speaking and listening**, built with no server, no accounts, no API keys and no paid services.

Open it, hear a sentence read in an American voice, say it back, and get a word-by-word check of what actually came out of your mouth — plus speed, pauses and filler words.

## What it does

- **تمرين (practice)** — 55 sentences in three levels (everyday, projects, interview shape) plus American sound drills. Listen, repeat, and see which words landed and which did not.
- **اتكلم (free talk)** — an open question, up to two minutes of talking, then a report: words, words per minute, filler words (`um`, `like`, `you know`), long pauses.
- **كلمات (words)** — 30 words Egyptians usually pronounce with the wrong vowel or consonant, each with the American version written the way it sounds.
- **تقدم (progress)** — streak, minutes spoken, attempts, average accuracy, last 14 days, and a summary you can copy into Genius.

## How the feedback works

| Signal | How |
| --- | --- |
| Which words landed | Browser speech recognition (Web Speech API, `en-US`), compared to the target sentence with an LCS alignment; near-misses such as *water/wader* are marked amber instead of red |
| Speed | words ÷ speaking time, in words per minute |
| Long pauses | Web Audio analyser on the microphone stream, gaps over 1.1 s |
| Filler words | counted from the transcript |

## What it cannot do

It does not score pronunciation phoneme by phoneme. If the recogniser hears the right word, the app is satisfied, even if the vowel was off. That kind of scoring needs a paid speech service. The app says so on its own progress screen instead of pretending otherwise.

Speech recognition needs Chrome (desktop or Android) and an internet connection, because Chrome's recogniser runs on the vendor's servers. Without it the app still works in typing mode.

## Run it

Open `index.html`. That's the whole app: one file, no build step, no dependencies. Progress is stored in the browser's `localStorage` on the device.

## Link to Genius

The header links to the [Genius study manager](https://mero20041-sketch.github.io/Abdo_Stady_Manger/), and Genius's English tab links back here. Progress is kept per app: there is no shared login between the two.
