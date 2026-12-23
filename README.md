# NoPop Gem Sweep (Android)

A family-friendly logic game for Android: dig up every safe tile and collect
the gems, but flag the hidden traps before you step on one. Numbers tell you
how many traps touch each tile, so every board is a little deduction puzzle.
**15 levels, a daily board, and free play in three sizes.** Works fully
offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the
middle of your game, no accounts, no lives, no energy timers, and no
network needed. They work fully **offline** and never interrupt play to
sell you something. Gem Sweep is part of the NoPop family of ad-free
games and apps; every NoPop title keeps this promise.

## Features

- **15 levels in 3 gem fields** (5 levels each): Gem Meadow (8×10),
  Crystal Cave (10×14) and Deep Vault (12×18). Traps get denser as you
  climb. Finish a level to unlock the next; locked levels are greyed out
  with a lock, and any unlocked level can be replayed at any time.
- **Daily board**: one seeded puzzle per day — the same board all day, a
  fresh one tomorrow. Your completion, best time and day streak are saved.
- **Free play**: Easy (8×10, 10 traps), Medium (10×14, 24 traps) and Hard
  (12×18, 40 traps), with best times saved for each size.
- **Fair and friendly**: your first dig is always safe, blank areas clear
  automatically, and a traps-left counter and timer sit in a small dimmed
  corner HUD — no popups in the middle of the screen during play. The pause
  screen only appears when you tap pause; the results screen appears only
  after a board ends.
- **Stars**: ★ for clearing the board, ★★ for beating the level's par time,
  and ★★★ for clearing it well under par with no wrong flags. Progress,
  stars and best times are saved on-device.
- **Touch-first**: tap to dig, long-press to plant a 🚩 flag, or switch to
  Flag mode and tap. Tap a number whose flags are all placed to dig its
  remaining neighbours at once. Haptic feedback and synthesized sounds with
  a mute toggle. No zoom, no scrolling, no network.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/GemSweep-v1.0.apk`.

## Install

[⬇ Download GemSweep-v1.0.apk](https://github.com/minhasar/gem-sweep-android/releases/download/v1.0/GemSweep-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[minhasar.github.io/nopop](https://minhasar.github.io/nopop/).

NoPop by Maximozzilla.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, pick any
   unlocked level from **Levels**, try today's **Daily Board**, or choose a
   size in **Free Play**.
2. **Tap** a tile to dig it up. Your first dig is always safe.
3. A number shows how many **traps** touch that tile, counting diagonals.
   Blank tiles clear their neighbours automatically.
4. Think a tile hides a trap? **Long-press** it to plant a 🚩 flag — or
   switch to **🚩 Flag** mode at the bottom and tap. Long-press or tap
   again to remove a flag.
5. Dig up **every safe tile** to win and earn up to ★★★. Step on a trap
   and the board ends — no lives lost, just tap **Play again**.
