### Welcome to the printi wiki!
_There is no clear goal to this wiki, except to explain some of the challenges that I encountered while working on this project. I hope you find this wiki interesting, and don't hesitate to contact me!_
-[Fons](https://github.com/fons-)


### Background
In August 2018, I bought a second-hand thermal receipt printer (Star TSP100), normally used to print receipts in a store. Inspired by the new self-checkout machines at my supermarket (Albert Heijn), I wanted to explore modern, fun applications of the somewhat boring machine. I wanted to explore the desire for analog and material media, not in spite of, but because of new technology. Pretty soon I got the idea to print pictures sent from a very minimal, intuitive web site.



To my surprise, the printer had plug-and-play support on Windows and Linux (CUPS), which allowed me to send image files and pdf documents directly to the printer. The CUPS system used a standard 4x4 Bayer ordered dither matrix [(more info)](http://caca.zoy.org/study/part2.html) for images, which produces decent results at 200dpi:

picture



