# Journal 11

This week we focused on low-fidelity prototypes of the scanner, putting the electronics together, and getting ready for the final presentation.

## Low-fidelity prototypes

We made low-fidelity versions of our three scanner designs out of cardboard and paper to test their shape and how each one feels to hold before committing to a final print.

**Design prototype #1**
The first design is an improved iteration of our initial model. It has a more rectangular shape with heavily rounded edges, combining elements of our original design with Nadia's vision of referencing the appearance of wax cylinders. Since this version is already thicker, we decided to add a handle.
- The edges will be rounded even more.
- A velcro handle will be added.
- The sensor opening is on the bottom.

![Low-fidelity prototype 1](images/prototype-1.jpg)

**Design prototype #2**
This design intentionally imitates the appearance of the wax cylinder that inspired Nadia's project. Since the components need to fit inside, the casing has to be more elongated so it looks clean rather than bulky. For colour, the case could stay black, or be printed in one of the tapestry's colours so it feels like part of the art piece.
- The sensor sits on the bottom, on a flat surface.
- A handle is a possible addition.

![Low-fidelity prototype 2](images/prototype-2.jpg)

**Design prototype #3**
This design is also cylindrical, to replicate traditional wax cylinders. The base is flatter, because Nadia mentioned she would prefer to hold the object by its sides rather than like a flashlight. To keep her original vision while accommodating this, we added a handle instead of adding grips to the sides.
- There is no flat surface.
- An opening holds the sensor in place. Its walls are recessed inwards, so the scanner keeps its cylinder shape while the sensor stays stable.

![Low-fidelity prototype 3](images/prototype-3.jpg)
![Prototype 3, opening for the sensor](images/prototype-3-opening.jpg)

Making these physical versions helped us compare the designs in a way sketches couldn't. Small details, like where the sensor sits and whether there's a flat surface, change how the scanner rests against the beads and how natural it feels in the hand.

## The printed case

We printed a first version of the case, but we'll need a new version. The final case will be purple to match the project's design and reference the beads in the tapestry. We're not sure yet how the purple will affect the scanner's functionality. Since the sensor reads the lightness of the beads, a coloured case could change the light around the sensor and affect the readings. We'll have to retest the scanner once the purple case is ready.

## Electronics

We soldered the Arduino to the other electronic components. Until now, most of our tests used loose connections, so soldering makes the setup more solid and compact, and closer to something that can actually fit and stay secure inside the case.

The code also went through a few versions. One version played a different track depending on how light or dark the bead was, from track 1 for the lightest to track 4 for the darkest. Other versions tried playing random clips. The latest version plays one song on a loop, and the brightness shapes how it sounds instead of switching tracks: light pieces play louder with a normal sound, dark pieces play quieter and more muffled, and when nothing is under the sensor the song keeps going very quietly underneath. This is closer to the idea of the voice becoming clearer as you move across the beads, and it avoids the song jumping around. The scanner also turns on and starts playing by itself, with the white light under the sensor staying on, so it doesn't need a computer at all.

## The piece and meeting Nadia

The beadwork piece is finished. We were supposed to meet Nadia, but she wasn't there. The piece was also missing a hanging rod, so we left it there for now instead of taking it with us.

## Reflection

This week showed how many small parts still need to come together at the end. The design, the electronics, the audio and the piece were each developed separately, and now every change affects the others: a new case colour means retesting the sensor, and the case shape depends on how the soldered parts fit. With the presentation coming up, the priority is testing everything together on the real piece rather than adding new features.

## Next steps
- Print the final case in purple.
- Retest the scanner with the purple case.
- Wait for the hanging apparatus to be added to the piece.
- Final presentation.
