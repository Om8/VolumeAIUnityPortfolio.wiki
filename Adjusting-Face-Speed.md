# Adjusting The Speed
You may find that the speed of the mouth or face moves too quickly, this can be adjusted to make the face feel more natural. These a values that are exposed to editor and can be found in multiple scripts. The main four adjustments are the mouth, face, eyes, and blinking.

## OVR Lip sync (Mouth)
Locate the **OVR Lip Sync Context Morph Target** script in your Azure or Watson output. At the bottom of the script there will be a slider called **smooth amount**, the lower the number the snappier the mouth movements will be.   
![alt text](https://i.imgur.com/ffXFzQR.png)

## Face
Inside of the main parent of the avatar, there should be a script called **Set Face Shapes**, this script will have a **lerp speed** variable. Adjusting this variable will allow the speed that the face values lerp to be changed. The higher the value the snappier the face poses will transition.  
![alt text]( https://i.imgur.com/oUgTWlW.png)

## Eyes and Head
The eyes and head are controlled by the **Head Rotator**, this script lerps the eyes and the head to either look around or focus on the player. This is done with the head rotating to where the eyes are looking at a certain threshold. This is to simulate real eye movement as the head usually follows the eyes. 
Inside this script there are a fair few variables that can be adjusted to change how the head and eyes rotate. Each section usually has a lerping value and a min and max threshold. Changing these values may be necessary to fine tune other characters with new rigs. The default values of this script will not produce the best result, for the default character, there is a preset that looks better.  
![alt text](https://i.imgur.com/6ia8gq4.png)

## Blinking
Blinking is handled by a script that should be below the **Head Rotator**, this script should be named **Blink**. The variables on this script allow you to adjust the min and max time between blinks, and the blink lerp speed multiplier. The Boolean allows you to end the coroutine that loops the blink.  
![alt text](https://i.imgur.com/TJP418R.png)
