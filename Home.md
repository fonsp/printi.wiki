### Welcome to the printi wiki!
_There is no clear goal to this wiki, except to explain some of the challenges that I encountered while working on this project. I hope you find this wiki interesting, and don't hesitate to contact me!_
-[Fons](https://github.com/fons-)


## Background
In August 2018, I bought a second-hand thermal receipt printer (Star TSP100), normally used to print receipts in a store. Inspired by the new self-checkout machines at my supermarket (Albert Heijn), I wanted to explore modern, fun applications of the somewhat boring machine. I wanted to explore the desire for analog and material media, not in spite of, but because of new technology. Pretty soon I got the idea to print pictures sent from a very minimal, intuitive web site.

### Star TSP100
To my surprise, the printer had plug-and-play support on Windows and Linux (CUPS), which allowed me to send image files and pdf documents directly to the printer. The CUPS system used a standard 4x4 Bayer ordered dither matrix [(more info)](http://caca.zoy.org/study/part2.html) for images, which produces good at 203dpi:

<img src="https://i.imgur.com/p4qCAk0.jpg" alt="first printout" height="300">
<img src="https://i.imgur.com/Qj9lBes.jpg" alt="zoomed view" height="300">

### Web server
I used the Nancy project to write a basic web server with C# (Mono framework), running on a Raspberry Pi, connected to the printer. ([Module.cs](https://github.com/fons-/printi/blob/bb235a0150695ec2d0aac618ba818755dccd7cc5/PoloreceiptServer/Module.cs), [index.html](https://github.com/fons-/printi/blob/bb235a0150695ec2d0aac618ba818755dccd7cc5/PoloreceiptServer/index.html))
It had a single html file containing a file upload form. When an image was picked, it would show the image on a white background (symbolising the thermal paper), turn B/W when uploaded, start shaking when processing, and scroll out of the screen when printed (at the same speed as the paper feed). 
The server saved every uploaded file to a print directory, and called the `lp` command to send the file to CUPS for printing.

<img src="https://i.imgur.com/fEe6o7N.gif" alt="demonstration screen capture" height="300">

![demonstration video](https://i.imgur.com/QBQQcdW.gif)

It worked!

With the help of my brother, I picked the name _printi_, and connected my RasPi to https://printi.me/. Now anyone could print their pictures on my printer, without authentication. Cool!

