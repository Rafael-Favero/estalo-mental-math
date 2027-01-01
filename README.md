# Estalo – Mental Math / Cálculo mental

## What is Estalo

**Estalo** is a **mental-math training** program for your computer. You solve **addition, subtraction, multiplication and division** in timed sessions, and the program tracks your pace, your mistakes and your progress over the days.

It is not a story or action game: it is a training tool with **game elements** - points, levels, achievements, a daily streak, a daily challenge and rankings. The name comes from the Brazilian expression “deu um estalo” - the instant a calculation clicks.

It works **offline**, asks for no account or sign-up, and keeps everything on your own computer.
<br><br>


## What a session looks like

The problem appears on screen and you type the answer. **No need to press Enter**: Estalo checks as you type and moves on as soon as the answer is complete. Got it wrong? It's saved so you can review it at the end.

![Training session gif](InfoAssets/PracticeGif.gif)

![Training session screen](InfoAssets/01_ScreenPractice.png)

At the end you see correct answers, accuracy, pace (correct answers per minute), score and the problems you missed - with the right answers.

![Results screen](InfoAssets/02_SessionCompleted.png)

<br><br>

## Seven training modes

- **Classic** - random exercises within the settings you choose.
- **Speed** - maximize correct answers: mistakes cost fewer points and the speed bonus is larger.
- **Accuracy** - less time pressure: mistakes cost a lot and your pace isn't even shown during the session.
- **Endurance** - a long session that measures consistency and shows whether your pace drops over time.
- **Progressive challenge** - difficulty keeps rising throughout the session.
- **Targeted training** - practice just one skill (10 options, such as times tables, exact division, 2-digit multiplication, negatives, chained expressions).
- **Adaptive** - difficulty adjusts by itself to your accuracy and speed.

### Operations and difficulty

- Addition, subtraction, multiplication and division, in any combination.
- Easy, Intermediate, Hard and Advanced levels, or **Custom** with your own number ranges, negative numbers and chained operations with parentheses.
- Three kinds of division: whole result, decimal result, or quotient and remainder (typed as `3r2`).
- 10 ready-made skills: quick addition, mental subtraction, times tables, mental division, tens and hundreds, 2×2-digit multiplication, whole-number division, mixed calculations, chained operations and negative numbers.
- Sessions from 30 seconds to 10 minutes, or any length you set.

![Operations and difficulty settings](InfoAssets/03_TrainMenu.png)

<br><br>
## Find your weak spots, then practice them

**Where to focus** compares each kind of exercise (the 7 times table, subtraction with borrowing, and so on) with your own overall performance over the last 90 days, and names the ones that are clearly slower or less accurate. It needs at least 8 attempts of a kind before it says anything.

One click starts **recommended practice**: 20 exercises, mostly from up to three weak kinds, plus a few you already do well. The card tells you why each kind was picked.

To check whether practice is working, take the **benchmark test**: 3 minutes with the same rules every time (addition with carrying, subtraction with borrowing, times tables 3–9, 2-digit × 1-digit multiplication and exact division, in blocks of four). Difficulty never adapts and no answers are shown. You get the median time and accuracy for each block, and your results over time.

![Weak spots and benchmark test](InfoAssets/04_TrainResult.png)

<br><br>
## Learn the mental shortcuts

The built-in **Tips & Techniques book** covers **38 mental-math techniques** - smarter ways to add, subtract, multiply and divide - at basic, intermediate and advanced levels, with **133 practice exercises**. Each technique is explained **step by step** (you reveal one step at a time) and you can search by code, word or calculation. Available in English and Portuguese.

Then take the technique into a **Targeted** session and try it out.

![Tips & Techniques book](InfoAssets/05_Library.png)

<br><br>
## See whether you're improving

- **Statistics** by operation and by number of digits, with a weighted pace and a comparison against your own history.
- **History** of every session, with filters and **CSV export**.
- **Local rankings** (your best sessions, by operation and by difficulty).
- **XP and levels**, **20 achievements**, a **day streak** and a **daily challenge** generated from the date (works offline, no server).
- A configurable daily practice goal.

![Statistics screen](InfoAssets/06_Statistics.png)

These numbers describe your performance on these tasks. They do not measure intelligence or general cognitive ability.

<br><br>
## Make it yours

- **Light, dark** or system theme.
- **7 accent colors** (or your own hex color - text contrast is adjusted automatically).
- Adjustable exercise size.
- English and Portuguese (Brazil).
- Optional 30 s warm-up and cool-down (not counted in your stats), optional countdown and mandatory break.

![Appearance settings](InfoAssets/07_Configurations.png)

<br><br>
## Controls

| Key | Action |
| --- | --- |
| Digits, <kbd>-</kbd>, <kbd>.</kbd> or <kbd>,</kbd> | Type the answer (comma or period decimals accepted) |
| <kbd>Enter</kbd> | Confirm the typed answer |
| <kbd>Tab</kbd> | Skip the problem (counts as a mistake, configurable) |
| <kbd>Esc</kbd> | Pause |
| While paused: <kbd>Enter</kbd> / <kbd>Space</kbd> / <kbd>Esc</kbd> | Resume |
| While paused: <kbd>E</kbd> · <kbd>D</kbd> | End and save · Discard |
| On results: <kbd>R</kbd> <kbd>N</kbd> <kbd>H</kbd> <kbd>C</kbd> <kbd>M</kbd> <kbd>P</kbd> | Repeat · New session · History · 30 s cool-down · Menu · Skip break |

<br><br>
## Your data stays with you

No account, no ads, no tracking. The program **makes no network connections**; your history lives in a local SQLite database.

<br><br>
## Requirements & play

**Linux (x86-64)**

- X11 or Wayland desktop with OpenGL/EGL (Mesa works).
- Usual libraries: libxkbcommon, libEGL/libGL, libX11.
- Portable - No installation required. Simply run the executable file. Check the file properties to ensure that the "Allow executing file as a program" option is enabled.

**Windows (x86-64)**

- Single `.exe`. Windows may show a SmartScreen warning because the file is unsigned.
- Portable - No installation required. Simply run the executable file.

User data: 
`~/.local/share/math-trainer` (Linux) ·
`%LOCALAPPDATA%\math-trainer` (Windows).

The program starts **fullscreen with no title bar**; to quit, use **Exit** in the sidebar.

<br><br>
## Notes

- This is **version 1.1.0**, made by one person; expect some rough edges. Bug reports are welcome in the comments on the itch.io page.
- There is **no sound** (no music, no effects).
- There is no browser version: Estalo is a native program.
- Screenshots on this page use a sample history (fictional data) on the statistics and ranking screens.
- **Free of charge:** Estalo is free and will remain free. Please download it only from the official itch.io page. There is no paid or "Pro" edition; any version offered as such is not official.
- **Offline use and privacy:** the game works offline and contains no advertising or telemetry.
- **Updates:** the game does not notify you of new versions. Improvements will be released on the itch.io page, so please check it occasionally or follow me on itch.io.

<br><br>
## What's in game base (1.0.0)

- 7 modes
- Daily challenge
- 20 achievements
- Local rankings
- 38-technique book
- CSV export
- Themes and accent colors
- English and Portuguese languages

## What's new (1.1.0)

- Where to focus and recommended practice.
- Benchmark test with results over time and an optional reminder every three weeks.
- The solution appears when you skip (can be turned off).
- To review list on the results screen.
- 0.4-second window to fix a typo.
- Built-in help (`Ctrl+8`; About moved to `Ctrl+9`).
- Adaptive mode can resume near the level where you stopped.

### Changed

- Redesigned home screen.
- Records and comparisons now use only equivalent sessions, so some may look reset.
- The quotient limit applies to every division mode, and non-exact division is never chained.
- At levels 8–10, at most half of the exercises are chained.
- History shows mistakes and skips in separate columns, and results explain level changes.

<br><br>
## Verify your download (SHA-256)

| Platform | File | SHA-256 |
| --- | --- | --- |
| Windows | `Estalo-WindowsPortable.exe` | `c4b390247d12e25bcf933e30aa7389e25dbd5b6d45876a83dbf2c0a952fa8e71` |
| Linux | `Estalo-LinuxPortable` | `a2af593772c5a37710296685f03e0a6f11a1d23fcbfca9653541e5cd23bb67c1` |

Compute the hash of the file you downloaded and compare it with the table. It must match character for character (upper or lower case does not matter). If it does not, delete the file and download it again.

**Windows (PowerShell):** `Get-FileHash .\Estalo-WindowsPortable.exe -Algorithm SHA256`

**Linux:** `sha256sum Estalo-LinuxPortable`

<br><br>
## License

**Estalo – Mental Math / Cálculo mental**\
Copyright © 2027 Rafael Antônio Favero. All rights reserved.

Permission is hereby granted to use this software free of charge, for personal, educational or commercial purposes, and to share the original, unmodified file together with this notice.

You may not sell this software, modify it, decompile it, or redistribute altered versions of it, except where such restrictions are prohibited by applicable law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE AUTHOR SHALL NOT BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM THE USE OF, OR THE INABILITY TO USE, THIS SOFTWARE.

<br><br>
## Credits & support

Created by **Rafael Antônio Favero**. Built with **Rust**, **egui/eframe** and **SQLite**; font: **Ubuntu Light** (Ubuntu Font Licence).
