### Welcome to the printi wiki!
_There is no clear goal to this wiki, except to explain some of the challenges that I encountered while working on this project. I hope you find this wiki interesting, and don't hesitate to contact me!_
-[Fons](https://github.com/fons-)


## Background
In August 2018, I bought a second-hand thermal receipt printer (Star TSP100), normally used to print receipts in a store. Inspired by the new self-checkout machines at my supermarket (Albert Heijn), I wanted to explore modern, fun applications of the somewhat boring machine. I wanted to explore the desire for analog and material media, not in spite of, but because of new technology. Pretty soon I got the idea to print pictures sent from a very minimal, intuitive web site.

_See: [First Steps](https://github.com/fons-/printi/wiki/First-Steps)_

After a basic web server was set up, I could now send a link to anyone, allowing them to instantly print pictures from my printer. I got some great responses, and some friends asked me to make them a second one. 

The challenge with making a second one (and possibly more), was separating the server (responsible for the web page and handling file uploads) and the printer client (an IoT computer connected to a thermal printer, at a different IP address). 