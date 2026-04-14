# Swingalytica

We build open tools for golfers and golf developers.

## Products

**[Swingalytica](https://swingalytica.com)** — Golf swing analytics platform. Upload your Garmin Approach R10 data and get structured, comparable statistics and actionable insights.

**[RealGolf.Games](https://realgolf.games)** — Online golf training games. Practice your game with intuitive exercises like Vier Gewinnt, Exakt, and Precision.

## Open Source

| Repository                                           | Description                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------- |
| [ggn](https://github.com/swingalytica/ggn)           | GGN (Golf Game Notation) — open format for golf game data            |
| [cli](https://github.com/swingalytica/cli)           | Official CLI — parse and work with GGN files (`swingalytica` on npm) |
| [database](https://github.com/swingalytica/database) | Monthly GGN data dumps from RealGolf.Games, licensed under CC BY 4.0 |

## GGN Format

GGN is our open data format for golf game data exported from RealGolf.Games. Monthly dumps are published at [database.realgolf.games](https://database.realgolf.games) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

```bash
pnpm add -g swingalytica
swingalytica ggn -i 07-2026.ggn
```

## Links

- [swingalytica.com](https://swingalytica.com)
- [realgolf.games](https://realgolf.games)
- [database.realgolf.games](https://database.realgolf.games)
- [info@swingalytica.com](mailto:info@swingalytica.com)
