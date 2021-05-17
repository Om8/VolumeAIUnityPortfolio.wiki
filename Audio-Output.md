# Voice Out
There are two currently supported methods of producing a generated voice, [Watson]( https://www.ibm.com/uk-en/cloud/watson-text-to-speech) and [Azure]( https://azure.microsoft.com/en-us/services/cognitive-services/text-to-speech/). Each of these solutions were chosen as they had a neural option, which sounds a lot more natural than the usual robotic voice. Azure is the preferred model as it is slightly more natural than the English Watson voice. The events should call the face and body scripts to end the current face emotion, and then the voice input, to allow for the user to talk again. This prevents the voice input listening to the voice output and looping.
## Azure
Azure voice requires a [voice name](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support), a key and a [region](https://docs.microsoft.com/en-us/azure/cognitive-services/speech-service/regions). The default region is **uksouth** and the default voice is **en-GB, RyanNeural**. 
  
![alt text](https://i.imgur.com/FnHu977.png)

## Watson
Watson voice requires a service url, an api key and a [voice name]( https://cloud.ibm.com/docs/text-to-speech?topic=text-to-speech-voices), and then hook it up to the rest of the system using the Unity events.  

![alt text]( https://i.imgur.com/cITYFzj.png)