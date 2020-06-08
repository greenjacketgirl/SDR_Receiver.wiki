**Home |** What is an SDR Receiver?

The primary objective of this project was to serve as a learning opportunity to "how to do an electronics project". The project used to meet this objective was a software defined receiver using a sound card to turn the analog signals received by the antenna into digital ones that can then be demodulated with a computer. This project required us to use mathematical knowledge, computer fluency, and electronics skills to successfully complete it. 

A block diagram of the project is shown below. It essentially is comprised of an antenna, bandpass filter, local oscillator, mixer, amplifier, soundcard, and a computer to manipulate the software. The theory of how each of these components work and how we designed them are documented in their respective pages on this wiki.  
![](https://github.com/greenjacketgirl/SDR_Receiver/blob/master/Photos/blockdiagramforsdrreceiver.png)



Our initial design specifications were as follows:
* Minimum discernible signal less than 1 uV
* Image rejection over 48 kHz of band greater than 30 dB
* Tunable range of frequencies greater than 48 kHz
* Band frequency greater than 540 kHz
* Spurious signals below 10 uV

**Device Specs |** How well does it work?
