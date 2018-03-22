@mbed67 "Fullscreen of breathing area when breathing" - is this something we want? As an option? Default? Please have your own opinions but my thinking is that we want the user to have a connection to the work she is doing so that mindfulness can more easily be maintained when exiting the breathing dialog. We can compare this to meditating with half-open eyes, it's a bit more difficult to do but it will make it easier to maintain mindfulness after we get off the cushion

@mbed67 I'm thinking of adding another breathing phrase "happy just being" or "happy just sitting" or something like this. Often we are in a "doing mode" when at the computer so this may be useful, what do you think?

(Edit: Also do we want to add a phrase about slowing down?)

@mbed67 @yigitsever "Add inline help text for new users" - do we need this now that we have the intro dialog and the tooltips for the buttons?

@mbed67 and all: "Taking a breathing break as an alternative to going away from the computer (this may be a change in the documentation and presentation rather than in the application itself)" - I'm considering removing this, it's important to at least stand up every 30 minutes or so, so therefore i don't know if this is a good idea. Also the user can use the interface as it is designed now in this way, by just clicking on "close and breathe" straight away

"Choosing a different directory for user files (to make it easier to backup)" - i've removed this, i think it's not too important with backup since any customization the user does can relatively easily be remembered and restored manually
"Bold for important actions" - i've removed this as the important things will happen when a timer is fired

"Mindfulness of body, feelings, mental formations, consciousness" - this was more of a note i added, so i have removed this now. Awareness of breathing and body is probably most important when sitting at the computer, but we have added some breathing phrases related to the other things as well

"Empathy with user before breathing" - @mbed67 i remember you saying something about wanting to connect with the feelings of the user? Any thouhgts on this?

"Gatha for rest activity (ex making tea gatha) - This could be shown when the user hovers over the rest action (in the rest dialog)" - @mbed67 and all: Do you like this idea?

"Sequences of breathing phrases as an alternative rest action or guided meditation" - i will remove this since we are more dealing with mindfulness than with concentration

"Darken the background when starting breathing (pressing "in") until closing the dialog" - thoughts, opinions on this?

"Collection of phrases (that can for example be randomized) - Optionally: Sequential phrases" - thoughts on this?

"given the following scenario: the user takes a break. When the user wants to return to work, he/she could (optionally) type in an intention to continue" - @mbed67 i remember this was your idea, do you want to try this in a PR?

"Show length of breaks together with the breathing history" - thoughts on this? The main thing i see is that it's important that the user doesn't feel stressed to return to the computer. On the other hand i find that i myself take shorter breaks now with MatC than i did with pomodoro apps. In other words: The breaks now are shorter but i don't stress about going back to the computer at a specific time. Maybe there is another way (other than counting the minutes) to encourage the user to take longer breaks?

"Different phrases for the breathing notification and for the dialog" - @mbed67 I remember you and i discussed this, what are your thoughts on this idea now? for myself i am not sure what is best here, usually when i see the breathing reminder i go back to my breathing, but i don't think i'm conscious of what the text says, though it may be there sub-consciously, not sure

"Ensuring that the application works on systems without a systray" - removed because this is a very low prio now. Maybe if a user asks for this we can add it

"conscious.observer suggests that we could have an option of having a breathing with a set number of seconds for the in and out breaths" - thoughts on this? i would prefer to wait for more feedback on this, if there is another user that requests the same thing maybe we can look into it more? or what do you think?

"choosing a wait time - for the rest reminder - using a drop down box" - right now wait time is 2 minutes, which makes it possible to see the "prepare yourself for rest" popup (which is shown one minute before the rest reminder)
"Inspiring quotes etc together with the rest reminders - quotes or images" - @mbed67 and all: This is a big one, do we want to do this? It's inspired by StillnessBuddy, but the user would have to type in the quotes by herself for copyright reasons

Breathing history: The separation between the combined two breaths can be seen, but not the rest breaks that the user takes, maybe this is something that we could show as well? How would we do that? 

***

Also here are all issues tagged with "question" and "design": https://github.com/mindfulness-at-the-computer/mindfulness-at-the-computer/issues?utf8=%E2%9C%93&q=is%3Aopen+label%3Aquestion+label%3Adesign