# solana-backrun-searcher1

# Solana backrun searcher: copy trading on pump.fun

Solo operator. One server in Amsterdam.

## What it does
- Follows a short list of wallets on pump.fun.
- When one of them buys, it sends one buy that aims for the place
  directly behind that transaction, then sells on its own rules.
- Planned next: sniping new launches, also behind the trigger only.


## Conduct
- Backrun only: trades are placed behind their trigger, never ahead of it.
- No front-running, no sandwiching.
- Will honor dontfront / jitodontfront markers.
- No spam: a trade is sent only against a real trigger.
- Will share records and metrics during a pilot.

## Status
Early. First live run in December 2026, ten attempts at small size.
Copies landed in the trigger's block but not directly behind it, which is
why I am applying. Data source: Helius.
