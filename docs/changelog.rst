.. _changelog_after_200_section:

Added in December 2026 (2.0.0 release of 22 December 2026)
===========================================================

Work done after the first 2.0.0 images. The 2.0.0 release image and the update
package (``update.acd40f50.upd``) published on 22 December 2026 contain all of
it.

- **PMOD 7.5** (it was shown as 7.2 or PMOD5 before): merged with the upstream
  project (OpenGL as the default renderer, AV1 movies, new PDLC package format).
  Old games (1st up to NX) are listed with their **background animations**
  played from the game data, repeating until the song ends. A song is listed
  **once**, from the newest game that has it (A01 of Phoenix hides the A01 of
  Exceed, Exceed 2, Zero and NX). Every song has a **channel**: K-POP for Korean
  artists, ORIGINAL for Andamiro and its in-house composers, WORLD MUSIC for the
  rest (J-MUSIC from Prime on, XROSS from Prime 2 on), and its **version** and
  series follow its number (Axx Exceed, Bxx Exceed 2, Cxx Zero, Dxx NX, Exx
  NX 2, Fxx NX Absolute). The songs of **PRO 2**, **Pump It Up Jump** and
  **Infinity** are in the series PRO, PRO 2, JUMP and INFINITY instead of one
  channel per folder (:doc:`importer/pmod`).
- **3D autoplay / live pages**: the 3D view follows a running game more
  closely (the game waits for the page while it calculates, then starts at the
  right moment), with judgement windows and scoring taken from each game's
  code. **Mission** stages and **NXA Brain Shower** stages are not followed:
  the page says *Not supported: mission / Brain Shower*
  (:ref:`online_3d_section`). The mission counters of NX1 to Prime 2 and XX are
  now sent to the live pages.
- **Card login**: the default profiles of Prime 2, XX and Phoenix log in only
  with **F9** (player 1) or **F10** (player 2), or with Insert on the web page;
  the card is no longer left on the reader by itself (``auto_taps=1`` in
  ``ampass.ini`` brings that back, :doc:`online/ampass_ini`). Profile names are
  written in capitals and are unique on a machine, and a new XX profile starts
  with the BEGINNER title.
- **Importer**: a **Phoenix 2** entry in the importer list that records, for
  research, how the original Phoenix 2 start-up talks to its SenseLock dongle.
  It needs the real dongle, asks for your agreement first and only uploads the
  recording it makes. It is not a backup of the game.
- **Shops and titles** (Prime 2, XX, Phoenix, :ref:`online_shops_section`):
  a **chart shop** for the 112 charts Prime 2 keeps locked (XX has none: its
  version opens every chart), an **avatar shop** for XX and Phoenix, and a
  **title shop** that sells the titles no play can earn (XX 200,000 PP,
  Phoenix 10,000 PP). All use the PP of the profile; buying is refused while
  the profile is playing. The riddle titles were removed: every title can be
  earned or bought. Failed stages do not count for titles. Phoenix sends up to
  eight *new title* splashes per stage and the game draws them on the last
  result screen of the credit; XX draws them at the end of the credit. The
  Phoenix titles 193 to 199 follow the conditions of the title page.
- **Avatars**: every new profile starts with the game's own default avatar
  (no random ones); the profile page lists only avatars you own, and XX pictures
  are now the right ones (they were one number off).
- **Stick login**: a USB stick in a side's port logs in once, by itself, when
  the game waits for a card on the title screen (``stick_login=1`` in
  ``ampass.ini``, off by default; :ref:`online_ampass_ini_section`).
- **Importer**: **PRO 2** and **Pump It Up Jump** are imported from a plain
  game folder (only known executables are accepted, the movies are optional,
  :doc:`importer/other`), and the **original Exceed** has its own entry and
  license feature, ``exceed_orig`` (:doc:`importer/exceed_orig`). In the menu,
  PRO 2 and Pump Jump now come before Infinity. An import that is refused
  deletes nothing of the installed game.
- **Building**: the multiloader build no longer makes a ``.qcow2``; the test
  scripts make one on demand (:doc:`dev/building`). PMod builds still do.
- **License pages** (the download and the audit pages of the license site)
  use the same look as the cabinet's web.


.. _changelog_section:

Release notes 2.0.0
===================

What changed for the people who use the machine, grouped by area. For the
history of earlier versions and the update files see :ref:`updates_section`;
for the base system (new OS, signed boot, drivers) see the *1.3.1 - 2.0.0*
entry there.

Menu
----

- **Check File Systems** in the Settings menu: checks the disk at the next
  start (settings, boot, then game partition), repairs what it can, shows the
  progress and writes the result to *System Information* (:ref:`menu
  <settings_section>`).
- **Region memory**: games with several regions open on the one you launched
  last.
- **MK3 / MK5 versions** of Prex 3 and Premiere 3 in the region selector (see
  below).
- **Credits shared** between the menu and the games, kept safe against power
  cuts, with **free play and attract** in the old games
  (:ref:`credits_section`). Prex 3 and the late MK3 games accept up to 99
  credits.
- **Translations**: the menu is complete in Spanish, Portuguese, Korean,
  Chinese and Japanese, including the language list and the System Information
  labels. The Latin accented letters of the menu font were redrawn.
- **System Information** shows the address, subnet mask, gateway and the two
  DNS servers, the disk check result and the operator key. The **IP footer is
  always drawn** (it says *not connected* with no address).
- **About** screen with the Imperfect Collection logo.
- The menu records in its log when a game is killed by a signal.
- Cabinet buttons: **TEST** moves, **SERVICE** enters and **CLEAR** goes back
  in the Settings menu; holding TEST no longer breaks the menu (see
  :ref:`menu changes <settings_section>`).

Games
-----

- **MK5 Prex 3 and MK5 Premiere 3** (source ports, SDL2) next to the original
  MK3 executables, with their own saves, the shared credits, autoplay and the
  live pages.
- **DEMO SOUND is ON by default** in the old MK3 games for new or reset
  settings, so the attract loop plays music. A machine with saved settings
  keeps its value.
- **Zero**: the game no longer shrinks to a small square in a corner while it
  loads (for example when a mission is selected).
- **Autoplay** (from the live pages): now also **1st** and **2nd**, and
  **Phoenix 2.12**.
- **Infinity**: the TEST and SERVICE buttons are swapped as in the original
  cabinet (Infinity only).
- **NX2, NX2 Chinese and NX Absolute**: the key files shipped with the
  importer were wrong for some entries of the game's lock check (the check
  stalled). They were corrected: a copy of these games that stalls on the lock
  check should be imported again with the new version.
- **F9 / F10** put the default profile of player 1 / 2 into the running game in
  every game that supports profiles, also on a cabinet with a plain keyboard
  (:ref:`online_usb_section`). The Phoenix double login was fixed.
- **Real AM.PASS readers** work in Prime 2, XX and Phoenix: reader 1 is player
  1 and reader 2 is player 2 (:ref:`online_usb_section`).
- The USB profile stick of **NX2 and later** is kept in until you remove it
  (NX2 unmounts it after reading; the save is now written).

Web (the cabinet's pages)
-------------------------

- All pages, and the profile pages of the old games, were redone in the
  project designer's design.
- The **live pages** (live scores, now playing, pads) are **on by default**;
  pressing the pads from the web stays off (:ref:`online_streaming_section`).
- **Settings page** ``/settings/``: normal and dangerous settings, one
  **operator key** for everything that changes the machine, a change log, and a
  lock-out against guessing (:ref:`online_settings_page_section`).
- **Insert as P1 / P2**: put any profile of the machine into the running game,
  with an **IN GAME P1/P2** badge on the home page; a side that is already
  taken is refused.
- Offline machines no longer offer online matching
  (:ref:`online_matching_section`).

Cabinet tools and the importer
------------------------------

- **Game transfer between two disks** of 2.0.0 (*experimental*,
  :doc:`importer/imperfect`): both licenses must be paid.
- Imported games whose key files were wrong (see the NX2 note above) are fixed
  for new imports.
- **Checked key files for NX2, NX2 China, NXA and NXA China**: every dongle
  answer is read at least twice, every movie answer must open its movie, and the
  finished key file (from the dongle or shipped) must open every movie of the
  game before it is installed (:doc:`importer/microdog_4_0_single`). This fixes
  the **NX2 China crash at the end of a credit** (a wrong answer for its
  CONGRATULATIONS movie) and two movies of **NXA China** that had no answer at
  all. A machine with NX2 China or NXA China already installed should import it
  again with this version.

Security and licensing
----------------------

- The license is now installed only from the **USB System Registration** entry
  (the menu no longer takes a license by itself at start-up) and the menu
  restarts after installing one.
- Everything the menu runs is checked against signed lists, and the update
  package is signed with a new key (:ref:`security_section`).

Known limits / not tested on real hardware
------------------------------------------

The 2.0.0 builds were tested in a virtual machine with all 32 game entries
(picture, sound, no crash), plus hand tests. These were **not** covered and may
need a real cabinet:

- **NX2 credit save** with a stick on real hardware.
- **F9 / F10 in Fiesta EX, Fiesta 2 and the Chinese builds**: the key reaches
  the game, but the full flow was tried on NX2 and Phoenix only.
- A **real AM.PASS reader** on a cabinet (the pass-through was tested with a
  simulated reader).
- **MK5 Prex 3 and Premiere 3** on a real cabinet.
- **Game transfer between disks**: experimental, not run end to end on real
  disks.
- **Phoenix 2.13** autoplay, and the autoplay of a whole song with holds in 2nd.
- **Prime Japanese Edition**: the shipped key file is not covered by the key
  check.
- **Exceed 2** and **NX2** each died or blacked out once in about
  nine virtual boots and were not reproduced; keep an eye on them.
- Everything that depends on the graphics card of a real cabinet (NVIDIA,
  Intel, AMD): for example the line at texture edges in the old games.
