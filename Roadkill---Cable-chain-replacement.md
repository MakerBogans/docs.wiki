## Background

Currently most printers are wired via a cable chain or umbilical cord (grouping all the cables in one big one) is used. While the previous methods are still fine, They introduce extra weight, and complexity if a cable breaks. For a cable chain, replacing a broken wire can be a pain. ![EafPtHtUEAEgSz3?format=jpg&name=small](https://pbs.twimg.com/media/EafPtHtUEAEgSz3?format=jpg&name=small)

For an umbilical, the pain can be in the reduced amount of Z height you have available, due to the rigidity of the cord.

## What is it?

Roadkill is a replacement to the existing methods where a ribbon cable is used, with a breakout board on both ends to allow you to wire up your printer. There are less total parts involved, with a lighter total weight. If a wire does burn out, replacing it will be quick and easy.

### In progress test videos:

https://imgur.com/WHn5M4x

https://imgur.com/G4SfyLE


Here is a quote from Eddie, who sums it up better than me:
Roadkill is a toolhead board to use with ribbon/fpc cables for cable runs in 3d printers. These can be drop in replacement wiring into your chains, or can potentially hold it's shape and flex like a chain. The idea is to see if this can become a proper alternative to chain runs (avoiding the bulkiness of chains) and umbilicals (which eat-up a lot of height). They can also be easily separated into 4-5 conductor width sizes to easily drop into your chains as well. And, if toolboards were made with ribbon cables, the use of IDC connectors which are lower profile than microfit connectors is an added bonus.

We are going with cicoil flexible ribbon wire that comes in at 28awg gauge. There are other alternatives such as Molex TempFlex and 3M ptfe ribbon wires. With 28awg, each conductor can safely carry up to ~1.4A. This means they are suitable for wiring anything to the toolhead and gantry except for the hotend heater. For that, bundling 2x 28awg conductor per hotend heater conductor brings the effective gauge to 25awg, which can handle ~2.7A. This will work with 24V systems and up to 60W heaters (remember heaters don't run 100% full blast all the time).

Currently, mounts and methods to run the ribbon cable is still in development; however these should be trivial. 
`

## What do I need?

You will need 

* Circoil ribbon. We have settled on 20 Pins at the moment, which includes doubling up on the heater cables to give it enough power. https://www.digikey.com.au/en/products/detail/cicoil/310J101-20/3524317
* (Testing this) Steel backers https://www.aliexpress.com/item/1005003015896298.html are made to make the cable be less floppy. .1mm has been tested to be okay so far, more trials needed.

Here is a datasheet on the Circoil Ribbon we have been going through.
https://www.digikey.com.au/htmldatasheets/production/1122157/0/0/2/666k101-26.html

## Where do i get it?

This is still a making in progress. The parts above, and the PCB board.

## How do I make it?
We have a PCB board design: ![PCB photo](https://i.imgur.com/lIIdIvk.jpg) that we are trying out. 
![Credits to Emilien!](https://i.imgur.com/An8ao3X.jpg)

#roadkill on the discord has far more information than this one, we have been making some small batches for those interested.


You will need to find or make a mount for the PCB on the toolhead to hold it in place. This is in progress! Most development is being tested with a Frankensherpa or Mantis one, but it will be an easy one to make.

## How do I use it?
* Get circoil ribbon
* Plan on your option to support it (we are trying a thin steel backer - something else may be better too, like a TPU backer, or a cabling sheath)
* Solder on connectors to the PCB board
* Do wiring from your PCB to your printer motherboard as needed
* Do wiring with the nice short cable lengths from the toolhead.