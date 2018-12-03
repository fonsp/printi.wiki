# Welcome to the printi wiki!
__There is no clear goal to this wiki, but I will use it to explain some of the challenges that I encountered while working on this project. I hope you find this wiki interesting, and don't hesitate to contact me!__
-[Fons](https://github.com/fons-)

<img src="https://i.imgur.com/yl7qeo9.jpg" alt="first printout" width="600">

## Some highlights:
- 🖨 **Hardware**: HOIN HOP H58 (€20) as printer, Onion Omega2+ (€15) as IoT computer.
- ⛱ **async RESTful API**: the server now hosts an HTTP web server, along with a (yet to be documented) public API, allowing file uploads and queue requests.
- 🌈 **Open Source** (MIT): anyone with similar hardware can run my client, and the public server can be used to provide UI (at any [printi.me/_subdomain_](https://printi.me/subdomain)) and to process image files.
- 🦓 **Custom image processing**: Because of the Omega's limit storage, I wrote my own image processor (which uses the pretty Burkes dither algorithm) and I reverse engineered the printer driver, which now runs on the server.
- ⏱ **Speed**: When an image is sent through the custom image processor, queued and received by a remote printer client, the image will still be printed within 1 second, which is up to **3x quicker**  than an image processed and printed by CUPS on the server, _despite the more expensive dithering algorithm and the extra layer of networking!_
- 👶 **User friendly**: the _printi mini_ hosts a configuration web site on its own Wi-Fi hotspot, which any modern device can connect with to enter the Wi-Fi password. _Instructions are printed on paper when no network is detected!_

## Background
In August 2018, I got my hands on a second-hand thermal receipt printer (Star TSP100), normally used to print receipts in a store. Inspired by the new self-checkout machines at my supermarket (Albert Heijn), I wanted to explore modern, fun applications of the somewhat boring machine. I wanted to explore the appeal of analog and physical media, not in spite of, but because of new technology. Pretty soon I got the idea to print pictures sent from a very minimal, intuitive web site.

_See: [First Steps](https://github.com/fons-/printi/wiki/First-Steps)_

After a basic web server was set up, I could now send a link to anyone, allowing them to instantly print pictures from my printer. I got some great responses, and a friend asked me to make them a second one. 

The main challenges with making a second one (and possibly more) were:
- 🙅 separating the server (responsible for the web page and handling file uploads) and the printer client (an IoT computer connected to a thermal printer, at a different IP address).
- 💸 using cheaper hardware to bring to costs down from >€160 (€20 RasPi, €140 TSP100) to around €50.
- ⚙ designing a way for a non-technical user to connect their device to their existing Wi-Fi network.

I managed to solve these problems, and the first prototype (the _printi mini_) is now ready. 

