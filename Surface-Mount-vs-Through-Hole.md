There are two types of PCBs: Surface Mounted (SMT/SMD) and Through Hole.

Below are the Pros/Cons of **Surface Mounted PCBs** (contrasted to *Through Hole*).

## Pros of Surface Mounted
* Much more compact final designs.
    * The components are smaller so the board is smaller.
* Much easier to assemble.
    * With a stencil, solder paste, and a hot plate (and maybe hot air rework station), assembling a board becomes a very straightforward and easy process.
        * You need a steady hand for placing the tiny parts onto the board, but it's still quicker and cleaner than trimming leads on components and soldering by hand.
* Cleaner final product.
    * Surface mount soldering with a stencil always results in a more consistent and clean output than soldering through hole by hand with a soldering iron.
    * There is a direct relationship to cleaner soldering and a more functional board.
* If you plan on doing more than a single board, then SMT will save you time (and by extension money) in the long run.
    * If you do a "prototype" design that's through hole just to see if it works, then you basically have to redesign the whole board when you switch to SMT, which negates any time savings by doing a "prototype".
        * The *circuit schematic* will be the same, but the *board schematic* will be drastically different. You will have to swap out the through hole components for their SMT though, which can be frustrating as sometimes your library in F360 may have a through hole part but not an equivalent SMT part.
        * The board schematic itself will need to be completely redesigned since all the components are different sizes and may have connection pads in different locations. Board design is by far the bigger effort of the two (schematic vs. board) in designing a PCB, so this is bad.

## Cons of Surface Mounted
* Harder to "debug" a circuit if something isn't working.
    * This is mostly because the parts are so tiny.
* If you think a component is broken and you need to replace it, extracting a single component can be difficult.
    * You'd have to use a hot plate to liquify all the solder on the board, and then use tweezers to replace the bad component while the board is still liquefied. You may also lose solder as you remove the component.
    * This might actually be easy, but I'm vary of repeated reheating and cooling of the solder to swap out parts.
        * I don't have a ton of support for this, just a bad feeling compared to through hole where you remove a component and can easily just push more solder on. I may be wrong though.
* More expensive.
    * A stencil is required for every single new board design to get the right amount of solder paste.
        * A stainless steel stencil from OSH stencils will cost about 15$ not including shipping.
            * Do NOT use the acrylic stencils - they're flimsy, and it's easy to slip extra paste underneath. Spring for the more expensive stainless steel and just get a good, clean surface. Otherwise the 7$ you saved on the stencil is taxed in frustration and a poorly assembled board.
        * There are some basic boards with large pads and few components that are widely spaced that you can solder by just using paste but this is rare.
        * I have never had good success with "free-handing" it - if components are too close together and the leads are too tiny (see JST-SH 4-pin connectors) then it's impossible to get a small enough amount of solder on the pad and not have it flow over and merge multiple pads.

# Summary
I recommend always designing PCB's as Surface Mount over Through Hole from the beginning. You'll have to spend more money up front but I would rather pay money and have a smooth assembly process than save a few dollars and be frustrated with a longer, messier assembly. Also, this up front cost easily balances out if you do more than one or two boards. [OSH Park](https://github.com/EricApgar/how-to-design-and-make-pcbs/wiki/PCB-Manufacturers) ships their prototype boards in sets of three, so if there's nothing wrong with your design then you're already set to keep using the same stencil and just buy more boards.  

Also, I don't think the argument that "this through hole is just for the prototype" is a valid one. "Prototype boards" aren't really helpful in principle. You shouldn't make something that, if it works, you know you will have to redesign. The prototype phase is you messing around with loose components at your desk on one of those prototyping breadboards with all the holes in them. You do that to confirm the design works, and then you should design with final manufacturing in mind.

Design a PCB as SMT from day one, unless you have excellent reasons not to. "I only need a single board, I already have the appropriate components in through hole form, and I don't want to spend money to buy a hot plate and hot air rework station" is probably the only good reason to do through hole.