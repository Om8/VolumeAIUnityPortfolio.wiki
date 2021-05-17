# Structure 
This project relies heavily on the **Unity Event** and a custom event called an **Audio Event**. These are used so that parts of the system can be swapped with ease as there is no need to go into the script and edit the code. It also allows for expansion, as new functions can be bolted on the side of these events to add extra functionality.   
The idea behind all these calls was string in, string out. Instead of having a custom class or struct to pass through data, it is simply a string that can be sent externally for processing and can be processed in engine (eg, local responses).  
## Voice Input
The process starts with the [voice input](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Audio-Input), which them converts voice to text, the hypothesis triggers the **started interacting** state in the **head rotator**. Once a final message has been produced it is then sent to the dialogue system to get a response. It is also sent to the tone analyser to check how the user spoke to the bot. Sets the avatars state to thinking and then checks if there is a question for a local response.   
**Once a final input has been given, the voice input disables itself to stop the bot from listening to itself.**  
![alt text]( https://i.imgur.com/yrtGMfe.png)

## Understanding
When a request is made from the voice input it calls an external [dialogue tree (Watson in this case).](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Understanding-and-Dialogue-Trees) When a suitable response has been found, it calls the **returned message** event, this event starts the audio output, checks the tone again, and sets the head mode to interacting. This makes the avatar look at the player and potentially changes face and body language too. 

![alt text]( https://i.imgur.com/H8BErhZ.png)

## Voice Output
The [audio output script](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Audio-Output) in the two examples that are currently in the project are paired with the OVR lip sync scripts. The voice output requires an audio source component, which is also connected to the OVR lip sync scripts. The only event for the audio output script is the finished talking event, this happens once the bot has finished speaking. It calls the face shape script to reset the face emotion that may have been set by the tone checker, as well as the body language. It then goes and calls the voice input script to allow it to talk again, as voice input was disabled once the message had been sent to the understanding module. This completes the audio in and out loop.  
![alt text](https://i.imgur.com/ZNPHDx9.png)

## Tone and Emotion
The [tone checker](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Tone) gets a string input and outputs one of seven tones, this is done by using [Watsons tone analyser]( https://www.ibm.com/watson/services/tone-analyzer/). From here the tone is sent to the face and body to adjust the visual attitude of the avatar.  
![alt text]( https://i.imgur.com/x7z2yyj.png)  
From here the avatars [face is lerped](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Creating-Visemes) and the body plays an animation. 