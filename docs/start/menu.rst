Menu and Navigation (glmenu)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After booting the *Imperfect Collection* loader, you will be presented with its 
interface, which includes a **disclaimer screen**, a **game list menu**, and 
intuitive **navigation controls**.

Disclaimer Screen
^^^^^^^^^^^^^^^^^

The first screen you see is a **disclaimer** informing users about the purpose
and legal aspects of this loader. It appears for **10 seconds** before allowing
any input.

.. image:: ../img/interface_2.png
   :alt: Disclaimer Screen

To proceed:

- **Press the CENTER button** to agree and continue to the main menu. The
  **SERVICE** button inside the machine does the same.
- If you do not agree with the disclaimer, **turn off the machine** immediately
  to exit.

This step ensures users understand that *Imperfect Collection* is an archival
and preservation project, not an officially endorsed or licensed product.

.. note::

   When the machine is turned on, the screen stays black for **3 seconds**
   before the disclaimer starts. This gives a TV or monitor the time to finish
   its own resolution-change animation.

Game List Menu
^^^^^^^^^^^^^^

After accepting the disclaimer, you will reach the **game list menu**, which
displays all available Pump It Up titles included in the loader (if installed).

.. image:: ../img/interface_1.png
   :alt: Game List Menu

Key features of the game list screen:

- **Game Titles:** Each listed with their version, release date, and special notes where applicable.
- **Navigation Highlight:** The currently selected game is highlighted for clarity.
- **System Information:** At the bottom, hardware information is displayed, including:

  - I/O board detection (MK6/7/9 PIUIO, LXIO V1 or LXIO V2)
  - Motherboard model
  - CPU type and speed
  - RAM amount
  - GPU model
  - Hard disk usage and available space
  - Current system time

- **Network footer:** the line with the IP address (``IP addr``) is drawn on
  **every** screen of the menu (disclaimer, info screens, popups, even the
  early start-up screens). When the machine has no address it says *not
  connected*. The address is the one to type in a phone or a browser to reach
  the :ref:`Profile manager <online_web_section>` (see also the F8 QR code in
  the games).

Navigation Controls
^^^^^^^^^^^^^^^^^^^

You can navigate the menu using the standard Pump It Up cabinet controls:

- **Move selection up:** Press **UP-LEFT** or **UP-RIGHT**.
- **Move selection down:** Press **DOWN-LEFT** or **DOWN-RIGHT**.
- **Select a game:** Press **CENTER** to launch the highlighted title.
- **Go back or exit:** Press **UP-LEFT** or **UP-RIGHT**.

.. note::

   Holding **TEST** for 5 seconds **inside a game** normally quits the game
   and brings you back to this menu. On the menu itself, holding TEST does
   nothing: it never closes, restarts or shuts down the menu. To restart or
   power off the machine, use the **Restart/PowerOff** entry of the
   :ref:`Settings menu <settings_section>`.

.. note::

   Navigation can be done also with the FX BUTTON IO, or the front buttons of 
   LXIO. The navigation is parallel, meaning that you can use the same buttons
   for navigating the menu.

.. note::

   Games that offer a **region** (Fiesta EX, Fiesta 2, Prime, Prime 2, XX,
   Phoenix, ...) remember it: the next time you open the game's panel the
   region launched last time is already highlighted. It is stored when the
   game starts, so backing out of the panel with **CLEAR** keeps the old one.

Menu Layout Summary
^^^^^^^^^^^^^^^^^^^

The layout of the *Imperfect Collection* menu is designed for clarity and ease
of use:

1. **Header:** Project information and cool banner.
2. **Main List:** Full list of supported games with versions and dates.
3. **Footer:** System hardware status and current date/time for reference.

Menu changes in 2.0.0
^^^^^^^^^^^^^^^^^^^^^

- The menu is **animated**.
- An **About** screen was added.
- Holding **TEST** no longer breaks the menu.
- The menu and the games share one pool of credits (see
  :ref:`credits_section`).
- The menu remembers the last **region** of each game that has several, and
  Prex 3 and Premiere 3 offer an **MK3 version** and an **MK5 version**.
- **System Information** now shows the network (address, mask, gateway, DNS),
  the result of the last disk check and the operator key of the web settings
  page.
- The menu is translated into Spanish, Portuguese, Korean, Chinese and
  Japanese (see **Menu Language** in the Settings menu below).
- A game left by holding **TEST** no longer lands in the Settings menu while
  the button is still down.
- The Settings menu can be used with the **TEST**, **SERVICE** and **CLEAR**
  buttons alone.
- The menu music does not repeat a track until all of them were played, and
  every boot starts with the same one.
- **Boot last game** no longer relaunches a game that you quit on purpose.
- The **Power off** entry works again.
- The screen is detected correctly when the machine has several outputs
  mirrored (clone mode).

.. _settings_section:

Settings menu
^^^^^^^^^^^^^

The *Imperfect Collection* loader includes a comprehensive **Settings menu** that allows you to configure various system and loader options to suit your hardware setup and operational needs.

.. image:: ../img/interface_3.png
   :alt: Settings Menu

Accessing the Settings Menu
^^^^^^^^^^^^^^^^^^^^^^^^^^^

To access the Settings menu:

1. Press **TEST and SERVICE together** (the buttons inside your MK machine)
   while the game list is shown. Both must go down within about 0.2 seconds
   of each other: a single TEST press only moves the selection, and a single
   SERVICE press selects. Holding one button and pressing the other later
   does not open Settings.
2. To exit the Settings menu, either:

   - Select **Save and Exit** from the menu,
   - Press **TEST and SERVICE together** again, or
   - Press the **CLEAR button** while the list of settings is shown.

.. note::

   A home-made IO board (for example a Raspberry Pi Pico running
   true-lxio-pico) needs a **SERVICE** switch as well as TEST: without it the
   Settings menu cannot be opened. On true-lxio-pico, SERVICE is GPIO 15 and
   TEST is GPIO 14 (each switch to GND).

Inside the Settings menu the three buttons of the machine work like in the
operator menu of a game, so no pad is needed:

- **TEST** moves the selection down (after the last entry it returns to the
  first).
- **SERVICE** enters the selected entry, or confirms the selected value.
- **CLEAR** goes back.

The pads keep working as in the game list.

Available Settings Options
^^^^^^^^^^^^^^^^^^^^^^^^^^

Below is a detailed explanation of each settings option:

- **Volume**

  Adjusts the master output volume of the system. Available options include:

  - **Mute**
  - **50, 55, 60, 65, 70, 75, 80, 85, 90, 95, and 99%**

  Select the desired level from the submenu to immediately apply it.

- **Sound Device**

  Allows you to select the target sound output device for the loader and **all 
  games run through it**. Devices are displayed in ALSA hardware notation
  (e.g., `hw:0,0`). Ensure you select the correct device to match your cabinet’s
  amplifier setup.

- **Delay for CDROM-based Games**

  Configures the startup delay (in milliseconds) for **any pre-Exceed games** 
  (titles released before Pump It Up Exceed) to ensure proper initialization. 
  The delay range is:

  - **-99 ms to +99 ms**

  Adjust as needed if a game's timing is not accurate enough.

- **Menu Language**

  Sets the language of the loader menu **and** of the :ref:`Profile manager
  <online_web_section>` web page. Pick one from the submenu, the way you pick a
  volume level:

  - **English** (the default and fallback)
  - **한국어 (Korean)**
  - **中文 (Chinese)**
  - **Español (Spanish)**
  - **Português (Portuguese)**
  - **日本語 (Japanese)**

  These are the languages Pump It Up Phoenix offers for its regions, plus
  Japanese. The choice
  is saved on the writable ``SETTINGS`` partition, so it survives updates and
  does not affect the signed system files. The change applies at once, without
  restarting the menu. The settings menu, its help lines and the main status
  messages are translated; when a piece of text has not been translated yet
  (for example the description of each game), it is shown in English. The Profile manager opens in the same
  language the menu is set to; each phone or browser can still switch to another
  language for itself (see :ref:`online_web_section`). The language list itself
  (its help lines at the bottom) and the labels of **System Information** are
  translated too. The names of the games and their descriptions stay as they
  are. The Latin accented letters (á, é, ñ, ç, ã, ...) are drawn with the
  menu's own font, so Spanish and Portuguese read normally.

- **Operating System Swap**

  Switches between different OS versions for better compatibility with specific
  MK hardware:

  - **2019 OS:** Recommended for **MK9-v3** and **MK10-v1**
  - **2023 OS:** Recommended for **MK10-v1** and **MK10-v2**

  If you experience issues running games or encounter hardware incompatibilities,
  try switching to the alternate OS. **Note:** Changing the OS will reboot the
  system immediately to apply the change.

- **USB System Registration**

  Used to register your system license via USB. This is required for enabling
  the full functionality of the loader. For detailed instructions, refer to the
  :ref:`licensing_section` section.

- **USB Update**

  Enables updating the loader system via a USB stick containing the update file.
  The status displays:

  - **USB Update: No** – No update file detected  
  - **USB Update: 0** – Update file detected and ready for installation

  For step-by-step update procedures, see the :ref:`updates_section` section.

- **The Game Transfer Feature (A.K.A Import)**

  The main utility for copying games from an original Pump It Up disk to the
  loader system. This tool is essential for building your collection. Due to its
  complexity, detailed instructions are provided in the :ref:`importer_section` section.

- **Initialize Game Settings/Saves**

  Resets save data for individual games:

  1. Upon selecting this option, a list of all available games will appear.
  2. Choose the game whose save data you wish to erase.
  3. Confirm your choice. This action is **irreversible** and will wipe out all
     saved data for the selected title.

- **Boot Secondary Hard Drive**

  Reboots the system from the secondary hard disk connected to your MK. Useful 
  for switching back to an original game disk without physically reconfiguring 
  hardware connections.

- **Check File Systems**

  Checks the disk for errors, for example after power cuts. Upon confirming,
  the machine restarts and, before the menu comes back, checks the
  **SETTINGS** partition (license, credits, saves and profiles), the **BOOT**
  partition and last the **GAME** partition, repairing what it can.

  - The screen shows which partition is being checked and its progress. The
    GAME check is the long one: on a large disk it can take from several
    minutes to an hour. **Leave the machine on.**
  - If the power goes off during a check, it starts again on the next boot
    (at most three times for each step, then it is skipped).
  - The machine always starts normally afterwards, even if errors were found.
    The result is written to ``fsck.log`` on the SETTINGS partition, and its
    summary is shown in **System Information** (*Disk Check*).

- **System Information**

  A screen with the details of the machine (any red button goes back). Besides
  the motherboard, CPU, RAM, video, hard disk model and serial number,
  storage use and operating system, it shows:

  - **Disk Check**: the summary of the last *Check File Systems* run.
  - **Operator Key (web settings)**: the key that unlocks everything that
    changes the machine from the web (the :ref:`Settings page
    <online_settings_page_section>`, putting a profile into the running game,
    the pads page, the USB ports page, the PMod songs page). **Each machine
    makes its own random key** the first time it starts, and you can change it
    from the Settings page. Do not publish a photo of this screen.
  - **IP Address, Subnet Mask, Gateway, DNS 1 and DNS 2**: the network values
    the machine is using, as the network block of the original Phoenix and XX
    shows them. An empty value means the machine does not have it (for example
    no cable).

- **About**

  A full-screen credits page with the logo of the *Imperfect Collection* and
  the people and projects behind it. Any red button goes back to the settings.

- **Restart/PowerOff**

  - **Shut it down completely** the system in the case of regular PCs.
  - **Reboot the system** usually when is an original machine.

- **Save and Exit**

  Saves all current changes and exits back to the main loader menu.

^^^^^

Each of these options plays an important role in configuring and maintaining 
your *Imperfect Collection* environment. In the next sections, we will cover 
:ref:`licensing_section`, :ref:`updates_section`, and :ref:`importer_section` to fully utilize the
loader’s capabilities.
