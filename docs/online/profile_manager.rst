.. _online_web_section:

Profile manager
~~~~~~~~~~~~~~~

The cabinet serves a web page where you see and edit your profile from a
phone, in the spirit of PumBi (the desktop tool of the Fiesta era) and the
*My Page* of the piugame site. It works for NX2 up to Phoenix, on your USB
stick or on the machine's profiles.

Opening it
----------

1. Press **F8** on a keyboard plugged into the cabinet, in the menu or in any
   game.
2. A QR code labelled *Profile manager* appears in the side bar of the picture
   for 10 seconds (pressing F8 again restarts the time). In the games up to NX,
   while the players' names are in the side bars, it appears at the bottom of
   the right bar instead, under the P2 name
   (:ref:`online_side_names_section`).
3. Scan it with a phone that is on **the same network as the cabinet**.

.. image:: ../img/profile_manager_qr.png
   :width: 60%

The page lists the players now on the machine (P1 and P2: the stick in their
port, else the machine's default profile, plus other sticks and cards) and, for
each, the games that have a profile. The key, the time and the place of the
code can be changed in :ref:`online_web_ini_section`.

The page is always on and **open to anyone on the network**: see the warning
in :ref:`online_web_ini_section`.

.. image:: ../img/profile_manager_home.png
   :width: 40%

Language
--------

The page opens in the **same language the cabinet menu is set to** (the
**Menu Language** setting, see :ref:`settings_section`). Phoenix's region
languages are offered, plus Japanese: English, Korean (한국어), Chinese (中文),
Spanish (Español), Portuguese (Português) and Japanese (日本語), with English as
the fallback for any text not translated yet.

A **language selector** in the top bar lets each phone or browser pick its own
language, without changing the cabinet or anyone else's device. That choice is
remembered in the browser; clearing it falls back to the menu's language. The
page is translated live, so a new choice takes effect at once.

What each game offers
---------------------

**NX2 and NX Absolute**
  A page in the style of PumBi:

  - **Shop.** Songs are bought with your mileage at the game's own prices;
    prices are the same as in the game. A song the machine already unlocks
    (by its own total mileage, see below) is marked and cannot be bought.
  - **Hidden charts** are not sold: as in the game they come from World Max
    missions only.
  - **Avatars** are free: choose any, shown with the game's own pictures.
  - **Missions.** The World Max missions, with which ones are done, as a
    **map** or a **list** (the switch above them). The map is the game's own
    World Max map with a mark on every mission: green when cleared, yellow
    when it can be played (a neighbour is cleared), grey when still locked,
    and the paths between missions. NX Absolute has its world map plus the
    maps of its lands (WestPalZ and the space zones). Phantomia missions show
    once played. Tap a mission to see it; drag, pinch or use the buttons to
    move and zoom.
  - **Records.** Your best scores.

.. image:: ../img/profile_manager_nx2_shop.png
   :width: 40%

**Fiesta and Fiesta EX**
  A **PP shop** of Quest World items. PP is earned by leveling up. The game
  never stored PP and the server that handled them is gone, so *the amounts
  are invented*: the rule "PP comes only from levels" is the original one, the
  numbers are not. What you spent is written to a ledger file on the stick
  (``ntdec/rewards_fiesta.json`` or ``ntdec/rewards_fex.json``): deleting it
  gives the PP back.

  **Missions**: the Quest World missions as a **map** of the game's hexagon
  zones (Mission Zone, the Hell zones, Skill Up, Co-op, Heaven) or a **list**.
  Each mission shows its song, kind (Single, Double, Co-op, Skill Up), how
  often it was played and the best grade; cleared ones are green. Warp
  hexagons open the zone they lead to. What a mission asks of you is not
  shown: the game keeps it in a form not read yet.

**Fiesta 2**
  **Rewards** are claimed by level and by mission count, as the REWARD button
  of PumBi did: charts, Music Train slots and the music tempo and skin
  options. Nothing is bought: a reward is claimable once its level or mission
  count is reached. The **missions** are listed as for Fiesta EX (Fiesta 2
  has no mission map).

**Prime, Prime JE, Prime 2, XX and Phoenix**
  A *My Page* in the style of the piugame site: your **name**, **avatar**,
  **title** and your **best scores**. These are written to your
  ``profile.ini`` (:ref:`format <online_profile_ini_section>`) at once and
  the game uses them at the next login. Scores are only shown: the page never
  changes them.

  - **Quests** (Prime, Prime 2, XX): the Quest Zone, with each quest's goal
    as the game words it, your plays and best grade. XX also tells cleared
    from failed; Prime and Prime 2 do not report that to the machine, so
    there only plays and grades are shown.
  - **Shops** (:ref:`online_shops_section`): a **Chart shop** in Prime 2
    (locked charts), and an **Avatar shop** and a **Title shop** in XX and
    Phoenix, all paid with the PP of the profile. The avatar picker lists
    only avatars you own.
  - **Titles** (XX, Phoenix) are shown by name, with what earns them. A title
    is **earned**: the machine's game server checks every song you play
    against the title's rule and keeps the titles you earned in your profile.
    Only earned titles can be chosen (plus BEGINNER in Phoenix and "no title"
    in XX). Titles whose rule the machine cannot check (tournaments, staff,
    rankings, ...) cannot be earned here; the rules come with the updates,
    and requirements marked *unconfirmed* come from fan sources about the
    original game. A new Phoenix profile starts as BEGINNER. Titles no play
    can earn are sold in the Title shop. A failed stage does not count for
    any title (:ref:`online_titles_section`).

**Infinity**
  Infinity keeps its profile on your stick, in the folder
  ``Pump It Up Infinity`` (:ref:`how the stick is used <online_usb_infinity>`).
  The page shows it as a *My Page*: your name, sessions, play time,
  calories and Mission Zone experience; **Best Scores** (per chart: the song,
  Single or Double and the difficulty, the grade as the game's result screen
  shows it, the score and how often you played it); **Plays** (the scores the
  game keeps on the stick, newest first: it keeps the best few of every
  chart, not every play); and **Missions**, the Mission Zone by zone with
  each mission's goal, whether you passed it (and how many times, up to
  "3+"), your best grade in it and which zones your experience has opened.
  The page only reads the profile: the game signs it, and a profile changed
  by anyone else would be refused by the game. The song's name is its folder
  name in the game; there are no banners.

**Zero and NX**
  These games keep no save. At the end of a credit played by **one** player
  they show an *Internet ranking* code (``XXXX-XXXX-XXXX-XXXX``) that players
  once typed on piugame.com. The page records it for you:

  - **On this cabinet**, nothing to do: while Zero or NX runs, every stage you
    play (song, chart, score, grade, the judgments and max combo) and the code
    of the credit are written to the profile of **your side** (your stick in
    that side's port, else the machine's profile of that side, as for the
    other games). The live pages show the song and the scores too
    (:ref:`online_streaming_section`).
  - **A code from elsewhere** (a photo of another machine's screen, an old
    note): type it in *Ranking codes* or *My Page*. It is checked (a wrong
    character is caught by the code's checksum) and added once.

  A code holds the credit's **total score** and its **four songs**, nothing
  else (no grade, name, machine or date), so a typed code adds a credit, not
  stage records. *Best Scores* and *Plays* come from the stages played on
  this cabinet. Song names of a typed code appear once the game has run on
  the machine (the names come from the game itself). The format is described
  in ``elfloader/server/piuweb/DESIGN.md``, "Internet ranking codes".

**1st to Exceed 2**
  The older games (1st, 2nd, O.B.G. to PREX 3, Exceed, Exceed 2) keep no
  save and show no code. While one of them runs on this cabinet, the cabinet
  records **each stage when the evaluation screen comes**: song, chart and
  level, score, the judgments and max combo, the grade where the game has
  one (Exceed, Exceed 2; the 1st to PREX 3 ports report none) and the stage
  number. A stage break counts as a play too. The game then appears on your profile with
  *Profile*, *Records* (your best score per song and chart) and *Plays*
  (every stage, newest first).

  - A play goes to the profile **your side plays with now**: the machine's
    profile of that side, or your USB stick once you plug it into that side's
    port, or your AM.PASS card once you tap it on that side's reader. **F9**
    (P1) and **F10** (P2) on the keyboard put the side back on the machine's
    profile.
  - Not recorded: the demo (attract) play, a stage nobody played, and a stage
    played (even partly) with **Autoplay** from the live pages
    (:ref:`online_streaming_section`).
  - One stage is one play: nothing is counted twice.

Song names and banners are read from the game's own data on the machine when
the page is shown; nothing of the games is on the page's server or in this
manual. The first time after an update, a game's list is built in the
background (:ref:`troubleshooting <online_trouble_section>`); it is kept
encrypted in ``/SETTINGS/piuweb`` and tied to this machine.

Names
-----

On Fiesta, Fiesta EX and Fiesta 2 the name is **4 to 8 letters or digits and
begins with a letter**. Every other game also takes at most **8 characters**
(``profile.ini``); only Infinity takes up to 16.

When your changes take effect
-----------------------------

The games of the older family (NX2 to Fiesta 2) keep their save on the stick
and read it when they load. So a change made while that game is running is
**queued** on the stick (``ntdec/pending/``) and **applied before the game
next loads the save**, or when the game exits. If no such game is running,
it is applied at once. Before every change the old save files are kept in
``ntdec/backup/``. The page shows the queue and can clear it.

Prime to Phoenix read ``profile.ini`` at every login, so their changes are
immediate.

Whose profile it edits
----------------------

In this order: the profile on a **stick** in a player's port, then the
machine's **default profiles** (left and right side) and the profile of
each **card**. The older games exist only on sticks: with the default
profile they say to insert your stick.

If the machine is not licensed the page shows only that
(:ref:`license_import_section`), and a game's page appears only when that game
is installed.

.. image:: ../img/profile_manager_nolicense.png
   :width: 40%

.. _online_side_names_section:

Names in the side bars (1st to NX)
----------------------------------

The games up to NX (1st, 2nd, O.B.G. to PREX 3, Exceed, Exceed 2, Zero, NX)
show a 4:3 picture in the middle of a wide screen, with black bars left and
right. While one of them runs, the cabinet writes the players' profile names
in those bars: **P1 in the left bar, P2 in the right one**, in the menu's
font, with ``USB`` or ``AM.PASS`` under the name when the profile is a stick
or a card. Nothing is drawn over the game picture and the game runs exactly as
fast as without the names.

Which profile a side shows:

- the machine's own P1 / P2 profile, when nothing else is in;
- your USB stick, once you plug it into that side's port
  (:ref:`online_usb_ports_section`); pulling it out puts the side back on the
  machine's profile;
- your AM.PASS card, once you tap it on that side's reader;
- **F9** (P1) and **F10** (P2) on the keyboard put that side back on the
  machine's profile (a stick still plugged in is ignored until you plug it in
  again).

The names change as soon as a stick or card comes or goes, or a name is
edited on the page. A long name is made smaller, then cut with ``...``.
Nothing is shown when the game covers the whole screen (a 4:3 monitor, or a
game that switched the screen to 640x480) and in NX2 and later games, which
show their own profiles. ``side_names=0`` in :ref:`online_web_ini_section`
turns the names off.

While the names are shown, the F8 QR code moves to the bottom of the right
bar, under the P2 name, so it covers neither the name nor the game: at
1280x720 it is 160 pixels wide (4 pixels per module), a little smaller than
usual, so hold the phone closer. On a screen whose bar is too narrow for it
(a long address on a 16:10 screen) it goes to the lower-right corner at its
normal size and covers the right edge of the game picture while it is shown.

.. _online_web_pmod_section:

PMod songs
----------

The **PMod songs** page (``http://<cabinet>/pmod/``, the *PMod songs*
button of the home page) manages the songs you added to PMod, like the
:doc:`USB importer <../importer/pmod>` but from a phone or a computer on the
cabinet's network. It shows **names only**: no banners, no previews, no
music, and no chart editor.

On the GAME partition the songs are in ``PMOD/songs`` and the packages in
``PMOD/songs_pkg`` (PMod sees them as ``Songs`` and ``SongPackages``):

- A **channel** is a song group, a folder ``PMOD/songs/<channel>/``. The page
  lists every channel with its songs and whether it has a **banner**.
- A **song** is a folder ``PMOD/songs/<channel>/<song>/`` with its chart
  (``.ssc``, ``.sm``, ``.sma``, ``.ksf``, ``.pmod``, ...) and the files the
  chart names.
- A **song package** is a ``.zip`` in ``PMOD/songs_pkg`` that PMod reads as
  it is; inside, channel folders holding song folders
  (``<channel>/<song>/<files>``).

What you can do:

1. **Create a channel**: type a name and press *Create channel*. It makes an
   empty folder. Names may not contain ``< > : " / \ | ? *``, start with a
   dot, or repeat another channel's name (upper or lower case alike).
2. **Upload a song** into a channel: a ``.zip`` holding the song's folder (or
   the song's files, then the folder is named after the zip).
3. **Upload a pack of songs** into a channel: a ``.zip`` holding song
   folders (or one folder of song folders, like a stick's
   ``Songs/<group>/``). A picture next to the song folders becomes the
   channel's banner when the channel has none.
4. **Banner**: add, replace or remove the channel's banner (PNG, JPEG, GIF
   or BMP, at most 4 MB and 4096 pixels a side). PMod uses the picture in
   the channel folder; the page keeps just one.
5. **Delete** a song, a whole channel (with all its songs) or a song
   package. Each asks for confirmation first; it cannot be undone.
6. **Upload a song package**: the ``.zip`` is kept as it is in
   ``PMOD/songs_pkg``.

Before anything is written, the cabinet checks the zip and installs
**nothing** when something is wrong, listing what:

- every song folder has a chart PMod can load;
- every file the chart names (``#MUSIC``, ``#BANNER``, ``#BACKGROUND``,
  ``#CDTITLE``, ``#JACKET``, ``#PREVIEW``, ``#LYRICSPATH``, ...) is in the zip
  (upper or lower case does not matter, as in PMod); a chart without
  ``#MUSIC`` needs an audio file in its folder;
- the zip has no tricks: no absolute paths, no ``..``, no links, no
  encrypted files, no names the disk cannot hold, no song name the channel
  already has;
- it fits: at most 1024 MB per upload, 20000 files per zip and the free
  space of GAME (``pmod_upload_mb``, ``pmod_max_files``,
  ``pmod_unpacked_mb`` in :ref:`online_web_ini_section`).

Background changes the chart names but the zip lacks only give a note
(PMod also looks for them in its own backgrounds). The page shows the
progress of the upload, then the result.

.. important::
   - Every change needs the **operator key**, ``operator_key=`` in the
     ``[web]`` section of :ref:`online_web_ini_section`. Without one set, the
     page only lists the songs.
   - Changes are refused **while a game runs** (PMod or any other): use the
     page while the machine is in the menu.
   - The GAME partition stays read-only; the cabinet makes it writable only
     for the moment of the change and read-only again right after, also when
     the change fails.
   - New songs appear the next time PMod starts.

.. _online_web_cards_section:

Card profiles
-------------

A tapped AM.PASS card is a profile too. The page lists every card used on the
machine next to the sticks, and shows and edits its saves the same way
(:ref:`online_card_profiles_section`). On the older games the changes are
queued while the game runs and applied before it next loads that card's save,
like a stick's, with the queue kept in the card's folder
(``ntdec/pending/``) and the previous files in ``ntdec/backup/``.
