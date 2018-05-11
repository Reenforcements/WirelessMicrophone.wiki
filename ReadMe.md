# Wireless Microphone (ECE 387 - Miami University)
**Austyn Larkin**

This is a wireless microphone project that was created for ECE 387 (embedded system design) at Miami University. The project was created using Arduinos, nRF24L01+ transceiver modules, LM358 operational amplifiers, and a MCP4151 digital potentiometer.
![Picture of microphone in foreground and breadboard circuits in the background.](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/CoverPhoto.jpg?raw=true)

# Summary

Insert video here
** A video of the wireless microphone in action. **

When the user speaks into the 600 Ohm microphone, a small signal is generated on the wires leading off the microphone. This signal's amplitude is only about 10mV, so it has to be amplified before the Arduino can read it. Before being amplified, the weak signal from the microphone is added to a 2.5V DC signal. 2.5V DC is chosen specially as it is halfway between 5V and ground. This signal is fed into an operational amplifier, where the signal is amplified from ±2.010V to roughly 5V to 0V. This signal is fed into the Arduino's ADC, where it is sampled at nearly 20kHz. Every time 16 samples are read from the ADC, they're uploaded to the nRF24L01+. After 3 packets of 16 samples have been uploaded, the nRF24L01+ sends the samples to the receiver. The receiver picks up these samples and are downloaded by the Arduino on the receiving end. The Arduino uses an internal timer to write each sample out one at a time to the digital potentiometer at a rate of about 20kHz. The digital potentiometer is used as a DAC by acting as a voltage divider. This output voltage is then shifted from 5V to 0V to ±2.5V. The voltage is then attenuated to ±0.4V so it is within the right range to be connected to speakers.

# Background

Audio can take many forms. One of the most familiar forms of audio is the human voice. The human voice is composed of many different waves of varying frequency and phase. These waves are all added and subtracted from one another, forming our unique set of sounds. The most natural form of these waves is air waves. When we speak, we vibrate the air in very specific ways. When someone hears your voice, its because these air wave vibrations have reached the inside of the persons ears. Air waves are not the only form of audio, however. A very common way of representing audio an AC voltage traveling on a wire. This is what happens when you play music over headphones. The AC voltage on the wire travels through a coil of wire which is adjacent to a permanent magnet attached to a membrane. When the AC voltage travels through the coil, it effectively creates an electromagnet, causing the permanent magnet nearby to oscillate according to the AC voltage on the wire. This vibrating membrane creates the air waves that we can actually hear. Audio as an AC voltage is a very powerful tool.

# Sending

This section describes the steps starting from the microphone input to sending out the audio as radio waves.

***

[![](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/SendingPhoto.jpg?raw=true)](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/SendingPhoto.jpg?raw=true)
**Photo 1 - A photo of the complete circuit of the sending portion of the wireless microphone.**

***

[![](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/Sending.png?raw=true)](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/Sending.png?raw=true)
**Diagram 1 - The circuit diagram for the sending portion of the wireless microphone.**

***

### Microphone Input

### Transforming the Microphone Input

### Sampling the Audio

### Data Transmission

# Receiving

[![](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/Sending.png?raw=true)](https://github.com/Reenforcements/WirelessMicrophone/blob/master/ReadmeContent/Sending.png?raw=true)
**Figure 1 - The circuit diagram for the transmitting portion of the wireless microphone.**