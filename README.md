# PearTutor

Peer tutoring for students who trade help instead of paying for it. You list what you can teach and what you're stuck on, and PearTutor pairs you with students for two-way swaps.

**[Open the live demo](https://freedomwarriorx86.github.io/peartutor/)**

![PearTutor matching two students for a two-way tutoring swap](docs/peartutor.jpg)

## What it does

- **Matches** ranks swap partners. Two-way swaps (you teach them, they teach you) come first, and shared free time raises the score.
- **Week** is a lunch and after-school grid for booking sessions. Move or cancel sessions, and mark one done to rate it and note what you covered.
- **Chat** has direct messages with swap partners and a group chat for each study group. You can send a session request right in the conversation, and it books with one tap.
- **Asks** is a help board: post what you're stuck on, offer help on asks in subjects you teach, and accept offers on your own.
- **Students** lists everyone in the swap, searchable by name or subject. The **Leaderboard** ranks tutors per subject with chess-style Elo ratings: each rated session is a game against the average tutor in that subject, new tutors move faster, and a ? marks a provisional rating (under five rated sessions). Tiers run Seedling, Sprout, Ripe, Golden pear.
- **Insights** shows which subjects need more tutors and suggests study groups at the time most of the students are free.
- **Your page** shows hours given and received, thank-you notes from students you've helped, and badges for swapping, asking and helping.

A switch in the top bar flips between light and dark mode.

## Run it locally

```bash
git clone https://github.com/freedomwarriorx86/peartutor
cd peartutor
python3 -m http.server 8080   # then open http://localhost:8080
```

The app is a single `index.html` in plain HTML, CSS and JavaScript, with no build step. It opens with sample students so you can try every feature, and the sample resets when you reload.

Built for CosmoHacks 2026 ("Tech for Student or Community Life").

## License

MIT. See [LICENSE](LICENSE).
