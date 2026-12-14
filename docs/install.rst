Install Linux Mint
==================

The live session
----------------

When you boot the computer from the USB stick (or DVD), Linux Mint starts a ``live session``. It logs you in automatically as a user called ``mint`` and shows you a desktop with the installer on it:

.. figure:: images/cinnamon.png
    :width: 500px
    :align: center

    The Linux Mint live session

The ``live session`` is similar to a normal session (i.e. to Linux Mint once it is permanently installed on the computer), but with the following exceptions:

* The Live session is slower (it is loaded from a USB stick or DVD as opposed to a SSD or HDD).
* Changes you make in the live session are not permanent. They are not written to the USB stick (or DVD) and they do not impact the system installed by the installer.
* Some applications work differently (or not at all) in the live session (Timeshift, Flatpak, Update Manager, Welcome Screen..etc.).

.. hint::
    The username for the live session is ``mint``. If asked for a password press :kbd:`Enter`.

Installing Linux Mint on the computer
-------------------------------------

To permanently install Linux Mint on your computer:

1. Double-click :guilabel:`Install Linux Mint`, then click :guilabel:`Let's go!`.

.. figure:: images/installer-welcome.png
    :width: 500px
    :align: center

2. Select your language.

.. figure:: images/installer-language.png
    :width: 500px
    :align: center

:guilabel:`Formats` is the country whose conventions are used to display numbers, dates and currencies.

3. Select your timezone.

.. figure:: images/installer-timezone.png
    :width: 500px
    :align: center

If your computer is connected to the Internet, the installer detects where you are and selects your timezone for you. If it is wrong, or if you are not connected, click your location on the map or select a region and a city.

4. Select your keyboard layout.

.. figure:: images/installer-keyboard.png
    :width: 500px
    :align: center

Select a layout and a variant, and type in the test field to make sure it matches your keyboard. If your keyboard is not a standard 105-key PC keyboard, select its model at the bottom of the page.

5. Enter your user details.

.. figure:: images/installer-user.png
    :width: 500px
    :align: center

Your ``name`` can be your real name, but it doesn't have to be. It is only used locally, in the screensaver and on the login screen.

Your ``username`` is what you log in as, and the ``computer's name`` is the name of your computer on the network.

The username can only contain lowercase letters, digits, hyphens (``-``) and underscores (``_``), and must start with a letter or an underscore. The computer's name can only contain letters, digits and hyphens. The password can only contain characters that are available on an ``en_US`` keyboard (no accented characters).

Choose a strong password. If you turn off :guilabel:`Require my password to log in`, you are logged in automatically when the computer starts.

To protect your personal data against local attacks (people around you, or in case your computer gets stolen), turn on :guilabel:`Encrypt my home folder`.

6. Choose an installation type.

.. figure:: images/installer-install.png
    :width: 500px
    :align: center

If Linux Mint is the only operating system you want to run on this computer and all data can be lost on the hard drive, choose :guilabel:`Automated Installation` and select the disk to install Linux Mint on. The installer asks you to confirm that all the data on that disk can be erased.

.. figure:: images/installer-warning.png
    :align: center

.. warning::
    :guilabel:`Automated Installation` erases the entire disk. Make sure you selected the right one and that you have a backup of anything you want to keep.

If you want to keep another operating system on the computer, manage the partitions or specify which partitions to use, select :guilabel:`Manual Partitioning`.

.. note::

    The installer doesn't resize existing partitions by itself. If you want to install Linux Mint next to another operating system and there is no free space on the disk, click :guilabel:`Launch GParted` to shrink the existing partition first. See also :doc:`multiboot`.

    .. figure:: images/installer-partitions.png
        :width: 500px
        :align: center

    If the disk is empty, the installer offers to create the partitions for you. If you accept, it creates an EFI system partition and a partition for Linux Mint.

    Select a partition and click :guilabel:`Edit` to choose where it is mounted and whether it is formatted.

    .. figure:: images/installer-partition.png
        :align: center

    Linux Mint requires one partition to be mounted on the root ``/`` directory and formatted.

    The Linux Mint operating system (without additional software or personal data) takes roughly 15GB, so give this partition a decent size (100GB or more).

    ``ext4`` is recommended. It is the most popular Linux filesystem.

    If your computer starts in UEFI mode, you also need an EFI system partition, mounted on ``/boot/efi``, formatted as ``fat32`` (``vfat``), of at least 35MB (100MB or more is recommended). If your computer already has one (for instance if Windows is installed), select it, set its mount point to ``/boot/efi`` and do not format it.

    You do not need a ``swap`` partition. If you need swap space, the installer creates a swap file for you (see below).

7. Review the advanced options.

.. figure:: images/installer-advanced.png
    :width: 500px
    :align: center

The defaults on this page suit most computers. If you are unsure, leave them as they are.

* :guilabel:`Install the GRUB boot menu` installs the boot menu on the disk selected in :guilabel:`Install on`. Change this only if you know your computer starts from another disk, or if you use a different boot manager.

* :guilabel:`Create a swapfile` creates a file used as swap space when the computer runs out of RAM. A swap file is also needed for hibernation, and for that it needs to be larger than the amount of RAM in your computer. The installer recommends a size based on your computer.

* :guilabel:`Encrypt the system partition` (automated installations only) encrypts the partition Linux Mint is installed on, including the swap file. It is asked for a passphrase every time the computer starts, before Linux Mint boots.

.. warning::
    If you decide to encrypt the system partition, choose a passphrase without accents or special characters. If the keyboard layout fails to load when the computer starts, the passphrase is typed with an ``en_US`` keyboard.

8. Check the summary.

.. figure:: images/installer-overview.png
    :width: 500px
    :align: center

The summary shows what the installer is about to do. Click :guilabel:`Back` if you need to change anything, otherwise click :guilabel:`Install`.

9. Enjoy the slideshow while Linux Mint is installed on your computer.

.. figure:: images/installer-slideshow.png
    :width: 500px
    :align: center

When the installation is finished, click :guilabel:`Yes` to restart the computer.

.. figure:: images/installer-finished.png
    :width: 500px
    :align: center

The computer will then start to shut down and ask you to remove the USB disk (or DVD). Upon reboot, your computer should show you a boot menu or start your newly installed Linux Mint operating system.
