### Hi, I'm raxv6x

I write backends in Go. Lately I've also been building a desktop app in Rust.

### [Synapse](https://github.com/card0re/synapse) · [synapse.tel](https://synapse.tel)

A skill exchange where you pay with time: teach for an hour, get 60 minutes to spend on someone else's lesson. Live, in Ukrainian.

Minutes are frozen while a lesson is pending and move in one database transaction. If nobody confirms the lesson, it settles by itself after 48 hours. Go, Postgres, WebSocket chat, a Telegram bot and React, on Cloud Run.

### [Sound](https://github.com/card0re/Sound)

A SoundCloud player for Windows with no browser engine for the interface. One process, about 18 MB of private memory while playing ([how I measured it](https://github.com/card0re/Sound/blob/main/docs/benchmark.md)). Rust and Slint.

### [trading-bot](https://github.com/card0re/trading-bot)

A Binance futures bot and the backtests behind it. I tested breakout, momentum rotation, pairs and funding carry on data they hadn't seen, with fees. None proved profitable, so it defaults to testnet. The README explains what failed and why.

**Mostly:** Go, PostgreSQL, Docker, Cloud Run. **Also:** TypeScript, React, Rust.
