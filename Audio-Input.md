# Audio Input
There are two currently supported methods of inputting audio, but any solution that returns a string will work with the system. The two methods that are currently working is Watson and Windows, both have been tested on Windows. For other platforms, like Android, another input method may be required. 
## Windows
The windows voice implementation is the easiest to implement, as it requires no API keys or external setup. It also allows for quicker response times as it gives a hypothesis. The main drawback to Windows is that it may not have the accuracy of Watson. To set up the Windows voice input, you only have to link it up with the rest of the system.  
![alt text](https://i.imgur.com/wxImm4V.png)
## Watson
Watson on the other hand requires an API key and a subscription to [IBMs Watson]( https://www.ibm.com/cloud/watson-speech-to-text). There is a free package, but has limits. 
To implement Watson voice input you need to fill out the key, service url and [model]( https://cloud.ibm.com/docs/speech-to-text?topic=speech-to-text-models). The default model is **en-GB_BroadbandModel**. Once all of these are filled in, you can fill the Unity events like normal. 
![alt text](https://i.imgur.com/2AG7W4O.png)