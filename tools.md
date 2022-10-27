Emulators
---
* [BizHawk](https://tasvideos.org/BizHawk): multi system emulator used by TAS people and speedrunning/challenge communities to create some interesting stuff. mostly inspired by [Alistair Aitcheson](https://twitter.com/agAitcheson)'s use of the randomizer between multiple games.
* [MAME](https://www.mamedev.org/): used by Bennett Foddy and Ap Thompson for [multibowl](www.foddy.net/2016/08/multibowl/)
* [jsnes](https://github.com/bfirsh/jsnes): for somewhat easy integration with the web browser stuff, [mut's plunderludics](nes.mut.media/) uses this mainly.
* other browser emulators: [jsgbc](https://github.com/ardean/jsGBC)

* [VCV Rack](https://vcvrack.com/): modular synthesizer software, integrates with OSC sending and receiving messages BizHawk
* [OBS](https://obsproject.com/)
* [TouchDesigner](https://derivative.ca/): node based real time video compositing (is this the right word?), allows us to do cool effects with video and test them in real time
* [puredata](https://puredata.info/) / MAXMSP: node based audio programming language, we thought it would be useful for video as well, but that wasn't true. turns out to be too hard to be worth actually using, vcv and touch designer are more approachable/playable.

Glue/protocols or how we connect multiple games together
---
* [OSC](https://en.wikipedia.org/wiki/Open_Sound_Control?oldformat=true): nifty protocol that allows us to send messages between processes and computers to communicate game state easily
* http: also another great protocol, we host a server that maintains our controllers state from where BizHawk can read, since BizHawk is only has a socket client and thus can't really be pushed messages to.
* [VoiceMeeter Banana](https://vb-audio.com/Voicemeeter/banana.htm): allows us to route audio internally to send audio to different applications
