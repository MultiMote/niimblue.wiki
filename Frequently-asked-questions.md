## Why I can't print on non-original labels?

NiimBlue does not use any hacks to bypass paper restrictions.
It is not possible without firmware/tag modifications.

You still need a valid RFID tag to print, otherwise you'll get about zero density print.

The only thing is that this project does not send any requests to the vendor's server for additional verification.

## What are print tasks? Why I have to use D110_M print task on my B21 Pro? Please add B21 Pro support.

Unfortunately, print sequence is not same across different printer models.

In order to support a wide model range, [print tasks](https://printers.niim.blue/interfacing/print-tasks/) have been implemented.

The name of the print task does not necessarily represent the only model it will work with. I named print tasks by the first model I found with this version of the protocol. The other models are most likely supported by this project. You just need to select a print task that works with your printer if it did not happen automatically. 

## My printed labels are blank

Before creating an Issue, try to print with original app. Maybe the problem is not NiimBlue.

NiimBlue tries to support a wide range of models, but not all may be compatible. In order to add support for your model, you will need to do a packet dump of a successful print (see relevant Wiki page).

## What is print direction?

You can see the red line on your canvas. Roughly speaking, this is the position of the printer's print head relative to the label. This is in what direction the data rows are encoded.

![printdir](https://github.com/user-attachments/assets/6a1f8960-290f-45aa-b5fd-47ef50c658cf)


## Font list is empty, how to add fonts?

<img width="511" height="254" alt="image" src="https://github.com/user-attachments/assets/2ffa4a4a-402b-478a-85b5-02f2e40dca48" />

Solution:

Press "Load system fonts" button (visible if your browser [supports this feature](https://developer.mozilla.org/en-US/docs/Web/API/Window/queryLocalFonts#browser_compatibility)). List will be filled with system fonts.

![image](https://github.com/user-attachments/assets/195e249c-bf0f-457d-83e7-1b95a31e51ce)

Font list will be cached to browser localStorage.

You can also add your own fonts

<img width="320" height="143" alt="image" src="https://github.com/user-attachments/assets/f1d756d0-ce03-47ed-be03-a93b6cb9c728" />

<img width="568" height="342" alt="image" src="https://github.com/user-attachments/assets/4b0fd4b1-3d28-4d39-9bd1-8aa75c5a4383" />


Example: `["Arial","Noto Sans Variable","Calibri"]`

## `No port selected by the user` or `Web Bluetooth is not supported on this platform`

Looks like your browser has some permission problems. 

Try to enable `Experimental Web Platform Features` or `Web Bluetooth` (navigate to `chrome://flags`).

For Vivaldi 7.x you need to install NiimBlue as app (right click on the NiimBlue tab - Install NiimBlue). Desktop shortcut will be created.

![image](https://github.com/user-attachments/assets/2c4e8750-7d0c-4500-b353-4e1786be095f)

## NetworkError: Failed to execute 'open' on 'SerialPort': Failed to open serial port. (Linux)

Looks like you have permission issues. 

To fix this issue you have to grant access to serial port. Example for Debian-like:

```bash
sudo usermod -a -G dialout $USER
```
You have to logout after running this command.

## Error 6: DataError

![image](https://github.com/user-attachments/assets/5b955530-c3f1-4475-bc0f-20045a4aaa53)

It was reported that this was happening with some USB cables. Try a different cable/hub.

## "Snow" on labels

![C68C9278-D6B0-4D74-B34E-0FFFAF451268_1_102_o](https://github.com/user-attachments/assets/0ea319aa-13c7-4234-a488-152fa8dfe72b)


Reported by [Brave Browser users](https://github.com/MultiMote/niimblue/issues/80).

Solution is turn off Brave Shield / Anti-fingerprinting.

## Why firmware/hardware version shown in strange format?

![](https://github.com/user-attachments/assets/34bd5c87-67d1-4a7e-9ad0-46760746821b)

Different models interpret version bytes differently. I haven't found a way to correctly determine the format. You can try to match your version at [fw.niim.blue](https://fw.niim.blue/stable/).

# How to change empty label default text?

You can completely replace the default template by clicking "make default".

![](https://github.com/user-attachments/assets/e7876595-0e7d-4939-ae6c-3fa8772fd735)

