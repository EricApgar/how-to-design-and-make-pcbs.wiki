There are two main types of PCB's (Printed Circuit Boards) and three methods for soldering for a home electronics hobbyist. They are described below with the necessary equipment and tips for each method.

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

## Pros
* Cheaper (than surface mount).
    * Not the board itself, but you don't have to buy stencils which can get expensive.
* Easier to "debug".
    * If something goes wrong and you can figure out the bad component, replacing it is fairly easy - remove the solder and replace the component.

## Cons
* Bigger Boards.
    * Components have to be spaced farther apart to allow the soldering iron access without messing with other components.
* Time consuming.
    * Soldering every component (especially on busy boards) starts to take a long time.
* Messy.
    * Unless you're really good at solder, these boards tend to just look messier than surface mounted ones.
    * Messier *usually* is related to problems with functionality.

I've moved away from Through Hole PCBs. They're okay if you've never worked with PCBs, for prototype boards where you have spread out components, and if you're trying to keep cost way down. Ultimately though, they're more work and much messier than a surface mounted PCB with a stencil. I am at the point where I value consistent, clean, faster, and easier production and I'm willing to pay an extra $25 to get this. Even for a single test board, I do surface mounted because they are so much easier to deal with and produce better results.

# Surface Mount PCB
All pads for attaching components lie on the surface(s) of the board. There are typically no *soldering* holes going through the board*.

*Some components have a mixture of through hole and surface mount contact points with the through hole contacts usually being structural in nature and not for electrical connection.

## Soldering Hot Plate
This is a basically a block of aluminum that heats up like a frying pan and melts the solder by warming up the board.

### Equipment
* Hot Plate.
    * Amazon: TLBZK-1010 350W 110V Soldering Station Hot Plate.
        * No complaints with this device - it works great.
* Solder Paste.
    * Chip Quik Solder Paste, Lead-free, RoHs.
    * Any lead-free decent solder past works - make sure it's in a syringe for easy use.
    * A very small amount of this goes a *very* long way - the syringe does not need to be large.
* PCB Stencil.
    * This should be available to buy when you order your PCB.
    * Material: Stainless Steel - it's more expensive than the plastic and is 100% worth it. 
    * Thickness: 4-5 mils.

### Pros
* Great for single side boards (or at least one side of single side boards).
* Easy and Fast to assemble with a stencil.

* Tutorial [here](https://www.youtube.com/watch?v=ZvmTMEJF3Bk&t=121s)

## Hot Air Rework Station


