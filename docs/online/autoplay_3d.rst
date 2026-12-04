.. _online_3d_section:

3D autoplay
~~~~~~~~~~~

The song player of the :ref:`Profile manager <online_web_section>` can show a
chart danced in 3D: a character on a Pump It Up stage steps every note of the
chart, in time with the song's music. It is an **autoplay**: nobody plays it,
nothing is judged or scored, and nothing is saved to a profile. Use it to see
how a chart is stepped (which foot goes where, when to turn, when to hold the
bars) before you try it on the pads.

Opening it
----------

In the song player (``http://<cabinet>/play/``), pick a song. Every chart of
the song, and every UCS of your own in the list, has a **3D** button; the UCS
editor has one in its toolbar too. It opens the 3D view **in a new tab**, so
the song player stays where it was.

The first time takes a little while: the page downloads the character and the
stage (about 5 MB), then works out the steps (*Calculating the motion...*). A
phone works, but a computer or a tablet is more comfortable. The browser needs
WebGL (every current browser has it).

What it shows
-------------

- The stage with its five panels (ten for a Double chart). A panel lights up
  when one of its notes arrives, and the cabinet's screen shows the song
  player's own picture of the chart.
- The character stepping the notes, holding the long notes, and holding the
  safety bars as set below.
- Below the view, a time bar: drag it to go to any moment of the song.

The controls
------------

- **Play** (or the space bar) starts and pauses. The left and right arrow keys
  go one second back or forward.
- **Speed**: from 0.25x to 2x, to watch a hard part slowly.
- **AV offset (ms)**: when the steps and the music do not match on your device
  (a Bluetooth headset, for example), move the picture earlier (positive) or
  later (negative).
- **Character**: who dances, when the machine has more than one.
- **Load VRM...**: dance with your own character, a ``.vrm`` file (VRoid
  Studio and most avatar tools make them). The file stays in your browser: it
  is not sent to the cabinet, and it is gone when you close the tab.
- **Bars**: how the character uses the safety bars. **Auto** holds them when
  they are within comfortable reach, **Always** holds them the whole song
  (leaning back to reach them), **Never** leaves the arms free.
- **Clothes** (only for characters whose clothes are separate layers): how
  the skirt and the hem move. **Spring colliders** (the default) lets them
  swing without passing through the legs; **Follow body** makes them move
  exactly with the body (no swing); **As modelled** uses the file as it is.
- **Figure**: the character (the default), or views that show how the motion
  is made: the skeleton as a stick figure, the targets of the feet and hands
  as spheres, or both.
- **Back**, **Front**, **Side**, **Top**: where the camera looks from.

The steps are worked out by the page itself, the way a good player would step
the chart. They are a suggestion, not the only right way to play it.
