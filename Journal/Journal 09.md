# Journal 09

This week I worked on the audio. Nadia gave me permission to change the song, so I was able to rework it to fit the scanner 
instead of only playing it as it is.

## Working on the audio
Our main concern was that scanning across the beads could make the song jump between sections and sound chaotic or stressful. 
To avoid that, I explored a few ways to split and transform the song:

- **Clarity layers:** I tried making versions of the whole song that range from muffled and distant to the clear original. 
Dark beads would sound far away, like a faded memory, and light beads would bring the voice close. Because every layer is the same song 
at the same timing, switching between them sounds like the song is changing focus rather than skipping.

- **Chunks for the wireless scanner:** The Arduino audio player can only play one file at a time, so I looked at cutting each version into short chunks 
numbered the same way. The scanner would keep moving forward through the song and choose which version of the next chunk to play based on the bead
it's reading.

- **Remix ideas tied to the project:** I also thought about effects that connect to the themes, like adding a wax cylinder crackle to the darker sounds
(since the scanner design is inspired by wax cylinders) or using echo and distance to represent separation. The rule I set was to keep the
lightest version as the untouched original, so the remix never strays too far from the song.

In the end, I cut the music in three different ways and shared them with the team on our Google Drive.
The numbering follows the beads' lightness: the lightest colours start at 1, and the darker the colour, the bigger the number.
I built the cuts around the structure of the song, so the sounds don't clash when someone scans from one bead to another.

The song is about two and a half minutes long, and when I looked at the recording, it plays almost without any breaks and the sound stops at around 7 kHz, which shows it's an older recording. That also means it's hard to separate the voice from the instruments, so working with the whole song made more sense.

![Waveform of the song](images/song-waveform.png)

The team's Arduino code follows the same logic: the audio player reads the files from the SD card as 001.mp3, 002.mp3 and so on, track 1 for the lightest beads and the higher numbers for the darker ones, so the files have to be copied onto the card in order.

## Scanner design
There was some confusion this week about the casing. Some of the team remembered the idea of holding it like a camcorder or flashlight, 
with the sensor at the top, so a sensor at the bottom felt like it went against what we had discussed.
Bianca clarified that Nadia first liked the cylinder held like a flashlight, but after testing a cardboard version she found it awkward.
She preferred holding it from the sides, more like a hand. She also mentioned that the flashlight shape reminded her of the police.
That detail matters a lot for a project about Indigenous family separation, so the bottom-sensor design is the right direction.

Since then, the team has been finalizing the electronics so the casing can be built around them:

- The speaker was soldered this week.
- All the parts together measure about 9 cm × 13 cm.
- The layout is the sensor underneath, the speaker on top, and a hole on the side for the USB cable.
- Sophie's current model includes two holes on top for a hand strap, because the cylinder shape is hard to hold without support.

## Status
- Nadia's ceramic piece isn't finished yet.
- The team is still working on the Arduino code and connecting the audio to the lightness readings.
- The 3D print isn't made yet. It's scheduled for Thursday, so we'll bring the cardboard prototype to tomorrow's check-in.
- The final presentation is on December 9, and we still have check-in meetings before then.
## Reflection
Working on the audio made me think about the experience from the visitor's side. It's not enough for the scanner to work technically;
the sound has to feel calm and meaningful as people move across the beads. The design discussion showed the same thing.
A small detail like the flashlight shape can carry a meaning we didn't intend, so the object has to be designed with the story in mind,
not only with what fits the electronics.

## Next steps
- Get the team's feedback on the three cuts and adjust them if needed.
- Load the audio onto the Arduino player and test it with the lightness readings.
- Test the transitions while scanning across real beads to make sure they don't clash.
- Print the casing on Thursday and check that everything fits.
- Keep checking on Nadia's piece before the December 9 presentation.
