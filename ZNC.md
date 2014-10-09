## Introduction

[ZNC](http://znc.in) is a an advanced IRC bouncer that keeps you online 24/7.

This page summarizes the Communi way of configuring ZNC for ultimate IRC experience:
- no repetitive buffer playback
- persistent queries

## Download

For the time being, the latest development version of ZNC is needed. Clone the
repository on [GitHub](https://github.com/znc/znc):

    git clone git://github.com/znc/znc.git

## Build

In a nutshell:

    ./autogen.sh
    ./configure --prefix $HOME/znc
    make
    make install

See also [wiki.znc.in/Installation](http://wiki.znc.in/Installation).

## Configure

Create a configuration file:

    $ ~/znc/bin/znc --makeconf
    [ .. ] Checking for list of available modules...
    [ >> ] ok
    [ ** ] 
    [ ** ] -- Global settings --
    [ ** ] 
    [ ?? ] Listen on port (1025 to 65534): 12345
    ...
    [ ** ] Enabled global modules [webadmin]
    [ ** ] 
    [ ** ] -- Admin user settings --
    [ ** ] 
    [ ?? ] Username (alphanumeric): jpnurmi
    ...
    [ ** ] Enabled user modules [chansaver, controlpanel]
    [ ** ] 
    [ ?? ] Set up a network? (yes/no) [yes]: 
    [ ** ] 
    [ ** ] -- Network settings --
    [ ** ] 
    [ ?? ] Name [freenode]: 
    ...
    [ ** ] Enabled network modules [simple_away]
    [ ** ] 
    [ .. ] Writing config [/home/jpnurmi/.znc/configs/znc.conf]...
    [ >> ] ok

## Persistent buffers

ZNC automatically clears playback buffers by default. Disable that for
channels and queries:

    /msg *controlpanel set AutoClearChanBuffer $me false
    /msg *controlpanel set AutoClearQueryBuffer $me false

See also [wiki.znc.in/Query_buffers](http://wiki.znc.in/Query_buffers).

## Playback

Communi has built-in support for the [playback module](http://wiki.znc.in/Playback):

    git clone git://github.com/jpnurmi/znc-playback.git
    ~/znc/bin/znc-buildmod playback.cpp
    mv playback.so ~/.znc/modules/

    /msg *status loadmod playback

See also [wiki.znc.in/Compiling_modules](http://wiki.znc.in/Compiling_modules).
