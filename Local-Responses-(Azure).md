# Local Responses
Local responses allow for a quick response, at the moment it is attached to a system that only plays one if a what, where, why, when, how or who question is asked.
To create local responses you need to open the [editor window](https://github.com/Om8/VolumeAIUnityPortfolio/wiki/Custom-Editor) and open the **Local Response tab**
  
![alt text]( https://i.imgur.com/YlvSocB.png)  
Once there, to generate voice all you need to do is input anything you want it to say, and a file name and press **Save**. This will then generate a audio file in the **Local Audio** folder.   
![alt text](https://i.imgur.com/aSl7s3c.png)  
To actually see the audio in the project folder a refresh is required. Simply right click inside of the folder and refresh, this will show the newly created audio.  
![alt text]( https://i.imgur.com/HINk9xr.png)  
## Other Voices
Local responses are currently only supported with Azure, but Watson implementation would not be too much more work to implement. 
To change the Azure voice you will need to enter the code and change the [name](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support), **this will be moved into an input box.**   
For the time being, navigate to **Scripts>Audio>Local Voice>Azure Local Voice** script and adjust the voice and language in the request by editing the following:

```csharp
config.SpeechSynthesisVoiceName = "Microsoft Server Speech Text to Speech Voice (en-GB, RyanNeural)";
config.SpeechSynthesisLanguage = "en-GB";
```