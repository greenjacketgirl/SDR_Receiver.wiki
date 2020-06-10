 What is an SDR Receiver?

The primary objective of this project was to serve as a learning opportunity to "how to do an electronics project". The project used to meet this objective was a software defined receiver using a sound card to turn the analog signals received by the antenna into digital ones that can then be demodulated with a computer. This project required us to use mathematical knowledge, computer fluency, and electronics skills to successfully complete it. 

So why design a receiver? A receiver is a practical device that incorporates a large range of electronics concepts relevant to the scope of this class. This design in particular is based off of a superheterodyne receiver. A superheterodyne utilizes the concept of "heterodyning", or the mixing of signals to obtain sum and difference frequencies. This takes place in the mixer (usually a multiplying mixer).   

Received signals from an antenna can be incredibly weak, thus a receiver must be quite sensitive in order to make it possible for the user to hear such a signal. At the same time, a single signal must be picked out from a crowded spectrum where nearby signals may be many times stronger. Therefore the receiver must be very selective. Both of these requirements can be met by the use of superheterodyne receiver structure. A block diagram of the project is shown below. It essentially is comprised of an antenna, bandpass filter, local oscillator, mixer, amplifier, soundcard, and a computer to manipulate the software. The theory of how each of these components work and how we designed them are documented in their respective pages on this wiki.  

![](https://github.com/greenjacketgirl/SDR_Receiver/blob/master/Photos/blockdiagramforsdrreceiver.png)


**Device Specs |** How well does it work?

Our initial design specifications were as follows:
* Minimum discernible signal less than 1 uV
* Image rejection over 48 kHz of band greater than 30 dB
* Tunable range of frequencies greater than 48 kHz
* Band frequency greater than 540 kHz
* Spurious signals below 10 uV

Our Results: 
* Minimum discernible signal determination - input signal of 500uV from digilent analog discovery II then attenuated by 60dB. So that we have a minimum discernable signal of 10^(-60/20)*0.0005 = 0.0000005 = **0.5uV **
* Image rejection of a little over 30dB ~ **34dB**. But we can adjust it in quisk so that the image is essentially entirely gone. 
* Currently, the tunable range of frequencies is from **500kHz to 4MHz**
* An our band frequency is indeed greater than 540kHz with most spurious signal (if not all) below 10uV
