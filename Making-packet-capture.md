Packet capture files are what makes NiimBlue support new models.

## Windows

1. Install [USBPcap](https://desowin.org/usbpcap/).

2. Reboot.

3. Run `USBPcapCMD.exe`, enter hub number (you should find your printer in the list, that's 1 in my case), press Enter.

    ![image](https://github.com/user-attachments/assets/62f5428a-2bd9-4ae3-8ce4-90dbf9526bfe)
    
    ![image](https://github.com/user-attachments/assets/5a8124f0-9af5-415c-a817-91cc3558f5c0)

3. Enter filename, press Enter. Then nothing will happen. App will capture the USB traffic.

4. Start a NIIMBOT app and make a print.

5. Press Ctrl+C in USBPcapCMD window. Now you attach a file with name you entered in step 3 in program directory.

## Android

It can be different between models/ROMS. 

For MIUI 14:

1. Enable developer settings (many taps on MIUI version). 

2. Go to developer settings, enable Bluetooth HCI logs.

    ![image](https://github.com/user-attachments/assets/1b9384be-e15d-4c37-8109-dbc204f4aa4b)

3. Turn Bluetooth off and on to make a new log.

4. Start a NIIMBOT app and make a print.

5. Connect device to PC and run `adb bugreport` (adb is a part of [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools)).

    ![image](https://github.com/user-attachments/assets/7d81649c-536f-4413-ac92-b2c57ef54da6)

6. Find `btsnoop_hci.log` or something like that in generated archive. In my case it located at `FS/data/misc/bluetooth/logs/`.

