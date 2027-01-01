[Русский](README.md) · **English** · [Español](README.es.md) · [简体中文](README.zh-CN.md)

<div align="center">

<img src="cover.png" alt="Словоплёт word game">

# Словоплёт

**Guess the five-letter word.** A Russian dictionary, a leaderboard, eight themes —
and a game that holds up on the subway.

[**▶ Play in your browser**](https://slovoplet.iluh.in/) ·
[**⬇ Download for Android**](https://slovoplet.iluh.in/update.php?a=download) ·
[**📖 Wiki**](../../wiki)

</div>

---

## Rules

Enter a five-letter word — the game colors each letter:

| | |
|---|---|
| 🟨 | the letter is in the right place |
| 🟦 | the letter is in the word, but in a different place |
| ⬜ | the letter is not in the word |

You have five attempts. Modes:

- **Random word** — a new word every game. Wins, streaks and times count
  toward the leaderboard if you have created a profile; you can also play
  as a guest.
- **Duel** — two players guess the same word at the same time. Above the
  board you see your opponent's bar: their attempts as colours only, without
  letters. Whoever guesses in fewer attempts wins; on a tie, the faster one.
  Quick match with a random opponent or a table for a friend by link,
  rematch and a separate duel rating.
- **Blitz** — three minutes to make as many words as you can: two or three
  letters are already open, and any word from the dictionary will do. It has
  its own rating.
- **Friends** — pick your own word and send the link: the table shows which
  of your friends is the sharpest, and the winner can get a prize — a note
  or a medal on their profile.

The dictionary is family-friendly: no words about alcohol, drugs or
violence, no swear words or slurs, and player names are checked for
rudeness.

## Themes

Eight themes: six calm colour schemes and two with character.

- **Notebook** — a squared exercise-book page with a margin, lined paper in
  the windows, handwritten letters, and squares that are not filled but
  coloured in: with a highlighter, a blue pen, a pencil.
- **Weather** — the board lives the weather outside your window: a sunbeam
  that gives the letters a tan, stars at night, leaves in the wind, drops on
  the glass and rows getting wet, snow caps and ice in frost. For players
  with a profile. Your city is determined by our own server from its own
  database — no location permission, and your address is passed to no one
  ([details](https://slovoplet.iluh.in/privacy.html)).

Both themes are on the website and in the app.

## Android app

- **Plays offline.** The board, keyboard and dictionary are built into
  the app: a game starts instantly even without a connection. The Word of the Day
  and leaderboard still depend on the server — [here is why](../../wiki/Offline).
- **Has a personality.** The game occasionally comments on what is happening:
  it notices when you overuse a single letter, make three wrong guesses or win
  on your first attempt. No more than once per game, and never at the player's
  expense.
- **Fair timing.** The timer runs only while the game is open on screen:
  minimize it and the timer stops. A game stretched out by long pauses does not
  count toward your personal best time, so records can be compared fairly.
- **Updates itself.** New versions download inside the game, without a browser.
  Android asks for permission once; after that, on Android 12 and later, updates
  install with no dialogs while the game is minimized. If you installed the game
  from a store, the store handles updates.
- **Opens on a home screen that invites you to play.** One screen: a question,
  a button and three navigation links. An unfinished game opens immediately,
  with no extra steps.
- **Nothing extra.** Under 1.5 MB, with no ads or trackers. The game does not
  ask for your camera, contacts or location; the only permission it requests is
  to install its own updates.
- **Links open in the game.** A duel link or a friend's word opens straight
  in the app, and «Send» opens the system share sheet.
- **Requires** Android 7.0 or later.

Get the file from the [releases page](../../releases) or directly
[from the website](https://slovoplet.iluh.in/update.php?a=download) — it is signed
with the same key, so updates install over the existing game.

## Desktop and iPhone

The website is a PWA, so it installs like an ordinary app: its own window
with no address bar, an icon in the Start menu or on the Home screen, and it
starts without an internet connection.

- **Windows.** A Microsoft Store release is being prepared; the built
  packages are in [`msstore/`](msstore/). Until it is live, open
  [the game](https://slovoplet.iluh.in) in Edge and click the install icon in the
  address bar — it is exactly the same app.
- **iPhone and iPad.** There is no separate app: «Поделиться» (Share) →
  «На экран „Домой“» (Add to Home Screen).
- **Chrome** on any system — the «⋮» menu → «Установить приложение»
  (Install app).

The Windows version has one property the APK does not: the package holds the
address of the website rather than a copy of the game, so new releases reach
it on their own, with no app update.

## If your version is older than 2.9.1

Since 2.9.1 the package name is `com.iluhin.slovoplet`; builds from the website
used to be `com.iluhin.fiveletters`. To your phone that is a separate app:
install the new one, sign in with your name and remove the old one. Your
profile and statistics are kept: they live on the server.

## Version history

All releases and their descriptions are on the [releases page](../../releases):
from the very first app shell, 1.4, to the current version. The newest file is
always available in the [latest release](../../releases/latest), and the
website serves the same file.

## What is in this repository

Only releases and information about the game: release notes, packages of
previous builds, the Microsoft Store packages and the wiki. The website and app source code is currently
closed.

This branch is the **stable channel**: the entire history of the game from
1.4 to the current version. There is also a [beta](../../tree/beta) branch —
a separate channel for testing partial app updates without reinstalling.
Its builds are marked as prereleases and do not appear under “Latest”.

## Questions and suggestions

[Issues](../../issues) — if the game rejects a valid word, something breaks
or you have an idea.

---

© Илья Анисимов · [iluh.in](https://iluh.in)
