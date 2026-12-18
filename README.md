# Chord Studio

Build a trading agent in Python, test it on Chord's data at the price Chord's router would pay for your size, then trade
with it on paper or from your own wallet, inside limits you set.

[Download for Mac](https://github.com/tuantqse90/chord-studio/releases/latest) · [getchord.xyz/studio](https://getchord.xyz/studio) · [Docs](https://getchord.xyz/docs)

![Chord Studio: a test of the RSI dip bot on MON](studio.webp)

A past test, not a promise of what comes next.

## What it does

1. **Test.** Studio replays Chord's candles and prices every order at what Chord's router would pay for that size. The last
   20% of the data stays locked for one final check.
2. **Paper.** The same file on live Chord quotes. Every order is priced, nothing is sent.
3. **Live.** The same file from your own wallet, signed on your Mac, inside the limits you set: dollars per order and per
   day, price impact, the tokens you allow, and "ask me first". Stop all works from the app, the menu bar or Terminal.

A bot is one file:

```python
from chord_studio import Bot, Param


class RsiDip(Bot):
    """Buy MON when RSI 14 falls under 30, sell over 55."""
    token = "MON"
    size_usd = Param(5000)

    def on_bar(self, bar):
        r = self.rsi(14)
        if not self.position and r < 30:
            self.buy(self.token, usd=self.size_usd)
        elif self.position and r > 55:
            self.sell(self.token)
```

## Install

### Mac

macOS 12 or later. One disk image per chip, in [Releases](https://github.com/tuantqse90/chord-studio/releases/latest): `aarch64` for Apple silicon, `x64` for
Intel. Open it and drag Chord Studio to Applications.

This build is not signed with Apple yet, so macOS stops it the first time: open System Settings, Privacy & Security, and
press Open Anyway. The app carries its own Python.

### Linux, or any machine with Python 3.10

```
pip install https://github.com/tuantqse90/chord-studio/releases/download/v0.1.0/chord_studio-0.1.0-py3-none-any.whl
curl -LO https://github.com/tuantqse90/chord-studio/releases/download/v0.1.0/rsi_dip.py
chord-studio test rsi_dip.py
chord-studio serve --headless
```

The host listens on that machine only; reach it from elsewhere through an SSH tunnel. `chord-studio docs` prints the whole
library.

## Your keys and your money

- Testing and paper need no account and no wallet.
- A key you bring stays in the Mac's Keychain, behind Touch ID. Chord never sees it.
- The app signs only swaps on Chord's router and approvals for it, inside the caps you set.
- A bot's code never sees the key.
- Live is new in this version, and a bot can lose money. Start on paper, then with small orders.

## This repository

Releases and issues for Chord Studio. The app is free to use; its source is not published here. Found a bug or want a
feature? [Open an issue](https://github.com/tuantqse90/chord-studio/issues). Never paste a key or a seed phrase there.
