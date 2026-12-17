###############################
How to upgrade to Linux Mint 27
###############################

This page explains how to upgrade from Linux Mint 22.3 to Linux Mint 27.

First, refresh your cache and install the Upgrade Tool by typing the following commands in a terminal:

.. code-block:: bash

	apt update
	apt install mintupgrade

Make sure the Upgrade Tool is version **2026.12.17.1** or later. To check its version, type the following command:

.. code-block:: bash

	apt version mintupgrade

If your version is older, wait for the new version to reach your mirror, or switch to the official mirror (packages.linuxmint.com).

Then type the following command to launch the Upgrade Tool:

.. code-block:: bash

	sudo mintupgrade

.. image:: images/upgrade27-mintupgrade.png

Follow the instructions on the screen.

When the tool is done and the upgrade is successful uninstall it and reboot your computer.

.. code-block:: bash

	apt remove mintupgrade
	sudo reboot

This is a major upgrade. It can take several hours.

You will be asked to be up to date and to prepare system snapshots. Do not rush, do not take shortcuts.

Don’t hesitate to seek help if you have questions or if you face problems with the upgrade.

Troubleshooting
===============

Installing mintupgrade
----------------------

If you can't find `mintupgrade` in the repositories, switch to the default Linux Mint mirror and refresh the APT cache.

Repairing boot
--------------

If the computer no longer boots, boot from the live Linux Mint 27 ISO.

From the live session, launch `Boot Repair` and use it to fix the boot sequence.

If this doesn't work, boot from the live Linux Mint ISO again, and launch `Timeshift`.

Timeshift is able to scan your drives from the live session and restore your snapshot from there.

Notes
=====

The upgrade keeps the configuration files you modified in `/etc/`. When a package ships a new version of one of these files, the new default is saved next to it with a `.dpkg-dist` extension, so you can compare the two.

You can also restore files individually from the Timeshift snapshot you made prior to upgrading.

If you use **Wine** with the multimedia codecs, the upgrade can remove the 64-bit version of Wine. To reinstall it, type the following command after the upgrade:

.. code-block:: bash

	apt install wine64

Linux Mint 27 no longer uses **Evolution Data Server** or GNOME Online Accounts, but the upgrade doesn't remove them. If you don't use Evolution or online accounts, you can remove them with the following command:

.. code-block:: bash

	apt remove evolution-data-server gnome-online-accounts

Before confirming, check the list of packages APT is about to remove.

Alternatives
============

If you cannot upgrade, you can perform a `fresh installation <https://linuxmint-installation-guide.readthedocs.io/en/latest/>`_.

Generic instructions on `fresh upgrades <https://community.linuxmint.com/tutorial/view/2>`_ are also available.
