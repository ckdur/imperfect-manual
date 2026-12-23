Etching the Imperfect Collection
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In this section, you will write (etch) the *Imperfect Collection* image onto a
hard disk. The image file is provided in a compressed `.img.gz` format, which
needs to be decompressed and written as a raw disk image.

.. warning::

   **Data loss warning**: Etching the image will completely erase all existing
   data on the target disk. Double-check the device you are writing to before
   proceeding.

Downloading
-----------

The download page is `NTDEC/Imperfect <https://ckdur.dev/ntdec/imperfect>`_. The
same files are here (MEGA folders, and a torrent for the full image):

- **Image folder (2.0.0)** `Download here <https://mega.nz/folder/VN4UgISL#PwP6X45MrTf_cGeQedeBtg>`_
- **Full image, all games installed (2.0.0)** `Torrent <https://ckdur.dev/ntdec/imperfect/imperfect_collection_v2_0_0.torrent>`_
  (about 534 GiB compressed, in 11 parts; it needs a disk of at least 600 GB).
  See :ref:`full_image_torrent` below.
- **Image folder (1.3.1 and older)** `Download here <https://mega.nz/folder/BUIgxJgI#Mti4JBk3kv4G-uXk1v5YLw>`_
- **Updates** `Download here <https://mega.nz/folder/wNJyDChY#-a9nsLkCC9-zY7uSO8apfA>`_

Download the version of preference from the *Image Folder*. We recommend
downloading the latest version provided. If an inferior version was downloaded,
you can upgrade the system by downloading the updates. Go to the section :ref:`updates_section`
for further information.

.. _full_image_torrent:

Full image (torrent)
--------------------

Open the `.torrent` file with any BitTorrent client (qBittorrent, Transmission,
Deluge...). It downloads the folder `imperfect_collection.v2_0_0` with 11 parts,
`imperfect_collection.v2_0_0.img.gz.00` to `.10` (50 GiB each, the last one
smaller), and `imperfect_collection.v2_0_0.img.gz.sha256`. Leave the client
seeding afterwards if you can: there is only one seed at the start.

The parts are pieces of a single `.img.gz` file, cut in order. Join them, then
etch the result as explained below for your system.

**Linux and macOS** can join and etch in one go, with no extra disk space (use
`/dev/rdiskX` and `bs=4m` on macOS):

.. code-block:: bash

   cd imperfect_collection.v2_0_0
   cat imperfect_collection.v2_0_0.img.gz.?? | gunzip -c | sudo dd of=/dev/sdX bs=4M status=progress

`.??` takes the 11 parts in order and leaves out the `.sha256` file. To keep a
joined copy (about 534 GiB more) and check it first:

.. code-block:: bash

   cat imperfect_collection.v2_0_0.img.gz.?? > imperfect_collection.v2_0_0.img.gz
   sha256sum -c imperfect_collection.v2_0_0.img.gz.sha256

**Windows**: join the parts into one file (about 534 GiB more free space are
needed) by opening a command prompt (`cmd`) in the folder and running, as one line:

.. code-block:: bat

   copy /b imperfect_collection.v2_0_0.img.gz.00+imperfect_collection.v2_0_0.img.gz.01+imperfect_collection.v2_0_0.img.gz.02+imperfect_collection.v2_0_0.img.gz.03+imperfect_collection.v2_0_0.img.gz.04+imperfect_collection.v2_0_0.img.gz.05+imperfect_collection.v2_0_0.img.gz.06+imperfect_collection.v2_0_0.img.gz.07+imperfect_collection.v2_0_0.img.gz.08+imperfect_collection.v2_0_0.img.gz.09+imperfect_collection.v2_0_0.img.gz.10 imperfect_collection.v2_0_0.img.gz

Then etch `imperfect_collection.v2_0_0.img.gz` with balenaEtcher (below). To
check the joined file, compare the output of
`certutil -hashfile imperfect_collection.v2_0_0.img.gz SHA256` with the hash in
the `.sha256` file.

Linux
-----

On Linux, etching the image is straightforward using standard command-line
tools:

1. Insert the target hard disk and identify its device path (for example, 
   `/dev/sdX`). You can check this using the `lsblk` or `fdisk -l` commands.

2. Run the following command, replacing `/dev/sdX` with your target disk:

   .. code-block:: bash

      gunzip -c imperfect_collection_vX.X.X_RELEASE.img.gz | sudo dd of=/dev/sdX bs=4M status=progress

3. Wait until the process completes. You will see the transfer progress if using
   `status=progress`. Once finished, safely eject the disk.

Windows
-------

On Windows, you can use popular imaging tools to write the `.img.gz` file to the
disk. Two recommended options are:

- **balenaEtcher** (https://etcher.io): A simple graphical tool that supports 
  compressed images directly.

- **Rufus** (https://rufus.ie): If using Rufus, you need to first extract 
  `imperfect_collection_vX.X.X_RELEASE.img.gz` using a program like 7-Zip to
  obtain the raw `.img` file.

**Using balenaEtcher:**

1. Download and install balenaEtcher.
2. Open Etcher, click *Flash from file*, and select `imperfect_collection_vX.X.X_RELEASE.img.gz`.
3. Select your target hard disk.
4. Click *Flash* and wait for the process to complete.

**Using Rufus:**

1. Extract `imperfect_collection_vX.X.X_RELEASE.img.gz` using 7-Zip to get `imperfect_collection_vX.X.X_RELEASE.img`.
2. Open Rufus.
3. Under *Boot selection*, click *SELECT* and choose the extracted `imperfect_collection_vX.X.X_RELEASE.img`.
4. Ensure the target disk is selected correctly.
5. Click *START* to begin writing.

macOS
-----

On macOS, while balenaEtcher is the recommended method due to its simplicity and
compatibility, you can also use command-line tools similar to Linux.

**Using balenaEtcher:**

1. Download and install balenaEtcher for macOS from https://etcher.io.
2. Open Etcher, click *Flash from file*, and select `imperfect_collection_vX.X.X_RELEASE.img.gz`.
3. Select your target disk.
4. Click *Flash* and wait for completion.

**Using the Terminal (Advanced Users):**

If you prefer using the Terminal:

1. Insert your target disk and identify its device name using:

   .. code-block:: bash

      diskutil list

2. Unmount the disk:

   .. code-block:: bash

      diskutil unmountDisk /dev/diskX

   Replace `diskX` with your target disk identifier (e.g., `disk2`).

3. Etch the image:

   .. code-block:: bash

      gunzip -c imperfect_collection_vX.X.X_RELEASE.img.gz | sudo dd of=/dev/rdiskX bs=4m

   Using `/dev/rdiskX` instead of `/dev/diskX` improves write speed.

4. Once done, eject the disk safely:

   .. code-block:: bash

      diskutil eject /dev/diskX

-----

After completing this step, your hard disk will contain the *Imperfect
Collection* loader and is ready for use in your MK hardware. Proceed to the next
section to install it into the machine and begin the boot process.
