Welcome to the designing-circuits-how-to wiki!

These are a bunch of loose notes for random issues I encountered when designing circuits in Eagle.

# Notes:

* Eagle will connect (via air wire in Board View) two components that have pins that share the same name that are not connected in the Schematic View.
    * It's a "feature" that allows you to implicitly connect 100 components that all need "GND" or "PWR" without having to wire them all together. 
    * It's annoying for me who sometimes wants free floating pins because I'm only using 2/4 pins of a component. 
* To flip a component from the top layer to the bottom layer, use the "mirror" command or click the middle mouse button.
    * Note that the Board View is always from the top down, even when viewing the bottom layer. 
        * Imagine that you are standing on a bridge and someone wrote the letter "C" on the underside (bottom layer) of the bridge. If you made the top layer of the bridge (the part you're standing on) transparent and looked through to see the letter "C", the "C" would appear backwards from your top down view because whoever wrote it on the bottom of the bridge wrote it the correct way relative to someone underneath the bridge looking up.
        * This means that top layer components appear with the correct orientation, and bottom layer components will appear mirrored.
* Right Click a piece when moving it to rotate it 90 degrees.
* When placing via's, in order to connect a wire to a via the via must be named the same as the wire you want to connect to.
    * Zoom in far enough and you will see the pin and wire names on the components.