+++
date = '2025-09-22T20:24:11+02:00'
draft = false
title = 'Arduino MP3 Player'
kicker = 'Project 05 · Electronics · Embedded C++'
lead = 'A simple music player with an Arduino Uno, a buzzer, three buttons and five indicator LEDs.'
tags = [
    "Arduino",
    "Electronics",
]
+++

As an electronics mini-project, I built a simple **MP3 player with an Arduino Uno** and a buzzer. The project plays five well-known melodies: *The Godfather*, *Star Wars*, *Tetris*, *Cantina Band* and *Harry Potter*. Everything is wired on a **breadboard**, which connects three buttons and five LEDs for status indication.

## Controls

- **Button 1** – play / pause the current song,
- **Button 2** – skip to the next song,
- **Button 3** – go back to the previous song.

**Five blue LEDs** (pins 5–9) with **510 Ω** resistors (*green, brown, red, gold*) are connected to the Arduino Uno and show which song is currently selected.

## Program description

The code was written in the **Arduino IDE** in C++. The program uses arrays that store the individual melodies and their note durations. The `tone()` function generates tones of different frequencies on the buzzer (pin 11 in my case). Each melody plays in a loop, and the user can switch between songs or pause playback with the buttons.

The program uses non-blocking playback: each note has its own duration, and the Arduino keeps responding to button presses in the meantime. The LEDs light up according to the selected song, and the `nastavitLEDky()` function makes sure that only the correct one is on.

## Logic functions and conditions in the Arduino code

This program controls a simple Arduino-based MP3 player. Using three buttons, five LEDs and a buzzer, it can play different melodies. The code is written to run in a non-blocking way: it uses the `millis()` timer instead of `delay()`, so it can react to button presses even during playback.

### Main variables

```cpp
const int bzučák = 11;
const int tlacitkoDalsi = 3;
const int tlacitkoPredchozi = 4;
const int tlacitkoPrehrat = 2;
const int ledky[5] = {5, 6, 7, 8, 9};
```

The pins are configured so that the buttons use the internal pull-up resistor (`INPUT_PULLUP`), so a logical zero (LOW) means a press.

### Function `delkaNoty()` (note duration)

```cpp
if (hodnota > 0) return celaNota / hodnota;
else return celaNota / abs(hodnota) * 1.5;
```

- If the value is positive, it is a regular note.
- If it is negative, it is a dotted note (extended by half).

### Function `nastavitLEDky()` (set LEDs)

```cpp
for (int i = 0; i < 5; i++) {
  digitalWrite(ledky[i], i == aktualniPisnicka ? HIGH : LOW);
}
```

The ternary operator `? :` ensures that only the LED corresponding to the current song is lit.

### Function `prehratNotu()` (play note)

```cpp
if (aktualniNota >= delka) aktualniNota = 0;
if (ted - casZacatkuNoty >= trvani) {
  aktualniNota++;
  casZacatkuNoty = ted;
  if (melodie[aktualniNota] == PAUZA) noTone(bzučák);
  else tone(bzučák, melodie[aktualniNota]);
}
```

- The first `if` returns to the beginning when the melody ends.
- The second checks whether the note's time has elapsed; if so, it moves on to the next note.
- The nested `if` turns the tone off during a rest or plays the next frequency.

### Button handling

#### Play / Pause

```cpp
if (posledniPrehrat == HIGH && prehratNow == LOW)
  prehravaSe = !prehravaSe;
```

#### Next song

```cpp
if (posledniDalsi == HIGH && dalsiNow == LOW) {
  aktualniPisnicka = (aktualniPisnicka + 1) % 5;
  aktualniNota = 0;
  nastavitLEDky();
}
```

#### Previous song

```cpp
if (posledniPredchozi == HIGH && predchoziNow == LOW) {
  aktualniPisnicka = (aktualniPisnicka == 0) ? 4 : aktualniPisnicka - 1;
  aktualniNota = 0;
  nastavitLEDky();
}
```

#### Playing / Paused

```cpp
if (prehravaSe) prehratNotu();
else noTone(bzučák);
```

### Summary of the logic

<div class="table-wrap">
<table>
  <tr><th>Condition / function</th><th>Purpose</th><th>Logic</th></tr>
  <tr><td><code>if (hodnota > 0)</code></td><td>Note duration</td><td>Distinguishes regular and dotted notes</td></tr>
  <tr><td><code>if (aktualniNota >= delka)</code></td><td>Playback</td><td>Returns to the start of the melody</td></tr>
  <tr><td><code>if (ted - casZacatkuNoty >= trvani)</code></td><td>Note timing</td><td>Decides when to move to the next tone</td></tr>
  <tr><td><code>if (melodie[aktualniNota] == PAUZA)</code></td><td>Sound</td><td>Plays silence instead of a tone</td></tr>
  <tr><td><code>if (posledniPrehrat == HIGH && prehratNow == LOW)</code></td><td>PLAY button</td><td>Toggles playback / pause</td></tr>
  <tr><td><code>if (posledniDalsi == HIGH && dalsiNow == LOW)</code></td><td>NEXT button</td><td>Moves to the next song</td></tr>
  <tr><td><code>if (posledniPredchozi == HIGH && predchoziNow == LOW)</code></td><td>BACK button</td><td>Moves to the previous song</td></tr>
  <tr><td><code>if (prehravaSe)</code></td><td>Main state</td><td>Decides whether playback is running</td></tr>
</table>
</div>

<figure>
  <img src="/267993_ZPC_25/images/OBVOD.png" alt="Circuit preview in Tinkercad">
  <figcaption><b>Fig. 1</b> — Top view of the MP3 circuit (the capacitor represents the buzzer)</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Obvod1.jpg" alt="Circuit from above">
  <figcaption><b>Fig. 2</b> — The MP3 circuit from above</figcaption>
</figure>

<figure>
  <img src="/267993_ZPC_25/images/Obvod2.jpg" alt="Front view">
  <figcaption><b>Fig. 3</b> — The MP3 circuit from the front</figcaption>
</figure>

<figure>
  <video controls muted playsinline preload="metadata">
    <source src="/267993_ZPC_25/videos/VideoObvodu.mp4" type="video/mp4">
    Your browser does not support video playback.
  </video>
  <figcaption><b>Video 1</b> — The MP3 circuit in operation</figcaption>
</figure>

## Full source code

{{< codewindow file="assets/code/Miniprojekt.ino" >}}
