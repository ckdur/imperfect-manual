Original Exceed Importer
~~~~~~~~~~~~~~~~~~~~~~~~

Overview
^^^^^^^^

**Pump It Up Exceed** (the original, international release, 2004) is installed
from its own hard disk. It is not the same as **Exceed Mini**
(:doc:`microdog_3_4`), which is a different game with its own license.

The original Exceed has its own license feature, ``exceed_orig``. A license
made before it existed does not include it, and the importer says so: *This
license does not include Pump It Up Exceed (original)*. Ask your licenser for a
new license. Exceed Mini is not affected.

No dongle is needed: the machine stands in for it.

Supported builds
^^^^^^^^^^^^^^^^

The importer reads the game executable of the disk and accepts only the two
known builds:

- ``Ver. 040325, Mar. 25 2004``
- ``Ver. 040408, Apr. 08 2004``

Any other executable is refused before anything is copied.

Installation Procedure
^^^^^^^^^^^^^^^^^^^^^^

1. Open the **Settings menu**, select **The Game Transfer Feature!! (A.K.A
   Import)** and choose **Pump It Up Exceed**.
2. Connect the original game disk (USB-to-SATA converter, direct SATA, or a
   disk image etched to a disk; see :doc:`microdog_3_4` for etching).
3. The importer copies the game files and builds the package. Follow the
   screen as in :doc:`common`.

The game is kept in the ``A00/INT`` folder of the game partition. Nothing of an
installed copy is deleted until the license and the executable have been
accepted, so a refused import leaves the installed game as it was.

The game appears in the menu as **Pump It Up Exceed**. See also
:doc:`../games/A00`.
