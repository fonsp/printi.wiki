The _Onion Omega 2+_ has a tiny amount of storage: **32MB**! How can we fit our client firmware on there?

<img src="https://i.imgur.com/CKEovYX.jpg" alt="onion omega 2+" height="300">

_tiny computer has tiny brain_

From the start, I had decided that I want to use a high-level programming language where HTTP requests are easy - _Python 3 with the [requests](https://requests.readthedocs.io/en/master/) package_ (C# is not directly supported on the Omega). I also wanted to be able to remotely update the firmware. Since Python runs directly on source files (without compilation), this is [done using _git_](https://github.com/fonsp/printi/blob/master/client/updateandrun.sh)!

Installing Linux, Python 3 (with pip), requests and git left the disk 80% occupied. And we haven't installed the printer driver yet! 🙊 The default printer driver for Linux, CUPS, is 10MB in size, and too slow - this seemed like a good excuse to **write my own printer driver**. _(This might not have been the most sensible solution, but it was fun!)_

## Step 1: How does printing work with CUPS?

When calling the print command in Linux (`lp`), CUPS figures out which chain of programs (called _filters_) to run, depending on the source file and the destination device. For example, when you run `lp cat.png`, and a Hoin HOP H58 printer is installed as default, CUPS will say _(after some digital bureaucracy)_:
```
[Job 3865] 2 filters for job:
[Job 3865] imagetoraster (image/png to application/vnd.cups-raster, cost 100)
[Job 3865] rastertozj (application/vnd.cups-raster to printer/MYRECEIPTPRINTER, cost 0)
```
i.e. it will convert the `PNG` file to an intermediate `raster` file (specific to CUPS), and then to a format specific to our printer, `zj`, which is streamed over USB to the device.

Both of these _filters_ are C programs, and their source code is public: [`imagetoraster.c`](https://github.com/OpenPrinting/cups-filters/blob/master/filter/imagetoraster.c), [`rastertozj.c`](https://github.com/klirichek/zj-58/blob/master/rastertozj.c).

Unfortunately, they both use the CUPS headers, so we can't just use the two filters without installing CUPS. After [some experiments](https://github.com/fonsp/printi/blob/master/rasterprinter/rasterprinter.c) with stripping down the C program, I decided to change the approach completely: we recreate the `PNG` -> `zj` conversion in C#, and run it **on the printi server**. The resulting binary `zj` file (i.e. the set of printer commands) just needs to be [fetched by the Omega](https://github.com/fonsp/printi/wiki/Networking-with-many-printers), and sent to the printer over USB.

## Step 2: Recreating the driver
We want to create a single program that does the same as the combination of `imagetoraster.c` and `rastertozj.c`. It's not just a matter of translating C to Python: both are hard to read, complicated programs with lots of references to external code. 😔 Instead, we focus on the _output_ of these filters, and write our own program that produces the same output. This is called _reverse engineering_.

I first wrote this in Python (for quick experimenting), and later in C# (to run on the server).

### `imagetoraster`
This filter is essentially a Bayes ditherer, so we can recreate the functionality using the [`hitherdither` package by _Henrik Blidh_](https://github.com/hbldh/hitherdither). Easy!

_See [`imageToRaster`](https://github.com/fonsp/printi/blob/master/dither/main.py#L52)_

### `rastertozj`
The output of this filter is a list of commands (i.e. bytes) that are sent to the printer. By looking at the script, and by looking at the hexdump of its output, we find that a `zj` always begins and ends with `0x1b 0x40`. This is how the receipt printer knows that the rest should be treated as an image, instead of printing the data as text.

<img src="https://i.imgur.com/7uz7CKT.png" alt="hexdump of output" >

We see that the image data is being split into _slices_ of 24 lines of pixels, which are sent one by one. Each _slice_ starts with the _slice start_ command (`0x1d 0x76 0x30 0x00`), followed by the number of bytes in that slice, and the number of lines in the slice (both as 16-bit unsigned ints). Then follows the slice data, where each pixel is one bit (0 = white, 1 = black). 

Once this secret code is figured out, it is easy to write your own driver!

_See [`printRaster`](https://github.com/fonsp/printi/blob/master/dither/main.py#L7)_

I still have the very first printi mini printis! Here you _see_ some of the bugs in the first Python experiments:

<img src="https://i.imgur.com/Kf9rgQj.jpg" alt="glitchy printi" height="500">
<img src="https://i.imgur.com/5MyqJ3j.jpg" alt="glitchy printi" height="500">

In these receipts, you can see:
- writing plain ASCII to the printer (these become letters!)
- the printi logo printed using CUPS
- printing over the same roll again to save paper 📜
- forgetting the _file start_ command (image data is printed as text)
- accidentally flipping every bit (black and white are swapped, making my hair white)
- accidentally reversing every byte (all 8-pixel columns are reversed, making my hair spiky)

## Step 3: Rewriting in C#

Once the Python script is done, it is easy to write a C# version. I decided to also write the dithering code myself, which turned out to be very fun! Besides the standard Bayes ditherer, I also wrote a Burkes ditherer, which made the pictures very pretty! 🖼

_See [`Rasterizer`](https://github.com/fonsp/printi/tree/master/Rasterizer)_

More image processing is [underway](https://github.com/fonsp/printi/pull/16)!

<img src="https://i.imgur.com/ATw3hzx.jpg" alt="printi & printi mini" height="700">

_printi mini (58mm, with Burkes dithering) and printi (80mm, with Bayes dithering)_