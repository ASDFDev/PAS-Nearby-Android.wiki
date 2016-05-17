## Frequently asked questions

### Does ultrasound hurt my ears?

Google's Nearby API's ultrasound currently uses frequencies between 20kHz and 22kHz, which is also widely supported on most devices' microphones and speakers. Scientifically speaking, the human ear can only hear up to 20kHz. Our hearing degrades as we age, which means that the value decreases. This thus makes the audio signals inaudible, and safe to use. 

### Do other sounds affect ultrasound operations?

Currently, the Nearby API has been tested in noisy environments, such as on the subway. There are no issues with the operation itself, and sending/receiving data works perfectly fine. However, it has not been tested with loud lossless audio files playing in the background, as those files contain signals up to 96kHz. Most speaker and systems, however, do not reproduce sound up to that threshold, so it is safe to assume it will work on most environments. 

### What about people without iOS or Android devices?

As mentioned in the [alternative solutions page](https://github.com/HexGate/ATS_Nearby/wiki/Alternative-Solutions), a custom ultrasound module is planned, and it will replace the Nearby API if the Nearby API works flawlessly with the ATS. This will ensure that the majority of devices have access to the service.  

### What are some other uses of the Nearby API?

The Nearby API allows small data transfer (i.e. pieces of text or numbers). It does not yet allow file transfers, as it has its limitations. Since it uses only a certain range of frequencies, it is impossible to send anything those frequencies cannot contain. The Nearby API has also been implemented in some countries as a form of broadcasting, where the user's device would get in range of a Nearby API broadcaster, and be brought to relevant sites or messages. This can potentially improve advertising, museum/science exhibits, and navigation.  