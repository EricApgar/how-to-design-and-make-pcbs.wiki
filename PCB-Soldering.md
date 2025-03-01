There are two main types of PCB's (Printed Circuit Boards) and three methods for soldering for a home electronics hobbyist. They are described below with the necessary equipment and tips for each method. For the pros and cons of each board type, see [this page](https://github.com/EricApgar/how-to-design-and-make-pcbs/wiki/Surface-Mount-vs-Through-Hole).

# Through Hole PCB
Holes are punched all the way through the PCB, components are inserted and then soldered to the board.

## Through Hole Soldering

### Equipment
* Soldering iron.
* Solder wire.
    * Use SNn99, Lead-free RoHs solder wire.
    * This melts typically around 400 C so set your soldering iron temperature accordingly.
* Lead-free Tip Tinner.
    * Helps solder stick to your soldering iron.
* Brass Wool.
    * Cleans the soldering iron tip between components.
* Desoldering Pump.
    * To remove solder on a component you need to extract.

### Tips
* Wear an N95 mask, safety goggles, and use a fume extractor. Wash your hands afterwards. 
    * Flux burn off releases some nasty fumes that you don't want to breathe in, even from lead free solder, so it's always good to try to be as clean as possible and take some basic safety precautions.
* Coat your soldering tip in solder and then turn it off after you're done. The solder blob will help prevent the tip from oxidizing (?) which helps solder stick to it in the future.
* After your iron heats up for the first time each soldering session, smush it into some tip tinner to get the tip nice and shiny silver and have solder stick to it.

# Surface Mount PCB
All pads for attaching components lie on the surface(s) of the board. There are typically no *soldering* holes going through the board*.

*Some components have a mixture of through hole and surface mount contact points with the through hole contacts usually being structural in nature and not for electrical connection.

The two methods for soldering 

## Equipment
* Solder Paste.
    * Chip Quik Solder Paste, Lead-free, RoHs.
    * Any lead-free decent solder past works - make sure it's in a syringe for easy use.
    * A very small amount of this goes a *very* long way - the syringe does not need to be large.
* PCB Stencil.
    * This should be available to buy when you order your PCB.
    * Material: Stainless Steel - it's more expensive than the plastic and is 100% worth it. 
    * Thickness: 4-5 mils.
* PCB holder.
    * The PCB needs to be held still with the stencil lined up over the top of the board. The best way to do this is to 3D print a PCB holder that has a cutout for the PCB and is large enough that the stencil can be taped flush against the top of the board.
    * See [here](https://github.com/EricApgar/HarryPotterLamp/tree/main/common/Stencils) for some example PCB holder .stl files.

## Process
Here are some basic instructions on how to surface mount solder. It's 10x better to just watch a few videos online, but I have these here for reference.
1. Place the PCB in the stencil with the pads facing up.
0. Clean the PCB with IPA and a cotton swab.
0. Line up the PCB Stencil on top of the PCB and tape it to the holder.
    * It should be flush with the top of the board and the PCB holder.
    * Recommended that only one side be taped to allow the stencil to flip up and extract the board after the solder paste is applied.
0. Use the solder paste syringe to squeeze out a very small amount of solder paste onto all of the exposed pads of the PCB.
    * You only need about 1/4 of a grain of rice of solder per exposed pad.
0. Use a credit card like object to scrape over the solder paste and apply it to the pads.
    * Start at the side of the stencil you taped and always sweep away from that direction.
    * Make multiple passes to apply the solder paste to the pads.
0. Remove the board from the PCB holder.
0. Use tweezers to place all the components on the board.
    * Press them slightly into the solder paste very gently.
0. Heat the solder via **Soldering Hot Plate** or **Hot Air Rework Station** until the components are applied to the board.

## Soldering Hot Plate
This is a basically a block of aluminum that heats up like a frying pan and melts the solder by warming up the board. It's super easy to use, it works great, and this is the top choice for how to solder a PCB.

### Equipment
* Hot Plate.
    * Amazon: TLBZK-1010 350W 110V Soldering Station Hot Plate.
        * No complaints with this device - it works great.
 
### Process
1. Heat the station to **200 C**.
0. Use tweezers to place the PCB with its solder and components on the plate.
0. Watch the plate until the solder "silvers".
    * It will let off flux vapor and turn from grey to silver in color.
    * It happens fairly quick - a 5-10 seconds from putting the board onto the plate.
0. Realign any shifted components.
    * It is normal and common for some components to shift around once the solder liquefies.
    * Use tweezers to gently push the components back into their correct orientation.
    * Capillary action (?) should make the components "want" to line up correctly with a little nudge.
0. Remove the board from the hot plate.
    * Wait a couple seconds after the solder silvers to make sure that it has all transformed.
    * Take care not to shake or tip the board - the solder hasn't hardened yet so components can still move if you're not careful.
0. Let the board cool and harden for ~30 sec.

## Hot Air Rework Station
This is basically a concentrated hair dryer with a tiny nozzle.

### Equipment
* Any generic Hot Air Rework Station on Amazon is probably fine.

### Process
1. Heat the station to 200 C.

