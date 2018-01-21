
### User resesarch

> New science shows very persuasively that standing up about every 20 minutes, even for only a minute or two, reduces your risks of developing diabetes and heart disease.

### Design Research

#### Gnome Pomodoro

https://alternativeto.net/software/gnome-pomodoro/

Features:
* Dark fullscreen during breaks

### Ways to interact with the user

* Systray
  * Blinking systray icon
  * Changing color of icon or part of icon
  * progressbar in the systray
* Custom notification
* System notification
* Audio (we don't want to rely on this exclusively)

### User actions

* Rest
* Wait (one minute)
* Skip / Reset timer
* Checking in with the body - the problem with always using this is that we may not be able to trust our bodies, there is still a health benefit of standing up at least every 30 minutes. On the other hand the user might just stand up briefly instead of taking a "full break"

### Our Design

Difference from pomodoro: We are not as static with the time of the rest or the time of the work at the computer, but esp. the rest

rtt: rest timer timeout

#### Design 1

##### 70s before rtt
Rest now

##### 15s before rtt
Dountdown, or breathing???

##### rtt
Rest dialog shown (with rest actions)

#### Design 1

##### 70s before rtt
{Rest now}, {Wait}, {Skip}. Duration: 10 s

##### rtt

alt 1: {Rest now}, {Wait}, {Skip}. Duration: Indef.

alt 2: systray icon blinking
