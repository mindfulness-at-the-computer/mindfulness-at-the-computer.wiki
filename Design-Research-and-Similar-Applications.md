# Design Research

## Using a few seconds for a good purpose

http://www.rickhanson.net/take-in-the-good/

## User feedback tools

http://www.allourideas.org

## Finding Media

This page contains suggestions of where to find icons, fonts, images, etc. Please remember to check the license to see if attribution is required

https://search.creativecommons.org/

### Icons

https://www.iconfinder.com/

### Images

pixabay

https://publicdomainvectors.org/en/tag/svg

### Audio

https://freesound.org

Format for naming files:
* number of seconds
* type of sound (chime, bell, ambient, etc)
* frequency

You can use audacity to change the audio level for a file:
https://www.iskysoft.com/video-editing/how-to-increase-volume-in-audacity.html

Audacity can also be used to clip audio files

#### Search terms

temple bell

temple gong



# Popup Structure

In all cases: We want to show a preview to the user. Probably both in the intro and in the main settings window

## Components

### Rest notifications

With this comes a rest reminder (one minute before), as well as the rest screen itself (full screen)

All rest-related windows are in dark gray or black

### Breathing notifications

### Breathing dialogs



## Base time

Options:
* Rest
* Breathing notification
* Custom queue

***

Remaining issues:
* How much freedom do we want to give to the user?
* What happens if a user manually opens the breathing dialog? Is the next breathing dialog skipped?
* 



# Similar Applications

* [BreathAware](https://www.breatheaware.com/) - A sports application that offers short video lessons on dealing with stress, developing healthy habits in regard to food, and how you work in your workplace
* [Stillness Buddy](https://www.indiegogo.com/projects/stillness-buddy#/)- Application focused on helping people to alleviate stress and be more in the present moment.
* [Tiny Care Bot](https://twitter.com/tinycarebot)- A twitter bot that offers hourly advice relating to mindfulness, from reminding you to take a stretch, to playing soothing music.
* [Bell of Mindfulness](https://chrome.google.com/webstore/detail/bell-of-mindfulness/lggmmceliiaoddfnbaccgpfnpoifilic?hl=en) - Web plugin that plays a sound to remind you to take a break.
* [EyeLeo](http://eyeleo.com/) - Application that helps people take breaks from the computer to rest their eyes, offers eye exercises also
* [Awareness](http://iamfutureproof.com/tools/awareness/) - Application that plays a sound every 10 minutes, reminds you to take breaks. Keeps track of how long you have not had a break.
* [stretchly](https://hovancik.net/stretchly/) - Application that reminds you to take breaks, every 30 minutes it generates a new idea for the user to ponder on, to get them to take a break from working.
* [Workrave](http://www.workrave.org/) - Application that offers 3 types of breaks to take regularly 
* [RSIBreak](https://github.com/KDE/rsibreak) - Application to help prevent repetitive strain injury by taking breaks
  * [Various RSI alternatives](https://alternativeto.net/software/rsibreak/) - Several apps that remind users to take breaks , similar to RSIBreak


Lists of applications:
* https://plumvillage.org/mindfulness-practice/mindfulness-software/
* https://buddhism.stackexchange.com/questions/8257/what-buddhist-software-is-there


Other interesting applications:
* https://insighttimer.com


# Rest Design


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

