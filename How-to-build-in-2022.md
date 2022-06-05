# Linux/WSL

Tested in Debian 11 WSL

Install packages    
`sudo apt-get install make gcc bison git python2`

Install python2 pip and dependencies    
`wget https://bootstrap.pypa.io/pip/2.7/get-pip.py`    
`python2 get-pip.py`    
`python2 -m pip install pillow pypng`    

Clone repository    
`git clone --recursive https://github.com/TwitchPlaysPokemon/pokemonAnniversaryRed.git`    
`cd pokemonAnniversaryRed`    

Have to change the makefile to use python 2 instead of python 3    
`nano Makefile`    
change `PYTHON := python` to `PYTHON := python2`    
save and quit

Clone the specific version of rgbds we need (0.2.0 and 0.2.1 had segfaults on linking, but 0.2.2 seems to work just fine)    
`git clone -b v0.2.2 https://github.com/gbdev/rgbds.git`    
`cd rgbds`    
`make`    
`cd ..`

Finally, build the ROM. We'll temporarily prepend the rgbds 0.2.2 we built to the path instead of installing it (so it doesn't overwrite newer versions). You will need to do this every time you open a new WSL terminal.

`export PATH=./rgbds:$PATH`    
`make`    

It built working ROMs of Anniversary Red and Anniversary Blue. Both of them load in my emulator and I was able to view the title screen and start the game.

This repo is _very_ out of date though. I would encourage you to use the up-to-date [pokered](https://github.com/pret/pokered) repo they were initially branched from.

If you want to skip having to update PATH every time, you could install rgbds 0.2.2 as the main rgbds.    
`cd rgbds`    
`sudo make install`
