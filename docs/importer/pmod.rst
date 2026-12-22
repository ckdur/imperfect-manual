PMOD Song & SongPackage Importer
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Overview
^^^^^^^^

The **PMOD Importer** enables the integration of external songs and song
packages into **PMOD**, a **StepMania-based simulator** included within
Imperfect Collection that utilizes the original assets from imported Pump It Up
games for the songs.

PMOD Functionality
^^^^^^^^^^^^^^^^^^

- **Automatically detects imported games:**

  All songs from supported imported games are **automatically added** to the 
  PMOD song wheel upon boot.

.. note::
    The songs of **1st, 2nd, 3rd (OBG), OBG SE, Perfect Collection, Premiere,
    Rebirth, Extra, Exceed** and the games up to **NX**, and those of **PRO 2**,
    **Pump It Up Jump** and **Infinity**, are read by PMOD from the game's own
    data folders (see *Old games in the PMOD wheel* below).

Old games in the PMOD wheel
^^^^^^^^^^^^^^^^^^^^^^^^^^^

PMOD lists the songs of 1st up to NX straight from the imported game. A song
is listed **once**, from the newest game that has it: song numbers stay the
same across the games, so A01 of Phoenix hides the A01 of Exceed, Exceed 2,
Zero and NX, and a song is also not repeated when another game lists it under
the same title. 1st, 2nd, 3rd (OBG), OBG SE and Extra number their songs by
track, which says nothing across games, so their songs are always listed (the
game's name is the subtitle).

- **Version and series**: the version shown is the game the song was released
  in, taken from its number: Axx Exceed, Bxx Exceed 2, Cxx Zero, Dxx NX, Exx
  NX 2, Fxx NX Absolute, 1xx to 5xx the first games; other numbers from the
  lists of the later games. The song is in the series of that game (a 1st song
  read from NX is in *1ST~PERFECT*).
- **Channel**: the old games have no channels. When a later game (Fiesta to
  Phoenix) lists the song, PMOD uses Andamiro's channel. Otherwise the artist
  decides: a Korean artist is *K-POP*, Andamiro and its in-house composers
  (BanYa, Yahpp and the like) are *ORIGINAL*, anyone else is *WORLD MUSIC*.
  *J-MUSIC* exists from Prime on and *XROSS* (songs of other rhythm games)
  from Prime 2 on, so the old games have neither. A few artists were
  classified by hand and can be wrong.
- **PRO 2, Pump It Up Jump and Infinity**: their songs are in the series
  *PRO*, *PRO 2*, *JUMP* and *INFINITY* (PRO 2's packs join *PRO 2*), with the
  channel of their artist. PRO 2's course stages and Infinity's music trains,
  missions, easy mode and unfinished charts are not listed. They never hide a
  song of the arcade games with the same title.
- **Background animations**: the song's own animation is played from the game
  data (the sprite animations of 1st to NX, the 3D scenes of Extra, Prex 2 and
  Prex 3, and the folder animations of Fiesta to Prime 2). It repeats until the
  song ends. Movies of Exceed and later games are not played, and a few
  blending effects are approximations.
- **Songs of a game that is not installed** are not shown.

Supported External Song Formats
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Besides importing assets from other games, PMOD supports the addition of 
**custom songs and song packages**.

### Song Import Requirements

1. **USB Drive:**

   - Format: **FAT32**
   - Folder structure: Place all songs inside a folder named **`Songs`** in the root of the USB.

2. **Song Folder Structure:**

   The structure should follow standard **StepMania / PumpSanity / StepP1**
   conventions, as shown:

   .. code-block:: text

      /Songs/
      ├── Group Name 1/
      │ ├── Song A Folder/
      │ │ ├── SongA.sm
      │ │ ├── SongA.ogg
      │ │ └── additional files...
      │ └── Song B Folder/
      │ ├── SongB.sm
      │ └── SongB.ogg
      └── Group Name 2/
      └── Song C Folder/
      ├── SongC.sm
      └── SongC.mp3

- **Group folders** organize songs by category or theme.
- Each **individual song folder** must contain:

  - A **chart file** (`.sm`, `.ssc`, etc.).
  - **Audio files** (`.ogg`, `.mp3`, etc.).
  - Optional background images, banners, or videos.

3. **Song Packages:**
- Supported in **ZIP format**.
- Place these files in a folder named **`SongPackages`** in the root of the USB.

Usage Instructions
^^^^^^^^^^^^^^^^^^

Follow these steps to import songs or song packages into PMOD:

1. **Prepare your USB drive.**

- Format the USB as **FAT32**.
- Create a **`Songs` folder** and/or **`SongPackages` folder** in the root
  directory.

- Copy your songs and packages into their respective folders as per the
  structure above.

2. **Insert the USB drive.**

- Plug the USB drive into your Imperfect Collection system.

3. **Launch the importer.**

- Open the **Settings menu**.
- Select **The Game Transfer Feature!! (A.K.A Import)**.
- Choose **PMod Song Importer/Deleter** from the list.

4. **Select import mode.**

The importer will provide options:

- **Copy all songs from `Songs` and `SongPackages` folders**
- **Delete existing imported songs**

5. **Complete the process.**

- If **copying**, the importer will begin transferring all detected songs or
  packages to the internal PMOD filesystem.

- If **deleting**, it will remove existing imported packages accordingly.

6. **Reboot the system.**

- After completion, the system will **automatically reboot**.
- Newly imported songs and packages will be available in the **PMOD song wheel**.

From the profile manager
^^^^^^^^^^^^^^^^^^^^^^^^

Songs, packs, song packages and channel banners can also be added and
deleted from a phone, without a USB stick, on the **PMod songs** page of the
profile manager (:ref:`online_web_pmod_section`). It checks every upload
before installing it.

Additional Notes
^^^^^^^^^^^^^^^^

- **Free license limitations:**  

Importing external songs doesn't require any license. But, still would be nice
if you support us. Please visit the patreon for more information

**[Imperfect Collection Patreon](https://www.patreon.com/ckdur)**

- Ensure all `.sm` or `.ssc` chart files are properly formatted for
  compatibility with PMOD.

Troubleshooting
^^^^^^^^^^^^^^^

- **Songs not detected:**
- Verify folder and file structure matches StepMania conventions.
- Confirm USB is FAT32 and readable by the system.

- **Packages not detected:**
- Ensure ZIP files are not nested within additional folders inside 
  **`SongPackages`**.

- **Corrupted files after import:**
- Recheck encoding and compatibility of audio files and chart definitions before
  re-importing.

- **PMOD not appearing in importer menu:**
- Ensure your Imperfect Collection version supports PMOD integration.

PMOD7 standalone images
^^^^^^^^^^^^^^^^^^^^^^^

Besides the full Imperfect Collection, PMOD is also released as a standalone
image. It comes in two flavors, depending on the filesystem used for the game
partition:

- ``pmod7_arcade_ext_vX.Y.Z_RELEASE.img.gz`` - **ext4** (without journal; the
  name keeps ``ext`` for the ext family. It was ext2 up to 2026-12-12. The
  FAT32 flavor is no longer built)
- ``pmod7_arcade_ntfs_vX.Y.Z_RELEASE.img.gz`` - **NTFS** (mounted with ntfs-3g)

They are etched and booted exactly like the Imperfect Collection (see
:doc:`../start/etching` and :doc:`../start/boot`). The importer can copy the
latest PMOD release onto an existing Imperfect Collection disk.
