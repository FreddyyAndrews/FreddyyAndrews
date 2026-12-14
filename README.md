# Hi, I'm Freddy

I'm a software engineer at [Larus Technologies](https://larus.com) and a 2025 computer engineering graduate of the University of Ottawa. I'm interested in agentic systems and how we can constrain them to solve interesting problems. My biggest interest is game theory in computing, especially computer poker and computer chess, and I've hosted hackathons and built projects for both.

## Hackathons I've organized

### Poker Bot Tournament (November 2026)

A one-day No-Limit Hold'em bot hackathon run with IEEE uOttawa and sponsored by Larus. Teams wrote a single `decide()` function, and at the end of the day every bot played in a live tournament. 23 bots were submitted. The qualifier ran 350,000 hands in about an hour, using duplicate matches (same cards, seats swapped) so the standings reflected skill rather than the deal. The top four then played a knockout bracket on a big screen, with commentary from a professional poker player and highlights such as the biggest comeback pulled from the match logs as they happened.

- [poker-hackathon-kit](https://github.com/FreddyyAndrews/poker-hackathon-kit) is the starter kit participants built from: the engine, the bot sandbox, a validator and a bot template, with the same core code that ran on tournament day.
- [poker-tournament-runner](https://github.com/FreddyyAndrews/poker-tournament-runner) is the harness that ran the event. It runs bots in Docker sandboxes with strict resource limits, supports many tournament formats, produces replayable and verifiable logs, and exposes matches over MCP so LLMs like Claude Code can take a seat at the table or iterate on a bot against a fixed benchmark.

<p align="center">
  <img src="Assets/poker-hackathon-crowd.jpg" width="420" alt="Participants watching the live qualifier standings on the projector">
</p>

<p align="center">
  <img src="Assets/poker-qualifier-standings.png" width="49%" alt="Final qualifier standings from the tournament runner">
  <img src="Assets/poker-side-prizes.png" width="49%" alt="Side prizes mined from the match logs: biggest bluffer, lowest winning showdown, most won off 7-2">
</p>

([recap on LinkedIn](https://lnkd.in/p/dXT_tuuu))

### uOttawa Computer Chess Hackathon

A one-day chess engine hackathon for more than 30 students, funded through the uOttawa Engineering Endowment Fund and run with the Minds on AI club, the chess club and the IEEE uOttawa Student Branch. Every team built a bot that played live on Lichess, and the event led to two students being hired as interns. ([recap on LinkedIn](https://lnkd.in/p/dxAM3TPg))

- [Computer-Chess-Hackathon-Starter-Code](https://github.com/uOttawa-Computer-Chess/Computer-Chess-Hackathon-Starter-Code) is the template each team started from, with Lichess bot setup and a simple engine to improve on.
- [tournament-orchestrator](https://github.com/uOttawa-Computer-Chess/tournament-orchestrator) set up and ran the matches between the teams' bots.

<p align="center">
  <img src="Assets/README_CHESS_GIF.gif" width="600" alt="FreddyyBot playing out a checkmate against Stockfish on Lichess">
  <br>
  <sub><a href="https://github.com/FreddyyAndrews/FreddyyBot">FreddyyBot</a>, my own engine, finding and playing out a checkmate against Stockfish on Lichess</sub>
</p>

## Other projects

- **[FreddyyBot](https://github.com/FreddyyAndrews/FreddyyBot)** is a chess engine I wrote from scratch in C++, with alpha-beta search, a transposition table and a perft-tested move generator. It runs on a Raspberry Pi and plays around the clock on Lichess at roughly 1900 Elo in bullet. You can [challenge it here](https://lichess.org/@/FreddyyBot).
- **[TAILS-Embedded](https://github.com/FreddyyAndrews/TAILS-Embedded)** was my capstone project: a drone that runs object detection on an edge AI accelerator and sends geotagged detections to park rangers over LoRa.
- **[Sweatris](https://github.com/bravesirrobin358/Sweatris)** is Tetris played with your body in front of a webcam. It won a challenge prize and placed third overall at uOttaHack 7.
- **[NBA-MVP-Predictor](https://github.com/FreddyyAndrews/NBA-MVP-Predictor)** is a regression model that picked 12 of 13 MVPs on held-out seasons and called Nikola Jokić's 2024 MVP in March of that year.

## What I'm interested in

Beyond games and AI tooling, I spend a lot of time reading philosophy, especially philosophy of mind and language, along with cognitive science. I care about AI alignment and about the people whose work and lives are being changed by AI, and I'd like to spend more of my career on both.

## Get in touch

The best place to reach me is [LinkedIn](https://www.linkedin.com/in/frederick-wilson-andrews/).
