# Surface Mounting (SMT)

## Pros
* Much more compact final designs.
* Much easier to assemble.
    * With a stencil, solder paste, and a hot plate, assembling a board becomes a very straightforward and easy process.

## Cons
* Harder to "debug" a circuit if something isn't working.
    * This is mostly because the parts are so tiny.
* If you think a component is broken and you need to replace it, extracting a single component can be difficult.
    * You'd have to use a hot plate to liquify all the solder on the board, and then use tweezers to replace the bad component while the board is still liquefied.
    * This might actually be very easy, but I'm always vary of repeated reheating and cooling of the solder to swap out parts.
        * I don't have a ton of support for this, just a bad feeling compared to through hole where you remove a component and can easily just psuh more solder on. I may be wrong though.
* More expensive.
    * A stencil is required for every single new board design to get the right amount of solder paste.
        * A stainless steel stencil from OSH stencils will cost about 15$ not including shipping.
            * Do NOT use the acrylic stencils - they're flimsy, and it's easy to slip extra paste underneath. Spring for the more expensive stainless steel and just get a good, clean surface. Otherwise the 7$ you saved on the stencil is taxed in frustration and poorly assembled board.
        * There are some basic boards with large pads and few components that are widely spaced that you can solder by just using paste but this is rare.
        * I have never had good success with "free-handing" it - if components are too close together and the leads are too tiny (see JST-SH 4-pin connectors) then it's impossible to get a small enough amount of solder on the pad and not have it flow over and merge multiple pads.


Don't ever do through hole if you can avoid it.





# Through Hole