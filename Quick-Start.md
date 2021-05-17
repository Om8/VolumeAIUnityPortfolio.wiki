# Quick setup of characters
The default scene for demonstration is the environment scene (probably going to get a name change), this scene is all set up as an example of system structure. 

## Creating a new character  
* Create a new scene.   
![alt text](https://i.imgur.com/0CwPhkv.png)  
* Drag and drop the mesh with face blend shapes into the scene.  
![alt text]( https://i.imgur.com/vANJdA8.gif)  
* Add lighting and environment.  
* Add the components that will control the avatar and connect with your chosen API. To do this, select the root of your character and press “Generate Body Components”, next add one of the choices of voice in, voice out, understanding, tone, and local responses.  
![alt text]( https://i.imgur.com/O0h8haM.gif)  
* Once all of the components are in the scene, **save the scene** and then press the auto fill button in the Volume AI menu. This will connect the components together using Unity Events.  
![alt text]( https://i.imgur.com/6lwFpij.gif)
* In each of the components (Watson and Azure TTS), you will need to fill out the API keys.    
![alt text]( https://i.imgur.com/HQr6OJp.gif)  
* [Create/adjust avatar visemes (mouth shapes).](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Creating-Visemes)   
![alt text]( https://i.imgur.com/Z55Uuz8.gif)  
* Adjusting the lerping values changes the speed of the mouth and face of the avatar.  
![alt text]( https://i.imgur.com/OFoxCKs.gif)  



## Using the already existing characters
Do the same as above, but instead of creating visemes and adjusting values, simply apply the presets that come with the project.   
Adjust these values to fit your need.  
![alt text](https://i.imgur.com/Sw4Wt6T.gif)

## Enable/Disable VR
To enable and disable VR, go to Project Settings>XR Plug-in Management and toggle OpenVR Loader.  
![alt text]( https://i.imgur.com/wyd7T7E.png)  
Once you have either enabled or disabled VR, you will need to enable/disable the XR camera rig. Enable it if you want to use VR, disable it and add a camera if you want a desktop experience.  
![alt text]( https://i.imgur.com/UxmoUl4.png)  

## Video Walkthrough 
A very quick walkthrough of how to set up a character.  
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/IVsnARVwM0o/0.jpg)](https://www.youtube.com/watch?v=IVsnARVwM0o)
