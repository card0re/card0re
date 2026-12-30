### Hi, I'm raxv6x

I write backends in Go. Lately I've also been building a desktop app in Rust.

### [Synapse](https://github.com/card0re/synapse) · [synapse.tel](https://synapse.tel)

A site where people teach each other and pay with time instead of money. Teach for an hour and you can spend that hour learning something from someone else. It's in Ukrainian.

I built it with Go, Postgres and React, and it runs on Cloud Run. There's a chat, and a Telegram bot for login and lesson reminders. When you book a lesson, the minutes are held until it's over, so you can't spend them twice.

### [Sound](https://github.com/card0re/Sound)

A SoundCloud player for Windows with no browser engine for the interface. One process, about 18 MB of private memory while playing ([how I measured it](https://github.com/card0re/Sound/blob/main/docs/benchmark.md)). Rust and Slint.

### [trading-bot](https://github.com/card0re/trading-bot)

A Binance futures bot and the backtests behind it. I tested breakout, momentum rotation, pairs and funding carry on data they hadn't seen, with fees. None proved profitable, so it defaults to testnet. The README explains what failed and why.

**Mostly:** Go, PostgreSQL, Docker, Cloud Run. **Also:** TypeScript, React, Rust.
