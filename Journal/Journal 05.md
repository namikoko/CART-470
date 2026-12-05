# Journal 05

This week we focused on building the first physical prototype and testing colour detection.
The 3D-printed enclosure was printed on Friday. Before printing, we had to make sure the electronics would fit inside,
so we shared the Arduino's dimensions (68.6 mm × 53.4 mm) with Sophie, who modelled the enclosure and posted it in our Google Doc for feedback.
We first tested with a breadboard, but the colour sensor we're using now connects directly to the Arduino without one.
That helped, because the enclosure is small and a breadboard wouldn't have fit. The final setup is just the Arduino and the colour sensor inside the printed case.

## Designing the enclosure

The enclosure started as sketches with the measurements of each component. The first idea was a hollow rectangle with an opening on the side:
- Internal dimensions: 7.9 cm long, 6.5 cm wide, 2 cm high
- External dimensions: 8.5 cm long, 7.1 cm wide, 2.3 cm high
- Wall thickness: 0.3 cm

![Enclosure sketch with dimensions](images/sketch-enclosure-dimensions.jpg)
![Enclosure ideas and measurements](images/sketch-enclosure-ideas.jpg)
![Top and side views of the lid](images/sketch-lid-views.jpg)
![Sizes of the components](images/sketch-component-sizes.jpg)

The sketches were then modelled in Blender with two options. Option 1 has an opening with no lid, covered by a transparent sheet. Option 2 has an opening at the top with a slide-in lid.

![Blender options 1 and 2](images/blender-options-1-2.jpg)

Option 3 was made in Onshape with a rounded lid. It's more functional, because holding a rectangle with sharp edges is uncomfortable.

![Onshape option 3 with rounded lid](images/onshape-option-3.jpg)

We showed this prototype at the 3D printing lab. Since the enclosure will be held, they advised adding edges on the lid, like a grip, to make it easier to hold and stop it from slipping, since the design is rounded.

![Lid with grip edges](images/grip-lid-model-1.jpg)
![Lid with grip edges, front view](images/grip-lid-model-2.jpg)

This is the final design that was submitted to the 3D printing lab. The estimated time to finish printing was Friday, at the latest Monday.

![Final design for printing](images/final-print-design-1.jpg)
![Final design for printing, side view](images/final-print-design-2.jpg)

## Testing colour detection

On Monday, the team met at 4 pm outside the computation lab to put everything together and test it. There were two printed shapes:
- a handheld scanner with a rounded, ridged form that you hold over a surface
- a flat box with a small opening on top where the colour sensor sits

Both were connected to a laptop by USB so we could read the sensor's values from the Arduino in real time.
To test, the team held the scanner over a phone screen showing solid colours, and checked whether the sensor's readings matched.
Using a phone screen was useful because it gave us clean, consistent colours before trying it on the actual ceramic beads.

![Testing the colour sensor with the 3D-printed enclosure](images/testing-scanner-enclosure.jpg)

Ceramic surfaces are glossy and uneven, so they will probably be harder to read.
Terence was working on getting the sensor to recognize a consistent pattern for each colour, and videos were recorded of the tests for documentation.
Holding the scanner made me think about how the audience will interact with the final piece.
The shape matters: it needs to feel natural to hold, and it has to sit at the right distance from the bead for the sensor to read it accurately.

## Communication with Nadia

We had another miscommunication with Nadia this week.
She messaged Terence asking if we were meeting that day, since she would be in the EV building around 12–12:30.
Terence had been sick and thought the rest of us had already met with her the day before, but she hadn't heard from anyone.
In the end, she confirmed we would see each other in class for our midterm presentations.

This is the second time scheduling has caused a problem, and it's frustrating because time with the client is limited.
I think we need one person in charge of client communication, and we should confirm the date, time, and place in writing before every meeting.

## Reflection

Most of the challenges this week weren't technical. They were about communication and timing.
Still, it felt good to finally have something physical to test.
Once you have to fit real components into an object, you start thinking about size, how people will hold it,
and how it connects to Nadia's ceramics. Now we'll have something concrete to show her at the midterm instead of only ideas.

## Next steps
- Present the prototype at the midterm and get Nadia's feedback.
- Test the sensor on the actual ceramic beads, not just screen colours.
- Link each detected colour to a sound or MIDI note.
- Adjust the enclosure if the sensor distance or fit needs fixing.
- Assign one team member as the main contact with Nadia.
