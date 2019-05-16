# Installation

Once built, the RpiRoadbook needs a SD with the buildroot-custom linux and the main python program to read roadbooks.

## Downloading

As of May 15 2019, the last version is stamped v2.1 You can find it [here](https://drive.google.com/open?id=1C6rgcENG_fyvvge0lEemdV8kE-bFuddF). Download the file. You don't need tu uncompress it.

## Flashing

Download and install Etcher from balena.io : [https://www.balena.io/etcher/](https://www.balena.io/etcher/). It is a free open source program for flashing disk images to memory cards. It is available for Windows, Mac and Linux.

Once installed, launch Etcher. You should get the next window :

![etcher](images/etcher.jpg)

Click on "Select image" and get the previously downloaded zipped disc image.

Select where your SD Card is with "select drive".

Then on "Flash" to burn your copy.

After a few minutes, your SD card is ready. Remove it from your computer and insert it in the Raspberry Pi Zero inside the RpiRoadbook.

## Turning it on

When turned it on, you should see a splashscreen like this one for a few seconds:
![splashscreen](images/splashscreen_l.png)

Then a menu with a list of roadbooks to choose.