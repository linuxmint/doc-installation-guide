Pre-installing Linux Mint (OEM Installation)
============================================

In the ISO boot menu, ``OEM install (for manufacturers)`` is used to preinstall Linux Mint.

This option is useful to:

* Manufacturers and resellers who want to install Linux Mint on computers they sell to their customers.
* People who want to sell or give their computer to somebody else.

When you install Linux Mint in ``OEM`` mode, the operating system is installed with a temporary user account and prepared for the computer's future owner.

The user account is set up by the new owner.

To perform an OEM installation follow the steps below:

1. Select ``OEM install (for manufacturers)`` from the USB stick (or DVD) menu.

2. Launch the installer and follow the installation instructions.

.. figure:: images/oem-installer.png
    :width: 500px
    :align: center

The installer is titled :guilabel:`OEM Installation`. The :guilabel:`User account` page is already filled in with the temporary user account and cannot be changed. The other pages are the same as in a normal installation (see :doc:`install`).

3. When the installation is finished, click :guilabel:`Yes` to restart the computer.

4. The computer starts :guilabel:`Initial Setup`, the screen the new owner will see.

.. figure:: images/oem-welcome.png
    :width: 500px
    :align: center

If you are preparing the computer for somebody else and you have nothing else to change, shut it down at this stage. You do not need to do anything else, the new owner gets this screen the first time the computer is started.

Customizing the system before shipping
--------------------------------------

The new owner's account is created by :guilabel:`Initial Setup`, so there is no desktop to log in to before that. If you want to change the system before shipping it (install additional software, change system settings), press :kbd:`Ctrl+T` while :guilabel:`Initial Setup` is displayed.

This opens a terminal with ``root`` privileges. Make your changes from this terminal, for instance with ``apt``.

When you are finished, close the terminal and shut down the computer without going through :guilabel:`Initial Setup`.

.. note::
    Don't click :guilabel:`Install` in :guilabel:`Initial Setup` yourself: this creates a user account and ends the OEM process.

The new owner's experience
--------------------------

When the new owner boots the computer, they click :guilabel:`Start` and are guided through the following steps:

* language
* timezone
* keyboard layout
* user account

.. figure:: images/oem-user.png
    :width: 500px
    :align: center

The new owner selects his or her username, password, keyboard layout, language, timezone and all the details relevant to create his or her user account. After checking the summary and clicking :guilabel:`Install`, the account is created and the computer shows the login screen.
