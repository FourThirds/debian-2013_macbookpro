# Debian on 2013 Macbook Pro [Full Setup]
Full post-installation setup (wifi card, function keys, etc) for Debian linux (and other distributions) on 2013 Macbook pro (A1502).

- [Wifi card](#wifi_card)
    - [Prerequisites](#wifi_prereq)
        - [Issue: No Internet Access](#issue_no-internet)
        - [Issue: System Clock Not Synchronized](#issue_sys-clock)
    - [Install Driver](#wifi_driver)
- [Keyboard Backlight](#kbd_backlight)
    - [Prerequisites](#kbd_prereq)
    - [Temporary Fix](#kbd_temp)
    - [Bind Backlight Keys (Permanent Fix)](#kbd_perm)
- [Screen Backlight](#scr_backlight)
    - [Prerequisites](#scr_prereq)
    - [Temporary Fix](#scr_temp)
    - [Bind Backlight Keys (Permanent Fix)](#scr_perm)
- [Media Keys](#media)

---
<a id=wifi_card></a>
## Wifi Card (BCM4360)

<a id=wifi_prereq></a>
### Prerequisites
First, check which wifi card you have with:
```bash
lspci | grep "Network controller"
```
You should see:
```
3:00.0 Network controller: Broadcom Inc. and subsidiaries BCM4360 802.11ac Dual Band Wireless Network Adapter (rev 03)
```
---
<a id=issue_no-internet></a>
#### Issue: No Internet Access
If you do not have access to the internet out of the box, connect your phone to your Macbook and use the tethering option. This will turn your phone into the network adapter.

---
<a id=issue_sys-clock></a>
#### Issue: System Clock Not Synchronized
First, check which time/date services are active with:
```bash
timedatectl status
```
Check whether ```System clock synchronized``` and ```NTP service``` are active.

If they are not, first manually set the date and time with:
```bash
timedatectl set-time [TIME]
```
The format for [TIME] is "YYYY-MM-DD hh:mm:ss", for example: "2026-12-27 14:29:13"

Then, search up NTP servers for your time zone, for example from [ntppool.org](https://www.ntppool.org/en/), and add the servers to /etc/systemd/timesyncd.conf.
```bash
cd /etc/systemd
```
```bash
nano timesyncd.conf
```

For example, this config uses Norwiegian server as the default, and Swedish ones as fallback. You can copy this config and change the two-letter country codes to ones of your choice.
```
[TIME]
NTP=0.no.pool.ntp.org 1.no.pool.ntp.org 2.no.pool.ntp.org 3.no.pool.ntp.org 
FallbackNTP=0.se.pool.ntp.org 1.se.pool.ntp.org 2.se.pool.ntp.org 3.se.pool.ntp.org 
```

Now turn on the service with:
```bash
sudo timedatectl set-ntp true
```

Check whether it worked:
```bash
timedatectl status
```

The output should look like this:
```
               Local time: Sun 2026-12-27 14:51:20 CET
           Universal time: Sun 2026-12-27 13:51:20 UTC
                 RTC time: Sun 2026-12-27 13:51:21
                Time zone: Europe/Oslo (CET, +0100)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

---
<a id=wifi_driver></a>
### Install BCM4360 Driver

The driver for BCM4360 is proprietary. For debian Trixie, add these lines to ```/etc/apt/sources.list```:
```
deb https://deb.debian.org/debian/ trixie contrib main non-free non-free-firmware
deb-src https://deb.debian.org/debian/ trixie contrib main non-free non-free-firmware 
```
Now to install the driver, run:
```bash
sudo apt update
```
```bash
sudo apt install linux-headers-$(uname -r|sed 's,[^-]*-[^-]*-,,') broadcom-sta-dkms
```
Lastly, remove any conflicting divers with:
```bash
modprobe -r b44 b43 b43legacy ssb brcmsmac
```
Now enable the driver:
```bash
modprobe wl
```

Reboot to see the changes.

If you ever have issues with the wifi card randomly disabling itself, just run ```modprobe wl``` and it should work again.

<a id=kbd_backlight></a>
## Keyboard Backlight
<a id=kbd_prereq></a>
### Prerequisites
First, check that the backlight is detected:
```bash
ls /sys/class/leds
```
You should see something like ```smc::kbd_backlight``` in the output:
```bash
input7::capslock
input7::kana
input7::compose
input7::numlock
input7::scrollback
smc::kbd_backlight
```
If you do not see ```smc::kbd_backlight```, replace every instance of ```smc::kbd_backlight``` your detected backlight.

<a id=kbd_temp></a>
### Temporary fix
Now we ```cd``` into this directory:
```bash
cd /sys/class/leds/smc::kbd_backlight
```
Check the current and maximum brightness:
```bash
cat brightness
```
```bash
cat max_brightness
```
Now, as root:
```bash
cat max_brightness > brightness
```
Since this file is unwriteable through a normal text editor, we need to pass through `` This tells the computer to read max_brightness and write the output into brightness.

To get a specific brightness level, use the following command, where [VALUE] is an integer less than or equal to max_brightness:
```bash
echo [VALUE] > brightness
```

<a id=kbd_perm></a>
### Bind Backlight Keys (Full Fix)
Changing the keyboard backlight requires root permissions. This is dangerous for a system, as running random commands as root can completely brick a computer. So, we have to change the permissions of this file so that applications such as brightnessctl can modify it.

Check the permissions for the file:
```bash
ls -la /sys/class/leds/smc::kbd_backlight/brightness
```
The output is:
```bash
-rw-r--r-- 1 root root 4096 Dec 25 14:33 /sys/class/leds/smc::kbd_backlight/brightness
```
The permissions for the file come in groups of three letters, "rxw" which stand for read, write and execute. They are written at the beginning of the output: ```-rw-rw-r--```

In this case, the owner and group both have read and write permission, but the "other" group, namely non-root programs running on the system, only have read permission. This makes it impossible to bind a key to change this file, because it requires sudo to be changed, and manually inputting my password every time I need to change the keyboard brightness is annoying and unnecessary.

As such, as we need to change the permissions of this file. Usually, this is done with a simple chmod, but the /sys directory isn't persistant across boots.

So, we need to implement a udev rule that applies a command at boot. We create a new udev rule file:
```bash
cd /etc/udev/rules.d
```
```bash
sudo nano 90-kbd_backlight.rules
```
The reason it is named 90-kbd_backlight.rules is because the kernel executes the commands in alphanumerical order, and I do not want this rule to interfere with anything else that might already be there. "kbd_backlight" is just to be able to recognize it later.

We insert the following in the file:
```
ACTION==”add”, SUBSYSTEM==”leds”, KERNEL==”smc::kbd_backlight”, RUN+=”/bin/chmod a+w /sys/class/leds/%k/brightness”
```
This tells the kernel to change (`chmod`) the permission of the file and add write permission (`+w`) for this file to all users (`a`).

Now, we must bind the keyboard brightness keys using xbindkeys and brightnessctl.
```bash
sudo apt install xbindkeys brightnessctl #Ubuntu/Debian
```
```bash
sudo dnf install xbindkeys brightnessctl #Fedora
```
```bash
sudo pacman -S xbindkeys brightnessctl #Arch
```

First, we identify the keycodes with:
```bash
xbindkeys -k
```
This is the output for both keys:
```
“(Scheme function)”
	m:0x0 + c:238
	XF86KbdBrightnessUp
```
```
“(Scheme function)”
	m:0x0 + c:237
	XF86KbdBrightnessDown
```
Copy this in .xbindkeysrc (create it if necessary):
```
"brightnessctl –-device=smc::kbd_backlight s +17”
	m:0x0 + c:238
	XF86KbdBrightnessUp

"brightnessctl –-device=smc::kbd_backlight s 17-”
	m:0x0 + c:237
	XF86KbdBrightnessDown
```
The number (+17 or -17) is based on the maximum brightness (see above). If you have a different maximum brightness, or if you want the interval to be different, check the brightnessctl options with ```brightnessctl --help``` and change the end of the command accordingly.

Here are some examples of other configurations:
```
"brightnessctl –-device=smc::kbd_backlight s +10%”
	m:0x0 + c:238
	XF86KbdBrightnessUp

"brightnessctl –-device=smc::kbd_backlight s 10%-”
	m:0x0 + c:237
	XF86KbdBrightnessDown
```
```
"brightnessctl –-device=smc::kbd_backlight s +25%”
	m:0x0 + c:238
	XF86KbdBrightnessUp

"brightnessctl –-device=smc::kbd_backlight s 25%-”
	m:0x0 + c:237
	XF86KbdBrightnessDown
```
Log out and log back in to see these changes.

<a id=scr_backlight></a>
## Screen Backlight
<a id=scr_prereq></a>
### Prerequisites
This process is exactly the same as the one for the keyboard backlight. First, we find the screen backlight device, and hence the file that controls the screen brightness:
```bash
ls /sys/class/backlight
```
In this case, the output is:
```
intel_backlight
```
---

<a id=scr_temp></a>
### Temporary Fix
Refer to the section on the keyboard backlight for an in-depth explanation and additional examples.

Change into the correct directory:
```bash
cd /sys/class/backlight/intel_backlight
```
Check the current and max brightness:
```bash
cat brightness
```
```bash
cat max_brightness
```
As root, run the following command, where [VALUE] is an integer less than or equal to max_brightness:
```bash
echo [VALUE] > brightness
```

<a id=scr_perm></a>
### Bind Brightness Keys (Permanent Fix)
Refer to the section on the keyboard backlight for an in-depth explanation.

Create a udev rule to change the permissions of the file after every boot:
```bash
cd /etc/udev/ruled.d
```
Change `nano` with the text editor of your choice
```bash
sudo nano 91-screen_backlight.rules
```
Insert the following into the file you just created. Notice that contrary to the keyboard backlight udev rule, the subsystem for the screen backlight is "backlight":
```
ACTION==”add”, SUBSYSTEM==”backlight”, KERNEL==”intel_backlight”, RUN+=”/bin/chmod a+w /sys/class/backlight/%k/brightness”
```
Now, we find the brightness keys' keycode with xbindkeys:
```bash
xbindkeys -k
```
This is the output for both keys:
```
"(Scheme function)”
	m:0x0 + c:238
	XF86BrightnessUp
```
```
"(Scheme function)”
	m:0x0 + c:237
	XF86BrightnessDown
```
Now to insert the commands in .xbindkeysrc:
```bash
cd ~; sudo nano .xbindkeysrc
```
And insert this below the keyboard backlight commands:
```
"brightnessctl –device=intel_backlight s +10%”
	m:0x0 + c:238
	XF86BrightnessUp

"brightnessctl –device=intel_backlight s 10%-”
	m:0x0 + c:237
	XF86BrightnessDown
```
Log out and log back in to see the changes.

I decided to add an alias for brightnessctl for situations in which I need a specific screen brightness level. In very low-light environments, for example, when I would want a brightness in the single digits.

Edit the .bashrc file and add:
```
alias brightness=’brightnessctl --device=intel_backlight set’
```
Now, if I want to change the brightness of the screen, I can either use the brightness keys or set a specific brightness level with:
```bash
brightness [VALUE]
```
Where [VALUE] is an integer less than or equal to max_brightness.

For example:
```bash
brightness 7
```
The output:
```
Device ‘intel_backlight’ of class ‘backlight’:
	Current brightness: 7 (1%)
	Max brightness: 1388
```

<a id=media></a>
## Media Keys

