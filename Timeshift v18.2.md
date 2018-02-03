## What's New

### Rsync Log Viewer

The rsync log viewer was updated to make it easier to use.

![](images/v18.2/log_menu_items.png)

The **Create** log shows files which were created or changed since the previous snapshot.

![](images/v18.2/log_create_log.png)

The **Restore** log shows files which were created, deleted or changed on the system when the snapshot was restored. Restore log is created only after a snapshot is restored.

![](images/v18.2/log_restore_log.png)

### Restore Preview for Rsync Snapshots

Restoring an Rsync snapshot now displays the list of actions that will be executed on restore.

![](images/v18.2/restore_compare.png)

![](images/v18.2/restore_preview.png)

Review the list carefully and click **Next** to continue, or click **Close** to cancel.

![](images/v18.2/restore_summary.png)

## Installation

**Ubuntu-based Distributions (Ubuntu, Linux Mint, etc)**

Packages are available in the Launchpad PPA for supported Ubuntu releases.
Run the following commands in a terminal window:  

```sh
sudo add-apt-repository -y ppa:teejee2008/ppa
sudo apt-get update
sudo apt-get install timeshift
```

Installers are available on the [Releases](https://github.com/teejee2008/timeshift/releases) page for older Ubuntu releases which have reached end-of-life.

**Other Linux Distributions**

Installers are available on the [Releases](https://github.com/teejee2008/timeshift/releases) page.  

Folllowing one-line commands can be used on any Linux distribution to install the lastest version:

```sh
# 64-bit
cd /tmp && curl -s -L https://github.com/teejee2008/timeshift/releases/latest | egrep -o 'teejee2008/timeshift/releases/download/.*/timeshift-v[0-9.]*-amd64.run' | wget --base=http://github.com/ -i - -O timeshift-latest-amd64.run && sudo chmod a+x ./timeshift-latest-amd64.run && sudo ./timeshift-latest-amd64.run

# 32-bit
cd /tmp && curl -s -L https://github.com/teejee2008/timeshift/releases/latest | egrep -o 'teejee2008/timeshift/releases/download/.*/timeshift-v[0-9.]*-i386.run' | wget --base=http://github.com/ -i - -O timeshift-latest-i386.run && sudo chmod a+x ./timeshift-latest-i386.run && sudo ./timeshift-latest-i386.run
```
## Contribute

You can contribute to this project in various ways:

* Submitting ideas, and reporting issues in the [tracker](https://github.com/teejee2008/timeshift/issues)
* [Translating](https://translations.launchpad.net/linuxmint/latest/+pots/timeshift) this application to other languages
* Contributing code changes by fixing issues and submitting a pull request
* Making a donation via PayPal or bitcoin, or signing-up as a patron on Patreon

## Donate

Timeshift is a non-commercial application. I work on it during my free time based on my requirements and interest. If you wish to support this project, you can make a donation for $10 or more via PayPal. Your contributions will help keep the project alive and support future development.

**PayPal** ~ If you find this application useful and wish to say thanks, you can buy me a coffee by making a donation with Paypal.

[![](../../images/PayPal.png)](https://www.paypal.com/cgi-bin/webscr?business=teejeetech@gmail.com&cmd=_xclick&currency_code=USD&amount=10&item_name=Timeshift%20Donation)  

**Patreon** ~ You can also sign up as a sponsor on [Patreon.com](https://www.patreon.com/teejeetech). As a patron you will get access to beta releases of new applications that I'm working on. You will also get news and updates about new features that are not published elsewhere.

[![](../../images/patreon.png)](https://www.patreon.com/bePatron?u=3059450)

**Bitcoin** ~ You can send bitcoins at this address or by scanning the QR code below:

```1KdEyJjkuEW8aZWjenf4x5uEeHo9VTYqio```

![](../../images/bitcoin_qr_code_timeshift.png)