Welcome to the **_resonance_** project space!

## Mine Mapper
This tool is intended to enhance your Minecraft play by allowing you to map interesting locations so that you can easily find your way back again.

While several mapping tools for Minecraft exist already, they all focus on auto-generating a map from the saved level data.  While helpful, some might consider this to be "cheating".  Therefore, I was motivated to create my own mapping tool so that I can play with a clear conscience. :-)

To use this map tool, simply check out the source, build it in Visual Studio 2015 or anything else providing a Typescript to Javascript compiler, then run a web server in the directory containing the index.html file.  I use Mongoose, as it's contained in a single small .exe.

Maps are saved using HTML5 local storage, but can also be imported from and exported to JSON files.

## Morse Decoder
Currently working:
* decodes mouse clicks/button presses into morse code, and then to text
* encodes text to morse code, plays via audio system

Up next:
* decode audio input from microphone

## MuzikComposer
Currently working:
* generates random chord sequences that follow musical rules
* generated sequences include rhythm

Up next:
* generate melodies/harmonies that follow chord sequences
* generate and play MIDI output
* improvise on provided chord sequences & rhythms

## Checkers
Currently working:
* traditional checkers game, can play against the computer

Up next:
* don't remember, haven't looked at code in a while...
