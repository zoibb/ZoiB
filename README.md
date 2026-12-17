
# ZoiB - Zoia plus a bit

ZoiB is an unofficial firmware extention for the Zoia, allowing full control
over the box: custom modules, control through MIDI, anything goes. DSP usage
and memory is the only limit.


## Introduction

The Empress Zoia is great, it's the one pedal that does it all. It can be a bit
daunting to start with but once you get the hang of the flow, there is almost
nothing this powerhouse can not do.


## I love my Zoia, but...

The problem is that some things can be done, but are pretty hard to actuall do
though; I love my Zoia a lot, but there are some quirks that make using it
cumbersome or painful.

A lot of the stock modules feel very "analogue"; this is sometimes a good
thing, but this also means that things are not as precise or well-define as some
would like them to be. One of the biggest issues people run into is time management:
synchronizing multiple parts of a patch to the same clock is a huge pita, try
getting your tremolo, sequencer and LFOs all keeping to the same beat. The
semantics of some blocks are not well defined, the exact order of triggers and
events sometimes change behavior in unexpected ways. Things drift. Ever tried
syncing multiple loopers? There are workarounds for some of these, but some
others are virtually impossible.

One other thing is that not all of the stock modules fit everybody's taste:
some would really love to have a higher quality pitch shifter that is not so
granular as the stock one, for example.


## Bring in ZoiB

ZoiB is a little ecosystem to extend the Zoia firmware with new code. The
standard zoia firmware comes with a fixed set, ZoiB allows you to add
additional new modules from the SD card. This is how it works:

- The Zoia normally starts in the "Blackhorn" bootloader: it copies the
  firmware from flash into RAM, and start it from there. Flash size is limited,
  and Empress already pushes it to the max: it's stuffed, hardly any room for
  new code. There is *plenty* of RAM in the box though, so if only there was a
  way to get extra code into RAM, the Zoia could do a lot more tricks.

- ZoiB brings in a slightly altered firmware image, based on the upstream
  `eezo0541.bin`. This image has a tiny little thing built in that does nothing
  on a normal Zoia - unless you put some special files on the SD card: it looks
  for the ZoiB first stage bootloader on SD (`\zoib\boot.zbx`), and if its
  there, copies it into RAM and jumps to it. That's all it does. From there it
  basically has full control over the pedal, as it is now running this new
  code, inside the same box's chip.

- Once the first stage bootloader is in and has control, it goes out and looks
  on the SD card for "ZoiB packages" in the `\zoib` directory. A package is a
  file that pulls in some code into the running system and then can "hook" it
  into the running firmware in various places: it can register new modules,
  hook into the MIDI receive path, register itself to the main event loop. It
  can basically go sit anywhere and do anything the firmware can do itself;
  inserting a `jmp` is all it takes to make a hook. The hard thing is to figure
  out where these hooks need to go and how to interface with the rest of the
  system. This kind of work is not new but used to take lots and lots of time,
  fiddling, reading and understanding. This tedious work gets done by AI these
  days, speeding up the process beyond what was thought possible.

- ZoiB packages can have dependenies on each other packages: for example one
  package can bring in the MIDI-remote-control hook, while another one allows
  SD card access over midi, or updating live patches over MIDI. The latter two
  depend on the first, so the system will make sure the MIDI hook gets loaded
  first before the other two.

This is all there is to it, these building blocks allows dynamic growing of the
software running on the box. Loading code, hooking it in. All of this should be
pretty much safe: the built in bootloader always has the last say over what is
running: if any of this would crash the zoia, you can always put the original
firmware on SD, reboot and reflash.

There are some technicalities to take care of - who is in control of the pool
of memory on the box, who decides what parts of the code gets to run at what
moment, etc. Luckily, none of this is too hard to figure out in practice.


## Where to go from here

This is what Zoib brings, it basically opens up the device with endless
possibilities. From here on the question is: what to do with it? 

Here are some ideas currently in the making:

- A formal, composable way to work with time: a new `transport` module taht is
  the big boss over time in a patch: this thing tells other modules what the
  time is, the tempo, the beat, the meter, if the transport is running or
  stopped. Other modules slave to this one: LFOs, sequencers, all using the
  same unambigious interface. No more tears trying to sync your tremolo to the
  LFO, the sequencer to the loopers. Switch from 7/4 to 4/4, all slaves will
  follow.

- Next in is a nice and smooth pitch shifter: This shifter uses a simple trick
  of cross fading between two delayed buffers at variable speed, doing some
  smart correlation to find smooth seams between the buffers at the transition
  just before fading back. It's not too expensive CPU wise and does great on
  many instruments as long as you dont hit too 'odd' harmonics with too long
  repeat intervals.

- What's next from here?


