.. _online_ampass_ini_section:

Reference: ampass.ini
~~~~~~~~~~~~~~~~~~~~~

Prime 2, XX and Phoenix read AM.PASS cards from two card readers. On a machine
without readers the system stands in for them; this file configures that. A
real reader that is plugged in is always used as it is.

**Where:** one file per game, in the game's own folder on SETTINGS
(:ref:`online_files_section`):

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Game
     - File
   * - Prime 2
     - ``/SETTINGS/F17/ampass.ini``
   * - XX
     - ``/SETTINGS/F19/ampass.ini``
   * - Phoenix
     - ``/SETTINGS/F23/ampass.ini``

The older games and Prime do not use these files: they take a tapped card from
the real reader directly (:ref:`online_card_profiles_section`).

Each one is shipped with the image and created again with the defaults if it
is missing. You normally never touch it. There is also a ``/SETTINGS/ampass.ini``, written by
the menu: these three games do not read it, so changing it has no effect on
them.

The keys that matter are below; the file holds a few more, to be left as
they are.

.. code-block:: ini

   [AMPASS]
   enabled=1
   readers=2
   auto_taps=0
   stick_login=0
   insert_on_start=1
   repeat_ms=3000
   bind_readers=1
   [P1]
   uid=04a1b2c3d4e5f6
   [P2]
   uid=04f6e5d4c3b2a1

The shipped file says ``uid=auto`` for both cards, as shown in the table
below, and looks like the example above after the game has started once.

.. list-table::
   :header-rows: 1
   :widths: 22 14 64

   * - Key
     - Default
     - Meaning
   * - ``enabled``
     - ``1``
     - ``0`` turns the emulation off: only real readers.
   * - ``readers``
     - ``2``
     - How many readers to emulate (0-2).
   * - ``auto_taps``
     - ``0``
     - ``1`` turns on the automatic card touches below (``insert_on_start`` and
       ``repeat_ms``). With ``0`` (the default, also when the key is missing)
       the default profiles log in only when you press F9 (player 1) or F10
       (player 2), or use Insert on the web page.
   * - ``stick_login``
     - ``0``
     - ``1``: touch the card of a side **once** when the game waits for a card
       on its reader (the title screen) and that side has a USB stick in its
       port, so the stick's profile logs in. It does not depend on
       ``auto_taps``. A side that is logged in is not touched again. ``0``
       (the default, also when the key is missing) turns it off. The older
       key ``stick_tap`` is no longer read.
   * - ``stick_delay_ms``
     - ``1000``
     - Wait at least this long after the game starts waiting for a card
       before the stick tap.
   * - ``stick_settle_ms``
     - ``2000``
     - Wait at least this long after the stick appeared in the port.
   * - ``repeat_ms``
     - ``3000``
     - Touch the emulated card again every so many milliseconds, as if it
       were left on the reader. This is what logs the default profiles in by
       themselves after a credit. ``0`` = never touch it by itself.
   * - ``insert_on_start``
     - ``1``
     - Touch the card once when the game opens the reader.
   * - ``bind_readers``
     - ``1``
     - Assign reader 1 to player 1 and reader 2 to player 2 while the game
       has none assigned (a machine with fresh settings). ``0`` leaves it to
       the game's *CARD READER* page.
   * - ``[P1]`` / ``[P2]`` ``uid``
     - ``auto``
     - The number of the emulated card of each side. ``auto`` becomes a
       random number the first time the file is used and is kept in the
       file, so every machine has its own. It is what tells the system "this
       is the machine's default profile of that side": do not change it
       unless you know why.

.. note::

   Since version 2.0.0 nobody is logged in by themselves after a credit, on new
   and on updated machines alike: use F9 / F10 or Insert, or a real card. To get
   the old behaviour (the card left on the reader) set ``auto_taps=1`` and
   ``repeat_ms=3000`` in the file of each game.
