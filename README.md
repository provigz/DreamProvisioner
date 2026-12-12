# Dream Provisioner
The Dream Provisioner is a tool for provisioning T-Mobile G1 devices.

The unskippable setup wizard presents a problem on stock Android 1.0/1.1 builds, since you can't use the phone without completing it, and you can't complete it as of 2023. Even a real account with an app-specific password gets rejected by Google's servers.

The home and menu buttons are disabled until after the setup has been completed, this is done through a hidden setting labeled `device_provisioned` which when disabled, disables the home and menu buttons. Dream Provisioner sets this setting to true, enabling these buttons.

> [!NOTE]
> You will need [ADB](https://developer.android.com/tools/releases/platform-tools) to connect to your handset.
> 
> You will also need [Dream Provisioner](http://aguamarina.altervista.org/repo/dreamprovisioner.apk) to provision your handset.  

Here's two ways to run the provisioner:

## Method 1: Shell exploit [WORKS ON MOST ANDROID 1.0 BUILDS, SUCH AS RC29]

### Part 1: Flashing T-Mobile G1 ROM version RC29, if not already installed

> [!IMPORTANT]
> Doing this will overwrite your current ROM!
>
> If you want to preserve the current ROM (recommended in case it's a [rare Android 1.0 build](https://androidvariants.miraheze.org/wiki/Android_1.0#List_of_known_builds) or a [rare Android 1.1 build](https://androidvariants.miraheze.org/wiki/Android_Petit_Four#List_of_known_builds)), follow [Part 2](#part-2-running-the-provisioner) if it has the shell exploit (check by typing `reboot` and pressing Enter anywhere on the device), otherwise follow [Method 2](#method-2-browser-exploit-for-any-other-builds-without-root-or-shell-exploit)!

You will need [DREAIMG.nbh](http://archive.org/download/DREAIMG/DREAIMG.nbh), which is the file containing RC29 with Android 1.0.  
  
RC29 or lower is required for this due to a root shell always being open, which will allow you to execute root commands simply by typing them in.  

1.  Insert a micro SD card into your computer.
2.  Format the card as FAT32. **(This will destroy any data on the card.)**
3.  Once the card has completed formatting, copy the **DREAIMG.nbh** file you downloaded earlier to the card.
4.  Eject the micro SD card from your computer and insert it into your handset.
5.  Hold the camera button and **power button (end call button)** at the same time and you will see the bootloader.
6.  Press the power button once to start the update/downgrade.
7.  Once the update has finished, press the trackball once.
8.  Attempt to reboot by holding the **Call, Menu and Power** butttons. If this doesn't work, remove the battery and insert it again.
9.  Start the phone up, and you can now see that it is running Android 1.0 with the RC29 rom, however, you're not done yet.

### Part 2: Running the provisioner

> [!NOTE]
> You will need a SIM card to be inserted into the device to bypass the initial "No SIM card" lock screen (a dummy, inactive one also works).

1.  On your handset, slide open the keyboard, press **enter** and then type: `setprop persist.service.adb.enable 1` and press enter again. you can tap through to the google account setup screen to see what you are typing.
2.  This will enable your phone to connect to your computer via ADB, go to your computer's terminal and run `adb install dreamprovisioner.apk` (assuming dreamprovisioner.apk is in the same directory as ADB).
3.  Then, run the command ```adb shell am start -a android.intent.action.MAIN -n com.aguamarina.provisioner/.Provision``` to start the Dream Provisioner on your handset, which can guide you through the next steps, or you can continue reading here.
4.  Press the provision button on your handset's screen.

Now you should be able to use your G1 properly as you please, if you see a notification saying setup isn't finished, you can ignore it and continue using your device either way.

## Method 2: Browser exploit [FOR ANY OTHER BUILDS WITHOUT ROOT OR SHELL EXPLOIT]

If your handset is running an Android 1.1/1.0 build which doesn't feature the shell exploit, you can also work around the setup to download and launch the provisioner directly from the device.

> [!NOTE]
> You will need a SIM card with an active data plan and a FAT-formatted SD card to be inserted into the device.

1. In the setup screen, navigate to either the screen for creating or signing into a Google account. Find the "Additional" terms link at the bottom and press it.
2. A webview showing a page that lists various languages should show up. Select one, regardless of which.
3. A full browser should then open up. Press the "Menu" key, choose "Go to URL" and type out the URL to a publicly hosted "DreamProvisioner.apk". The official one is hosted at:
```
http://aguamarina.altervista.org/repo/dreamprovisioner.apk
```
4. After the APK is downloaded, open it directly from the "Downloads" menu. Press "Settings" and then enable "Unknown sources", disregarding the warning. While in that settings screen, you could optionally go to "Development" and enable "USB debugging".
5. Go back to "Downloads" and re-open the APK. Install the app.
6. Open the app and tap "Provision device".

## How to fully bypass the setup?

Even after your handset is provisioned, the setup wizard's main activity is still set as a home launcher with a priority, so after boot or when pressing Home, it will be opened instead of the launcher.

First, on your PC you have to open a separate root shell on the device. Assuming the device is not already rooted, depending on whether the shell exploit is available, the options are as follows:

### Method 1: Shell exploit + `telnetd`

> [!NOTE]
> You will need the "telnet" utility on your PC.
>
> To get it on Windows, you can enable the "Telnet Client" component from the "Turn Windows features on or off" dialog (use the search bar to find it).

1. Connect the device to a PC using ADB.
2. On the device's keyboard, press Enter once, type out `telnetd` on the keyboard and press Enter again.
3. On the PC, to open a root shell on the phone:
```
adb forward tcp:2323 tcp:23
telnet 127.0.0.1 2323
```

### Method 2: `asroot2` exploit

> [!NOTE]
> You will need the [asroot2](https://forum.xda-developers.com/attachments/asroot2-zip.244212) binary.
>
> Run commands in the same directory as the `asroot2` binary.

1. Connect the device to a PC using ADB.
2. On the PC, to open a root shell on the phone:
```
adb push asroot2 /data/local/tmp/asroot2
adb shell
chmod 755 /data/local/tmp/asroot2
/data/local/tmp/asroot2 /system/bin/sh
```

You should see a "SUCCESS: Enjoy the shell!" message and a `#` identifier if successful.

---

From here, to permanently bypass the setup, use the method that best suits you, depending on whether you want to modify system files:

> [!WARNING]
> Only do this after the device has been provisioned using the provisioner!

### Method 1: Remove `SetupWizard`: Easiest, but modifies `/system`.

On the root shell, run:
```
mount -o remount,rw -t yaffs2 /dev/block/mtdblock3 /system
mv /system/app/SetupWizard.apk /system/app/SetupWizard.apk.bak
mv /system/app/SetupWizard.odex /system/app/SetupWizard.odex.bak
reboot
```

The phone should reboot with no setup wizard and leftovers from it in sight.

### Method 2: Disable `SetupWizardActivity` from "packages.xml": More steps, but only touches the `/data` partition.

> [!NOTE]
> This has to be re-done after a factory reset of the device.

1. From a regular terminal, pull the "packages.xml" file: `adb pull /data/system/packages.xml`
2. In a text editor, open the "packages.xml" file, located in the directory where you ran the command: `notepad packages.xml`
3. Search for "setupwizard". You should find an entry as follows:
```
<package name="com.android.setupwizard" codePath="/system/app/SetupWizard.apk" system="true" ts="1224889606000" userId="10017">
<sigs count="1">
<cert index="0" />
</sigs>
</package>
```
4. On a new line after `</sigs>` and before `</package>`, paste the following:
```
<disabled-components>
<item name="com.android.setupwizard.SetupWizardActivity" />
</disabled-components>
```
In the end, you should have this (**do not copy directly!**):
```
<package name="com.android.setupwizard" codePath="/system/app/SetupWizard.apk" system="true" ts="1224889606000" userId="10017">
<sigs count="1">
<cert index="0" />
</sigs>
<disabled-components>
<item name="com.android.setupwizard.SetupWizardActivity" />
</disabled-components>
</package>
```
5. Save the changes to the file.
6. Push "packages.xml" to a temporary directory on the phone: `adb push packages.xml /data/local/tmp/packages.xml`
7. On the root shell, run:
```
cat /data/system/packages.xml > /data/system/packages.xml.bak
mv /data/local/tmp/packages.xml /data/system/packages.xml
reboot
```

The phone should reboot with no setup wizard blocking the launcher.

> [!NOTE]
> Depending on the build (observed on Android 1.0), this method leaves a permanent notification by the Setup Wizard prompting to be re-ran due to a missing account.

---

If you have done everything correctly, when you press the home button you should be able to see your home screen, and it should stay that way after restarting the handset.
