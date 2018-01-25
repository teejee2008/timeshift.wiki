# What's New

![](images/main_window.png)

### Home Directories Excluded by Default

Previous versions of Timeshift would backup and restore hidden files and directories in user's home. These directories sometimes contain large amounts of data (such as in ``~/.steam``) and waste space on the snapshot device.

Starting with this release, the entire contents of home directories will be excluded by default. Any data to be included from home directories must be explicitly selected from the *Settings* window.

A new tab named ***Users*** was added to *Settings* window. It displays the list of users on the system and provides an option to ***Include hidden items*** or ***Include everything*** from the home directory. Both options are unchecked by default for all users. Selecting an option on this tab adds/removes filters on the ***Filters*** tab. You can edit filters directly from the *Filters* tab if you need more control.

![](images/settings_users.png)

![](images/settings_filters.png)

In BTRFS mode, the ***@home*** subvolume will be skipped by default during backup. If required, it should be included explicitly from *Settings > Users*.

![](images/settings_users_btrfs.png)

### Wayland Support

Timeshift can now be used in a Wayland session on Fedora and other distributions. A work-around was added to the timeshift-launcher script to enable the application to work.

### Improvements for Encrypted Home

Previous versions of Timeshift would copy the decrypted contents of home directory to the backup location. This was a security risk since it made the decrypted contents available outside the user's home directory.

Starting with this release, only the encrypted files in ```/home/.ecryptfs/$USER``` will be saved to the backup location. This ensures that files remain encrypted and cannot be decrypted by anyone who has access to the snapshot data.

Since home directories are excluded by default, the encrypted files need to be included for each user (if desired) by selecting the *Include everything* option from *Settings > Users*.

### Other Changes

* [Added] Support for BTRFS systems with @ on BTRFS volume and /home mounted on non-BTRFS partition
* [Added] Support for window progress in Cinnamon 3.6 using libxapp
* [Added] Install a default configuration file in ```/etc/default/timeshift.json```
* [Fixed] Message dialog was unreadable when timeshift-gtk was started without admin access on a system with newer version of GTK+
* [Fixed] Snapshots were saved to root device if the selected backup device was not available
* [Fixed] App does not start under Wayland session on Fedora
* [Fixed] Inverted mouse cursor was displayed for some cursor themes on KDE and GTK
* [Fixed] Build error with valac-0.36
* [Fixed] Build error with libvte-2.91 on Debian 9
* [Fixed] Scheduled tasks will be added only after user clicks *Next* on *Schedule* page. Tasks will not be added if user quits the setup wizard without clicking *Next* on the Schedule page.
* [Fixed] Use symbolic icons in toolbar for better contrast with light and dark GTK themes
* [Removed] Removed the Exclude Apps page in restore wizard
* [Removed] Unnecessary dependency on *libxml2* and *libsoup*
* [Updated] Improved installer; More robust and supports more systems
* [Updated] Added new translations by Linux Mint translation teams


# Donate

**PayPal** ~ If you find this application useful and wish to say thanks, you can buy me a coffee by making a donation with Paypal.

[![](https://upload.wikimedia.org/wikipedia/commons/b/b5/PayPal.svg)](https://www.paypal.com/cgi-bin/webscr?business=teejeetech@gmail.com&cmd=_xclick&currency_code=USD&amount=10&item_name=Timeshift%20Donation)  

**Patreon** ~ You can also sign up as a sponsor on [Patreon.com](https://www.patreon.com/teejeetech). As a patron you will get access to beta releases of new applications that I'm working on. You will also get news and updates about new features that are not published elsewhere.

[![](https://2.bp.blogspot.com/-DNeWEUF2INM/WINUBAXAKUI/AAAAAAAAFmw/fTckfRrryy88pLyQGk5lJV0F0ESXeKrXwCLcB/s200/patreon.png)](https://www.patreon.com/bePatron?u=3059450)

**Bitcoin** ~ You can send bitcoins at this address or by scanning the QR code below:

```1KdEyJjkuEW8aZWjenf4x5uEeHo9VTYqio```

![](images/bitcoin_qr_code_timeshift.png)

