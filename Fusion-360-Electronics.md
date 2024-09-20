[Fusion 360 Electronics Tutorial](https://www.youtube.com/watch?v=axMYd0YTIPU)

## DRC/Rules
This is an option in the menu bar. This is how you edit all the trace widths at once before doing auto-routing. It also has spacing presets for a lot of things.

## Vias
* When placing via's, in order to connect a wire to a via the via must be named the same as the wire you want to connect to.
    * Zoom in far enough and you will see the pin and wire names on the components.
* To place a via in Fusion 360, do "Alt + v".

## PCB Footprints
Sometimes you buy a part from Adafruit or somewhere else and you want to use it in your circuit but you can't find the circuit footprint for this part. The footprint has the information of the schematic representation for the part (so you can actually add it as a component in your design) and the board layout for the part (the size dimensions and spacing of leads, etc. so you can make a board that will compatible with the part when it's printed).

How do you fix this?

1. If you're buying from Adafruit, go see if you can find the part on Mouser, then download their part files.
    * Mouser has a filter for Adafruit components which is much better than just plain searching for the part on Mouser via the search which may not find it at first.
    * From what I can tell they are a licensed distributor of Adafruit components which means they basically have all of the parts that Adafruit has.
    * If you find a part on Mouser, there is usually an "ECAD Model" section if you click on the part in the Details. This will download a zip file with all of the related information for that part.
        * There will be a ton of folders in the download after extracting the files, but there should be an Eagle folder with an ".lbr" file.
        * Upload the library file for that part to Fusion 360.
            * The menu for placing components should have a button to add your own library from disk. Do that and navigate to the .lbr file for the part and then you should see it pop up as a placeable component in Fusion 360.
                * It's a little annoying that the part will get loaded as an individual component as opposed to being a part of the Adafruit library, but it's not a huge deal honestly. Just makes it slightly annoying to deal with if you're trying to filter libraries in Fusion 360.
2. Adafruit has a GitHub with a ton of component footprints, but it can be hard to find the one you want.
    * They should have the footprint for any part that you buy from them, especially since they often make circuits that use their own components. However, finding the right library file is not trivial. Some libraries haven't been updated in a decade, and they could honestly benefit from a little organization. If I was them, I would have a single library file with every single Adafruit component, which they may have - it just wasn't intuitive to me which repo in their GitHub organization is that repo.

## Ground Pours
Always do a ground pour. Select the board outline and copy it to a polygon that you name "GND". Alternatively, you can free hand draw a polygon around your outline if you have a non-traditional board shape (like a circle that you made). Do this for the top and bottom layer. You'll probably have to place a via to connect those two ground planes.

## Transistors
When you place a standard NPN SOT-23 transistor, there are several options that come up for footprints: EBC and BEC. These are two different configurations for the Emitter, Base, and Collector ports on the transistor. Use the BEC configuration. I asked ChatGPT which one is more common and it was adamant that EBC was way more common, but I think it must have hallucinated. I found it surprisingly difficult to find information on these two configs and looking at the pinouts of several SMD transistors I noticed that they all had the "BEC" configuration. Long story short, always double check that the physical transistor chip will match the Fusion 360 Board Schematic footprint. As far as I can tell, the standard configuration for an SMD SOT-23 NPN Transistor is as follows:
1. Orient the transistor so that the middle pin is at the top, and the two edge pins are at the bottom.
2. The left pin is the Base, the middle is the Collector, and the right pin is the Emitter.
3. This could be different for an PNP tranistor???

You apparently can also check with a multimeter.
1. Put the multimeter in continuity mode (beeps when connected to same point).
2. You should get a reading when the positive lead is on the Base and the negative lead on the Emitter or Collector (for an NPN transistor).
3. The multimeter won't necessarily beep, but it should show a difference from no connection.