# Make your own: solderless printi mini _(relatively easy)_

_Using these instructions you will be able to build your own **printi mini**, without soldering and without disassembling the receipt printer!_

Advantages:
- No tricky soldering required
- Fast assembly (5 mins + 30 mins for installing software)
- It will be easier to install a custom printi client

Disadvantages:
- An extra part (the Onion Omega Dock) and a USB charger is required for every printi
- The computer won't be hidden away inside the printi mini and requires a second wall socket

Skills needed:
- The linux command line (i.e. how to close `vim`)
- Patience

_Make sure that you have read and understood all instructions before starting this project. Do not hesitate to [contact me](https://github.com/fonsp/printi/issues) if you have any questions!_

-------------

## Step 1: components
_Prices are estimated (2019), and do not include shipping._

For one printi mini:
- [HOIN HOP 58 thermal receipt printer](http://hoinprinter.com/en/products/show/58mm-Thermal-Printer-6) (with included USB cable and power cable) - 💰 €30 _(search for this printer on aliexpress, ebay, amazon, etc)_
- [Onion Omega 2+](https://onion.io/omega2/) - 💰 €15
- [Onion Omega Expansion Dock](https://docs.onion.io/omega2-docs/expansion-dock.html) or [Mini Dock](https://docs.onion.io/omega2-docs/mini-dock.html) - 💰 €15
- [USB charger](https://commons.wikimedia.org/wiki/File:Universallageger%C3%A4t_USB_IMG_0524.JPG) (min. 1000mA) - 💰 €5

Tools needed:
- A stable WiFi network with regular/no security. WiFi networks with a username/password-based login (like _eduroam_) or a login screen (like some cafes) will probably not work.
- A computer with a USB port

## Step 2: software

Using the dock, [connect to the Onion Omega 2+ using the Serial port](https://docs.onion.io/omega2-docs/connecting-to-the-omega-terminal.html#connecting-to-the-omega-terminal-serial) and [set up](https://docs.onion.io/omega2-docs/first-time-setup-command-line.html) the Omega. (The docks have a USB-serial chip built-in, allowing you to keep the terminal open while changing network settings. You could also use an SSH connection or the web interface to access the Omega. My setup guide is not designed for this, but you can make it work if you are motivated.) Make sure that the Omega is connected to the internet.

Now follow the [software instructions](https://github.com/fons-/printi/wiki/Installing-the-client) to install the printi mini client on your Omega. Once you are finished, unpower the dock.

## Step 3: putting it all together

Make the following connections:
1. Onion Omega 2+ 🔗 Onion Omega Dock
1. Receipt printer 🔗 Onion Omega Dock (USB A cable)
1. Receipt printer 🔗 wall socket (power cable)
1. _Load the receipt printer with thermal paper_
1. _Turn the receipt printer on_
1. Onion Omega Dock 🔗 USB 2A charger (micro USB cable)
1. USB 2A charger 🔗 wall socket
1. _Turn the Onion Omega Dock on_

That's it! In a couple of minutes, the printi logo should be printed, and your printi mini is ready to go!

![thee pictures showing a receipt with a crossword on it coming out of a printer, being held up to the camera and being filled in](https://github.com/lukavdplas/printi-my-crosswords/raw/master/docs/demonstration.jpg)
_Picture from [printi-my-crosswords](https://github.com/lukavdplas/printi-my-crosswords)_