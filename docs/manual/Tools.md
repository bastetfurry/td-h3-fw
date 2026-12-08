# Tools

## Quick reference

| I want to… | Press |
|---|---|
| See the band around me (scope) | Hold **3**; **4**/**6** next signal, **1** listen, **5** slow sweep, **MENU** tunes to the cursor, **V/M** leaves |
| Find a nearby radio's frequency (freq find) | Hold **7**; **MENU** takes it, **V/M** leaves |
| See who was on lately | **MENU**, **3** **3** (LAST HEARD), **MENU** |
| Watch for weather alerts | **MENU**, **4** **6** (WX ALERT), **MENU**, **UP** / **DOWN** to your channel, **MENU** |
| Stop the weather alarm | Any key |
| Flashlight on / off | Tap **side key 2** |
| Lock / unlock the keys | Hold **\*** (**PTT**, **side key 1** and the flashlight still work locked, unless KEY LOCK is KEYS+PTT) |
| Connect to a computer | **MENU**, **4** **9** (PC LINK), **MENU** |
| Record the screen on a computer, as a GIF | REMOTE on, then `tdh3 remote record my.rec` and `tdh3 remote replay my.rec -o my.gif` ([below](#recording-the-screen)) |

## Scope (hold 3)

A live picture of the band around your frequency: each bar is one channel, and the stronger the
signal on it, the taller the bar and the hotter its colour. Under the bars, a waterfall keeps the
last few sweeps, so you can see what was on a moment ago.

![The scope](img/scope.png)

1. **The cursor's frequency and its signal** in dBm, the same reading as the signal meter on the
   main screen. The closer to zero, the stronger: -110 to -120 is empty air, -60 a strong station
   nearby. After you move the cursor, the reading comes when the sweep next passes it.
2. **Bars**: the signal on each channel now. The bottom of each bar is navy and blue; a stronger
   signal climbs through cyan and yellow to orange and red. The amber tick above a bar is the
   strongest it has been (peak hold). The highlighted column with the plain bar is the cursor.
3. **Waterfall**: each sweep of the band leaves a row of dots in the same colours, starting just
   under the bars. The newest row is just above the blank line. The blank line moves down one row
   each sweep and starts again at the top, so the rows under it are the oldest and the last 35
   sweeps stay on the screen. A station that came and went stays as a streak.
4. **Keys**: UP/DOWN move the cursor one channel; 4 and 6 jump it to the next signal to the left or
   right (the next bar whose amber peak tick reached the cyan). 1 listens: the sweep stops
   and you hear the cursor's channel, and moving the cursor takes the listening with it; 1 again
   sweeps on (the line says `hear` or `scan`, what 1 does next). 2/8 move the window a quarter down
   or up, 0 clears the peaks, 5 switches between the fast and the slow sweep (the line says which
   one 5 switches to), MENU tunes the selected slot to the cursor (in frequency mode), V/M leaves.
   0, 2, 8 and 5 start the waterfall again, and stop listening.

When you leave, the scope puts the signals it saw (the bars whose peak tick reached the cyan, the
8 strongest at most) in [LAST HEARD](#last-heard), the strongest on top, so you can go
back to any of them. 0 clears the peaks, so what it saw before 0 isn't added.

The scale sets itself to the band. Its foot sits just under the quietest channels' own noise (the
hiss of empty channels). The first colour is wide enough to hold that hiss even where it rises a
little across the window, as it does on a real receiver, so the empty channels are a calm dark field
and a station stands out the same whether the band is quiet or noisy. A full-height bar is a signal
about 33 dB or more over the noise. The scale follows the noise slowly, 1 dB a sweep, so a burst of
noise lifts the bars and not the whole picture.

A sweep takes about half a second. It doesn't go left to right: it looks at every eighth channel
across the whole window, then the ones between, so every part of the picture changes several times
a second. The radio has to settle on each channel before it can read it, and that wait is most of
the half second.

**Slow sweep (5)**: the scope listens to each channel for about 40 thousandths of a second instead
of one quick look, and keeps the strongest reading. A short transmission (a burst of data, or a
digital voice signal, which is on and off many times a second) can't slip between looks. A sweep
then takes about three seconds, and the waterfall holds well over a minute. Every channel reads a
little stronger this way, so pressing 5 sets the scale afresh: the bars come back after one sweep.

The 64 bars are one tuning step apart (STEP kHz in the [Menu](Menu)), so the scope's width follows
the step: 64 x 25 kHz = 1.6 MHz. Holding **3** stops a scan. The speaker is quiet while the scope
is open.

## Freq find (hold 7)

Finds the frequency of a radio transmitting right next to yours: handy for programming a friend's
radio or finding a nearby transmitter.

![Freq find](img/freqfind.png)

1. **Found frequency**, rounded to the nearest 2.5 kHz. Key the other radio close by; it alternates between
   VHF and UHF every second until it hears something.
2. **MENU** takes the frequency into your slot, in frequency mode (only once it has found one);
   **V/M** leaves without it. Holding **7** stops a scan.

## Weather alert

MENU → WX ALERT → pick your NOAA channel. Every 5 seconds the radio checks it for the 1050 Hz
alert tone that comes before severe-weather warnings. It keeps checking with the squelch at 0 or
monitor on (as long as no station is coming in on your own channel), and while you listen to the
[FM radio](FM-Radio): there, hearing the tone closes the FM radio. If it hears it:

![Weather alert](img/alert.png)

1. **WEATHER ALERT** and the channel, with a two-tone siren every second and a half, and both
   status lights blinking amber. Any key stops it and goes back to where you were.

In weather mode (hold **#**) the radio is already on the channel, so it listens for the tone all the
time instead of every 5 seconds, and the alarm sounds there too: once for each alert, so a key
silences it for good even while the tone goes on. AUTO OFF's sleep stops the checks.

## Last heard

MENU → LAST HEARD (item 33), MENU: the last 8 stations the radio heard, newest first
(`nothing heard yet` until it has heard one). Each row shows
the memory channel (`M12`) when it was one, the frequency, and how long ago (`<1m`, `14m`, `2h`).
UP/DOWN lights a row, MENU tunes the selected slot there, V/M goes back. The list is kept until you
switch the radio off. The signals the [scope](#scope-hold-3) saw are added too, when you leave it.

![LAST HEARD after a scan found two stations](img/lastheard.png)

Stopping a scan with **\*** between stations, after it found two or more, opens this list by itself (stopped while it's on a station, it stays there). The
stations that scan stopped on are the top rows, the newest lit; there **V/M** goes back to where the
scan started ([Scanning](Channels-and-Scanning#scanning)).

## Flashlight

All on **side key 2**, the way Olight's one-button flashlights work. It works even with the keypad
locked or the menu open:

- **Tap**: on or off. It comes back on at the brightness you last used.
- **Hold while it's off**: moonlight, a very dim glow that keeps your night vision.
- **Hold while it's on**: moonlight → low → medium → high → moonlight, one step a second. Let go at the one you want.
- **Double tap**: high, straight away.
- **Triple tap**: strobe.
- **Hold 5 seconds while it's off**: SOS in Morse.
- A tap stops strobe or SOS.

A tap waits about a third of a second to be sure it isn't the start of a double tap. The status
bar shows the level (`MOON`, `LOW`, `MED`, `HIGH`) or `STROBE` or `SOS` while it's on.

![The flashlight on moonlight: MOON in the status bar](img/flashlight.png)

## Keypad lock

Hold **\*** to lock or unlock (two rising notes when it unlocks). Locked keys play the "not
possible" sound and do nothing else; **PTT**, **side key 1** and the flashlight on side key 2 still
work. Locking stops a scan.

To carry the radio in a pocket or bag without it transmitting by accident, set **MENU** → KEY LOCK
(item 44) to **KEYS+PTT**. Then the lock stops **PTT** and **side key 1** too: they show
**LOCKED: NO TX** and play the "not possible" sound. The flashlight still works. Hold **\*** to unlock
as usual.

![Locked keypad](img/locked.png)

1. **A padlock** in the status bar at the top. Red when KEY LOCK is KEYS+PTT: PTT is locked too.

## PC LINK

![PC LINK waiting for a computer](img/pclink.png)

1. MENU → PC LINK → MENU hands the radio to a computer (CHIRP or `tdh3`). The receiver is off
   while it waits; **V/M** leaves. The backlight goes out after the LIGHT time, as on the home
   screen; any key lights it again. If the computer sends nothing for 10 minutes, the radio leaves
   PC LINK by itself and goes back to listening, so one left there by mistake doesn't miss calls.
   See [Channels and scanning](Channels-and-Scanning).

## Recording the screen

With the radio plugged into a computer, `tdh3` (the flasher you downloaded) can record what the
screen shows while you use the radio, and turn it into an animated picture to share or to show
someone how to do something.

1. Switch on REMOTE: **MENU**, **5** **0**, **MENU**, **UP** so it says **ON**, **MENU**, then
   **V/M** to leave the menu.

   ![REMOTE switched on](img/remote.png)

2. On the computer, type `tdh3 remote record my.rec`. It starts recording at once.
3. Use the radio as usual: press keys, change channels, let it receive. Every change on the screen
   is saved with the moment it happened.
4. Press **Ctrl-C** on the computer to stop. It says how many seconds it saved.
5. `tdh3 remote replay my.rec` plays it back as text, at the speed it happened (add `--fast` to
   see it all at once). `tdh3 remote replay my.rec --fast -o my.gif` also makes an animated GIF
   that plays at the same speed as the real screen.

Recording never presses a key and never transmits. While it records, the computer asks the radio
for its status once a second, so the recording also has the frequency, signal and battery.
