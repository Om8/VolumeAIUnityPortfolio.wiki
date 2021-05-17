# Troubleshooting
As with every bit of software, there are going to be bugs. Using other SDKs brings in a whole other layer of uncontrolled bugs. If you find a bug, please add it to the issues page so I can look at it and either update the project or add a work around on this page. Here is a list of known bugs and issues.
## Watson SDK Warnings (Common)
When you open the project there will be around 70 warnings that will fill the console. These are mostly deprecation notices from the Watson SDK, the project does not use any of these functions so the errors can be ignored and cleared or if they are really bothersome, you can just delete the scripts.

## Possible errors when selecting Visemes (Rare)
There may be an error that pops up and the editor UI may stop working if the system does not set itself up correctly. This is because the UI is trying to access an array that does not have the right index in an array. This can be worked around by applying the face position preset.

## Voice output not working (Medium Rare)
There are multiple reasons why the voice output may not work, during development the voice output packed itself in randomly and that is why I have two solutions for voice output. I am not entirely sure of a solution for this one other than to try the other option for voice output. 

## Voice Input not working (Medium Rare)
Same as the voice output, Watson voice input sometimes randomly stops working, this could be data limit reached or just Watson not working. The solution for this one is to switch to Windows voice input.

## VR lagging in editor (Common)
Try focusing the play window or try build it. 

## Lip sync not working when building (Very common)
Make sure you are building Windows 64 bit, lip sync does not work for 86/32 bit. 

## Autofill error (Common)
You may see this error pop up when trying to autofill your events, this can be sorted by saving before trying to autofill.
![alt text](https://i.imgur.com/NUDqDir.png)