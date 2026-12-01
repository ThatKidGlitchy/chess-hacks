# Chess Assist — November Update

This is a test messages not real though

Welcome to the latest build of Chess Assist, the fastest way to level up your game on chess.com and chesskid.com. This release focuses on polish, stability, and a handful of features the community has been asking about for months. The engine selector has been reworked so switching between Stockfish versions and the lighter JavaScript engines is now instant and far smoother. We've also tightened the arrow rendering so the first, second, and third picks stay crisp even on busy boards. Behind the scenes, a lot of work went into making the panel feel snappier the moment a position changes. As always, everything runs locally in your browser, so nothing about your games ever leaves your machine.

The headline addition this month is the new **BetaFish** engine, a self-contained option that plays around 1800 to 2000 strength without needing any heavy downloads. It's perfect for when you want a quick, human-feeling opponent rather than the full force of a multi-threaded Stockfish. We've also improved the detection accuracy math so the numbers line up much more closely with what you'd see on a proper review site. The win-percentage logic now weights your worst moves more heavily, which makes the accuracy score feel honest instead of flattering. If you spot anything that looks off, you can always report it over on the [issues page](https://github.com/ThatKidGlitchy/chess-hacks/issues). Your feedback genuinely shapes what gets built next, so don't be shy about sending it in.

A few smaller fixes round out the release and should make day-to-day use noticeably less annoying. Here's the short version:

- Held keybinds no longer flicker the hide-all toggle on and off
- The arrows row now hides itself cleanly on engines that only find one line
- The announcements bell you're reading this in is brand new

The hidden state now also survives a page reload, so you won't lose your setup when a game ends and the board refreshes. We've bumped a few default settings to saner values based on how most people actually use the tool. Thanks for sticking with the project, and keep an eye on this bell for everything coming down the line.
