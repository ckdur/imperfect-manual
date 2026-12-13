Other games Importer (PRO 2, Pump Jump)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Overview
^^^^^^^^

**Pump It Up PRO 2** and **Pump It Up Jump** are StepMania-based side games.
They have no dongle and no encrypted disk: the importer copies them from a
plain game folder, the way they are kept as files.

Supported Games
^^^^^^^^^^^^^^^

- **Pump It Up PRO 2** (license: ``pro2``), R14 build, Feb. 22 2010
- **Pump It Up Jump** (license: ``pjump``), 1.0, Aug. 14 2008

The license must include the game; a license that lacks it is refused with
"This license does not include ...". Ask your licenser for a new license.

**Pump It Up PRO** (the first one) has no importer.

What the source looks like
^^^^^^^^^^^^^^^^^^^^^^^^^^

Put the game folder on a USB stick or a disk (FAT32, exFAT is **not**
supported; ext2/3/4 and NTFS work), on its **first partition**, either at
the top or one folder down (for example ``Games/pro2``). The folder name
may be written in any case:

- PRO 2: ``pro2`` (also ``piupro2``, ``Pump It Up PRO 2``). It holds
  ``game/`` (``Themes``, ``NoteSkins``, ``Songs``, ``Data`` ...) and
  ``libs/`` (``libavcodec.so.51``, ``libavformat.so.51``,
  ``libavutil.so.49``).
- Jump: ``pumpjump`` or ``pjump`` (also ``Pump Jump``). It holds
  ``game/`` (``Packages/data00.zip`` .. ``data12.zip``, ``CT``,
  ``product``, ``region``, the ``maint-*.ogg`` sounds and ``libs/``) and
  ``data/`` (the settings the game starts with).

The game executable is in the same folder, under any name. Only the known
builds of each game are accepted: the importer reads every executable of
the folder and compares its SHA-256 with its own list. Any other file,
even one byte different, is refused with "This executable is not
allowed" before anything is copied.

Movies (BGAs)
^^^^^^^^^^^^^

PRO 2 keeps its movies in ``game/SongMovies`` and ``game/RandomMovies``,
about 20 GB. They are copied when they are there; a source without them
imports too, and the songs then show their banner instead of a movie.

What is copied
^^^^^^^^^^^^^^

Only what the game needs. Crash logs, user logs, the original machine's
network and update files, unused themes, debugger files, the unpacked copy
of ``data00.zip`` (Jump) and the extra tools next to the executable are
left out.

Space: PRO 2 needs about 22 GB with its movies (about 1.7 GB without),
Jump about 2.8 GB. The importer checks the free space of the game
partition before it copies and says how much is needed. A copy that fails
(the source was removed, a read error) is removed again: a half game is
never left behind. Importing a game that is installed already replaces
it, but only once the new copy is complete: until then the installed one
stays as it is, so the free space must hold the whole new copy.

System updates
^^^^^^^^^^^^^^

The system update carries its own PRO 2 and Jump packages (the executable
and the start script, not the game data). It replaces an imported package
only when the import used the same executable as the update's package. An
import of another accepted build (for example the plain R14 executable of
PRO 2) keeps its own package, executable and start script through the
update, and so does an import made by an importer older than this rule.
Import the game again to move it to another build.

Saves and settings
^^^^^^^^^^^^^^^^^^

The game partition is read-only while a game runs. The settings, machine
profile, coins, logs and song cache of each game are kept on the SETTINGS
partition (``/SAVE/PRO2`` and ``/SAVE/PJMP``); on the first start they are
filled from what the import copied.
